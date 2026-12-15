# Aranx errors

Every error has a `code` and usually a hint with the next step. Over REST it
is `application/problem+json` with `type`, `title`, `status`, `detail`,
`code`, `requestId`, and sometimes `errors[]`, `hint`, `etag`, or
`existingId`. In MCP the tool result is an error whose text ends with the
hint. Full list: https://docs.aranx.com/api-reference/v1/errors.

Rules:

- Follow the hint. It names the tool or the field to fix.
- Never retry a 4xx error with the same input. Fix the input first.
- Retry a 429 only after the seconds in `Retry-After`. A daily budget
  waits until 00:00 UTC, and the monthly create limit until `resetsAt`.
- Retry a 500 or 503 at most twice, with a pause. Then report the
  `requestId` to the user. A 500 after an edit can mean the edit was
  saved: read the resource before you send it again.
- Over REST, a retry with the same `Idempotency-Key` gets the stored
  answer, errors included, once a paid request was sent. A new key runs
  the request again and a paid one is paid again.

| Code | Status | What it means | What to do |
| --- | --- | --- | --- |
| `unauthorized` | 401 | No key or token | Connect the app again, or set the API key in the client configuration |
| `invalid_key` | 401 | The key is wrong, expired, or revoked | Ask the user to create a new key in the app |
| `invalid_token` | 401 | The OAuth token expired or was revoked | Connect the app again |
| `cms_key_not_accepted` | 401 | A CMS connection key (`arx_sk_`) was used | Use a personal key (`aranx_user_`) or OAuth |
| `subscription_required` | 402 | The website has no trial or subscription | Tell the user to activate it in the app |
| `forbidden` | 403 | The role does not allow this action | Tell the user; a website admin or manager must do it |
| `key_read_only` | 403 | The key or connection may only read | Ask the user to connect again with read and write |
| `session_required` | 403 | The action runs only in the app | Send the user to https://app.aranx.com |
| `not_found` | 404 | It does not exist, or this credential cannot read it | Call `whoami` or the list tool again for a valid ID |
| `generation_started` | 409 | The article is being written or is done | Edit the article instead of the keyword |
| `keyword_exists` | 409 | The plan already holds the keyword | Use `existingId` with `update_keyword` |
| `slot_taken` | 409 | The day has no free slot | Pick a day from `nextFreeSlots` of `get_schedule` |
| `no_free_slot` | 409 | The plan has no free slot | Add publication days, or pick a later date |
| `not_shopify` | 409 | The website does not publish to Shopify | Do not send products |
| `no_cms_connection` | 409 | The website has no publishing connection yet | The user connects a CMS in the app |
| `no_api_connection` | 409 | The website does not publish through the Aranx API, so it has no webhook | Read `get_publishing_connection`; webhooks exist only on API websites |
| `backlinks_off` | 409 | The website does not track backlinks | Tell the user; tracking starts when the website is activated |
| `catalog_not_connected` | 409 | Aranx cannot read the Shopify catalog | The user reconnects Shopify with product access |
| `market_not_supported` | 409 | No keyword data for the website's market | Use `list_keyword_ideas` or the user's topics |
| `article_busy` | 409 | A publish or sync writes the article now | Wait a few seconds, then read and retry |
| `article_changed` | 409 | The article changed during an edit without `ifMatch` | Read it again and send the etag as `ifMatch` |
| `article_trashed` | 409 | The article is in the trash | Ask the user whether to restore it first |
| `source_finding_stale` | 409 | A newer source check replaced the finding you reviewed | Read `get_article_source_checks` again and review the new `findingId` |
| `slug_taken` | 409 | Another article has this slug | Pick another slug |
| `context_run_active` | 409 | Research on the website runs now | Wait for it, then retry |
| `idempotency_in_progress` | 409 | The same Idempotency-Key still runs | Wait, then retry with the same key |
| `idempotency_receipt_too_large` | 409 | The write ran once; its answer was too large to store for a retry | Read the resource to see the result; do not send the write again |
| `precondition_failed` | 412 | The article or keyword changed since your read | Read it again, apply the change, retry once |
| `precondition_required` | 428 | `steering.links` came without the keyword's etag | Read it with `get_keyword` and send its etag as `ifMatch` |
| `invalid_input` | 422 | A field is not valid; `errors[]` lists each one | Fix the listed fields |
| `invalid_steering` | 422 | A link, a product, or the instructions are not valid | Fix the steering, see steering.md |
| `unsupported_content` | 422 | The body has scripts, iframes, or unsafe URLs | Remove that markup |
| `idempotency_key_reused` | 422 | The Idempotency-Key was used with another body | Use a new key |
| `rate_limited` | 429 | Too many requests or paid calls in a minute | Wait for `Retry-After`; do not loop |
| `monthly_create_limit` | 429 | The website created 5,000 articles from supplied content this UTC month. Dry runs and refused calls do not count. | Tell the user; send the rest after `resetsAt` |
| `monthly_image_limit` | 429 | The images copied for those articles this UTC month reach 20 GB, or this article's images would pass it. `limit` and `used` are bytes. `errors` lists images that also failed to download. | Tell the user; send it with fewer images, or after `resetsAt` |
| `monthly_source_check_limit` | 429 | The website used its 10,000 source checks this UTC month | Tell the user; checks resume after `resetsAt` |
| `internal_error` | 500 | Aranx failed | Retry later; report the `requestId` |
| `provider_unavailable` | 503 | A data provider did not answer | Retry in a minute; over REST, with a new `Idempotency-Key`, and the search is paid again |
