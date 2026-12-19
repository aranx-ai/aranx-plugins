---
name: aranx
description: Plan, steer, and edit the SEO blog articles that Aranx writes and publishes for the user's websites, through the Aranx MCP server or REST API. Use when the user asks what Aranx will publish, wants article or keyword ideas, wants to plan an article with instructions, links, or Shopify products, wants to change the publication days, or wants to read, fix, or re-publish an Aranx article. Do not use it to connect a custom CMS to Aranx webhooks; the aranx-api-integration skill covers that.
license: Apache-2.0
compatibility: Needs the Aranx MCP server (https://api.aranx.com/api/mcp) or the REST API (https://api.aranx.com/v1), with an OAuth connection or an Aranx API key.
metadata:
  author: aranx
  version: '0.2.2'
---

# Aranx

Aranx researches keywords, writes SEO articles, and publishes them to the
user's CMS (WordPress, Shopify, Webflow, Wix, or a custom site) on a schedule.
Each planned article is a keyword. Steering on a keyword tells the writer what
to cover, which links to place, and which Shopify products to feature.

The user's explicit instructions win over this skill. If the user asks for
something this skill advises against, say what the risk is once, then do what
the user asked within their permissions.

## Start every session

1. Call `whoami`. It returns the credential (`access` is `read` or `write`,
   `websiteIds` is null for every website) and each website with its
   `websiteId`, `role`, and `permissions.write`.
2. If the user has several websites and did not name one, ask which one.
   Never guess a `websiteId`.
3. Call `get_website` for that website. It returns the CMS
   (`platform.cmsType`), the Shopify catalog state, and the schedule.
4. Before any write, check `permissions.write` for that website. When it is
   false, do not try the write. Tell the user why: the role is VIEWER, or the
   key or connected app is read-only. A read-only connection can be
   reconnected with read and write access.

## Tools by task

| Task | Tools, in order |
| --- | --- |
| See the plan | `list_keywords`, then `get_keyword` for one entry |
| See the schedule | `get_schedule` |
| Change publication days or pause | `update_schedule` (ask first) |
| Find ideas | `list_keyword_ideas` (free), then `search_keyword_ideas` (paid, ask first) |
| Plan an article | `create_keyword` with `dryRun: true`, confirm, then without it |
| Change a planned article | `get_keyword`, then `update_keyword` |
| Take an article off the plan | `update_keyword` with `scheduledDate: null` |
| Rename a planned article | `rename_keyword` (asks first, clears the search data) |
| Remove a planned article | `delete_keyword` (asks first, cannot be undone) |
| Pick Shopify products | `get_catalog_status`, `list_collections`, `list_products`, `get_product` |
| Read articles | `list_articles`, then `get_article` |
| Add an article the user wrote, or move a post from another blog | `create_article` with `dryRun: true`, then again without it (ask first unless `status` is `local`). The body must be in the website's `contentLanguage` |
| Edit an article | Read `get_article`. If `hasGrounding` is true, check `get_article_sources` and preview citation changes. Call `update_article` with the etag, then `repush_article` when `cms.pendingPush` is true |
| Name the author of an article | `list_authors`, then `update_article` with `authorId` (`null` removes it). API connections get the author; WordPress, Shopify, Webflow, and Wix pushes do not send it |
| Add, rename, or remove an author | `create_author`, `update_author` with the etag, `delete_author` (ask first: its articles lose the author) |
| Check a CMS push | `get_publish_status` |
| Fix sources that changed | `list_articles` with `sourceReview: true`, `get_article_source_checks`, then `review_article_source` once the article is right |
| Publish, unpublish, delete | `publish_article`, `unpublish_article`, `delete_article` (ask first) |

Load the reference files when the task needs them:

- `references/workflows.md`: step by step for each task above.
- `references/steering.md`: link kinds, rel values, disclosures, and products.
- `references/errors.md`: the common error codes and the fix for each.
- `references/dos-and-donts.md`: safety and cost rules. Read it before the
  first write in a session.

## Rules that always apply

- Confirm before a change that reaches the live site, cannot be undone,
  or uses a paid search. Show what will change and wait for a clear yes.
  These tools always need it: `create_article` (unless `status` is
  `local`), `publish_article`, `unpublish_article`,
  `delete_article`, `set_article_draft`, `schedule_article`,
  `reschedule_article`, `unschedule_article`, `repush_article`,
  `publish_local_articles`, `set_publishing_method`, `keep_cms_version`,
  `use_aranx_version`, `restore_article_sync_version`,
  `send_article_webhook`, `resend_webhook_delivery`, `send_test_webhook`,
  `delete_keyword`, `rename_keyword`, `remove_competitor`,
  `remove_customer_profile`, `retry_research`, `search_keyword_ideas`, and
  `update_schedule` (paused or `publicationDays`).
- Every other write changes only Aranx data. Its `destructiveHint: true`
  means it replaces a value. When the user asked for that exact change,
  the request is the confirmation.
- `update_keyword` has `openWorldHint: true` because Aranx reads the page
  title of each new link. Confirm it only when `steering.links` adds a URL
  the keyword does not have yet. Other changes to a planned keyword need
  no confirmation.
- `update_article` on an API connection (`platform.cmsType` is `API`) with
  webhooks on sends `article.updated`, and the receiver can apply it at
  once. Confirm before the edit there. On another CMS, call
  `repush_article` only when the answer has `cms.pendingPush: true`, and
  confirm before the push. An article with no CMS post yet goes live with
  `publish_article`.
- Run `create_keyword` with `dryRun: true` first. Show the user the day,
  the slot, the warnings, and the steering. Then plan it for real.
- If `get_article` returns `hasGrounding: true`, read `get_article_sources` before editing. Use `preview_article_update` before removing cited text. Review lost citations and unchecked sentences in `groundingDiff`. Apply the same fields with the preview `etag` as `ifMatch`.
- Otherwise, `update_article` needs the etag from `get_article` as `ifMatch`.
- `update_keyword` replaces every link in `steering.links`. Start from `get_keyword` and send its etag as `ifMatch`.
- Use only IDs that a tool returned in this session: website, keyword,
  article, product, and collection IDs. Never invent or reuse an ID from
  memory.
- `search_keyword_ideas` is paid, needs write access, and has a daily
  budget per website. Call it once per topic, after the user agrees. Use
  `list_keyword_ideas` first. Never loop over seeds.
- Keep the user's voice. Change only what the user asked for in an article.
  Do not rewrite other paragraphs.
- Never ask the user to paste an API key into the chat. Keys go in the
  client configuration or the `ARANX_API_KEY` environment variable.
- Every error has a `code` and a hint. Follow the hint. Never retry the same
  write with the same input after a 4xx error.

## Answer format

- Name the website and the dates you mean. Show dates as the user's calendar
  days (`YYYY-MM-DD`), and say that time slots are in the website timezone
  from `get_schedule`.
- For a plan, show a short table: date, keyword, status, and steering
  summary.
- After a write, say what changed and how to undo it. Each tool description
  names the undo step.
- When a tool refuses, quote the error code and say the next step from its
  hint.

## Without MCP

The same operations are REST resources under `https://api.aranx.com/v1`
(`GET /v1` lists them). Send `Authorization: Bearer <key>`. Writes accept an
`Idempotency-Key` header. Article edits take `If-Match`. Errors are
`application/problem+json` with `code` and `hint`. Docs:
https://docs.aranx.com/api-reference/v1/overview.
