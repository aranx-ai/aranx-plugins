# Aranx workflows

Each workflow assumes you called `whoami` and `get_website` and know the
`websiteId`. Stop and tell the user when `permissions.write` is false and the
workflow writes.

## 1. Review the plan

1. `get_schedule`: publication days (1 is Monday), time slots, timezone,
   `paused`, and `nextFreeSlots`.
2. `list_keywords` with `from` and `to` (`YYYY-MM-DD`) for the period the
   user asked about. Pass `nextCursor` as `cursor` while `hasMore` is true.
3. Show date, keyword, status, and steering summary. Status is `planned`,
   `generating`, `generated`, or `failed`.
4. For details of one entry, call `get_keyword`.

## 2. Find ideas

1. `list_keywords` so you know what the plan already holds.
2. `list_keyword_ideas`: stored ideas from competitor research, free. Filter
   with `intent`, `maxDifficulty`, or `q`.
3. Only when the stored ideas do not fit, ask the user, then call
   `search_keyword_ideas` once, with a `seed` from the user's topic (or no
   seed for ideas from the website domain). It takes a few seconds, is
   paid, and counts toward a daily budget per website
   (`daily_budget_exceeded`).
4. Drop ideas with `alreadyPlanned` or `alreadyCovered`. Rank the rest by
   search volume and difficulty, and say why each fits the website.
5. Ask the user which ideas to plan. Do not plan ideas the user did not pick.

If the tool answers `market_not_supported`, keyword data does not exist for
the website's country and language. Suggest topics from `list_keyword_ideas`
or from the user instead.

## 3. Plan an article with steering

1. Agree on the keyword, the day (or the next free slot), and the steering
   with the user. See `steering.md` for links and products.
2. For Shopify products: `get_catalog_status` must show `connected: true`.
   Then `list_collections` or `list_products`, and `get_product` for details.
   Use only product and collection IDs that these tools returned.
3. Call `create_keyword` with `dryRun: true`. It writes nothing and returns
   `{dryRun, keyword, warnings}`, where `keyword.id` is null.
   `keyword.steering.products.products` lists the products generation would
   feature (title, `url`, `imageUrl`). For a collection, a warning says that
   generation ranks them by the keyword. Mode `auto` picks at generation.
4. Show the user the day, the slot, the normalized steering, and each
   warning. A warning such as "not a publication day" is not an error, but
   the user must accept it.
5. After a clear yes, call `create_keyword` with the same input and no
   `dryRun`. Over REST, send an `Idempotency-Key` header so a retry does not
   plan the keyword twice.
6. On `keyword_exists`, the problem has `existingId`. Offer to change that
   keyword with `update_keyword` instead.

## 4. Change a planned article

1. `get_keyword` to read the saved day and steering.
2. `update_keyword` with only the fields that change. `scheduledDate` moves
   the day, and `scheduledDate: null` takes the keyword off the plan with its
   steering. `steering.instructions` replaces the text. `steering.links`
   replaces every link, so send the full new list: to add one link, send the
   saved links and the new one. With `steering.links`, send the etag of
   step 1 as `ifMatch`. Aranx reads the title of each new page, so confirm
   with the user before you add a URL.
   On `precondition_failed` (412), someone changed the keyword after your
   read. Call `get_keyword` again, apply the same change to the new list,
   and retry once with the new etag.
   `steering.products: null` removes the products.
3. To change the search phrase, call `rename_keyword` after a clear yes. The
   keyword loses its search volume and difficulty for good. A new phrase,
   even a change of case, also loses the research, intent, and format of
   the old one. Pass `formatKey` to keep or set a format.
4. To replace an AI keyword with another one from keyword research, call
   `delete_keyword` after a clear yes. Research fills the free slot later.
5. After `generation_started`, the article is being written or is done.
   Steering can no longer change. Edit the article instead (workflow 6).

## 5. Monitor generation

1. `get_keyword` or `list_keywords` with `status`. `generating` means the
   article is being written. `generated` sets `articleId`.
2. `get_article` with that `articleId`. Check
   `warnings.unresolvedRequiredLinks`: links the writer could not place as
   asked. Report each one. The user can add it by hand with workflow 6.
3. `get_publish_status` shows the CMS post URL, the last push, and the last
   publish error.

## 6. Edit an article safely

1. `get_article` with `format: "markdown"` (the default). Keep the `etag`.
2. Change only what the user asked. Keep image URLs and unchanged blocks to preserve images and hidden formatting.
   Citations follow a moved block if its text and headings stay the same. Mark changed or repeated blocks again with `data-aranx-source="<id>"` using a `sources` id from `get_article`. For `passageStatus: "orphaned"`, mark a passage again or tell the user.
   If `get_article` returns `hasGrounding: false`, skip the grounding tools. Otherwise, read `get_article_sources` and call `preview_article_update` before removing cited text. Show lost facts and unchecked sentences. Use the preview etag to save. If preview returns 404, read the article again. Never use an update to test an edit.
3. Show the user the change (a short before and after) when it touches the
   body.
4. On an API connection (`platform.cmsType` is `API`) with webhooks on, the
   save sends `article.updated` and the receiver can apply it at once. Ask
   the user before this step there.
5. `update_article` with the changed fields, `contentFormat: "markdown"`,
   and `ifMatch` set to the etag. The answer has a new etag.
6. On `precondition_failed` (412), someone changed the article after your
   read. Call `get_article` again, apply the same change to the new body,
   and retry once with the new etag. If it fails again, stop and tell the
   user.
7. When the answer has `cms.pendingPush: true`, the live post still shows
   the old version. Ask the user, then call `repush_article`. When the
   article has no CMS post yet (`get_publish_status` shows
   `externalPostId: null`), the edit stays in Aranx: offer
   `publish_article` (section 7).
8. `get_publish_status` confirms the push. A sync conflict means the CMS has
   edits that Aranx did not import. Tell the user. Do not force a push.

## 7. Publish, unpublish, or delete

These change the live site. Name the article and the website, say what will
happen and how to undo it, and wait for a clear yes.

- `publish_article` sends the article to the CMS. Undo: `unpublish_article`.
- `unpublish_article` takes the post offline and keeps a draft. Undo:
  `publish_article`.
- `delete_article` deletes the article, its images, its keyword, and the CMS
  post. It cannot be undone. Offer `unpublish_article` first.

## 8. Change the schedule

1. `get_schedule`.
2. Tell the user what will change: the new publication days, or the pause.
   Planned keywords on removed days move to free slots, and moved keywords
   keep their new days even if the old days come back. Wait for a clear
   yes.
3. `update_schedule` with `publicationDays` (ISO weekdays, 1 is Monday)
   and/or `paused`. The answer reports `moved`.
4. Tell the user how many keywords moved.

## 9. Review changed sources

Aranx re-reads article sources on a schedule and never edits the article.

1. `list_articles` with `sourceReview: true` lists the articles with a
   finding. `sourceReviewCount` counts the sources.
2. `get_article_source_checks`. Each source with `check.reviewRequired`
   has a `findingId`, a `status`, a `quoteStatus`, and `evidence`.
3. Compare `evidence.before` and `evidence.after` with the passages that
   cite the source in `get_article`. Propose an edit, or a new source, and
   wait for a clear yes. Then `update_article` (section 6).
4. `review_article_source` with the `findingId`. A 409 means a newer check
   replaced it: read the checks again.
5. `recheck_article_source` reads a source again within minutes. Each read
   counts toward 10,000 checks per website and UTC month.
