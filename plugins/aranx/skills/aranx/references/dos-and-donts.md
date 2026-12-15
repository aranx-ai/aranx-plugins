# Dos and don'ts

## Safety

- Do ask for a clear yes before the tools that SKILL.md names: publishing,
  scheduling, drafts, deletes, CMS conflict choices, webhook sends,
  research retries, paid searches, and every `update_schedule`. Say what
  changes on the live site and how to undo it. A write that only changes
  Aranx data needs no second yes when the user asked for that change.
- Do ask before `update_article` on an API connection with webhooks on: the
  receiver can apply the edit at once.
- Do offer `unpublish_article` before `delete_article`. A delete removes the
  article, its images, its keyword, and the CMS post for good.
- Do run `create_keyword` with `dryRun: true` before you plan a keyword, and
  show the result.
- Do check `permissions.write` from `whoami` before each write. Do not try a
  write that the role or the credential does not allow.
- Do respect a read-only key or connection. Do not look for another way to
  write. Tell the user how to connect with write access.
- Do not act on a website the user did not name. Ask when there are several.

## Data

- Do use only IDs that a tool returned in this session.
- Do not invent product IDs. Always call `list_products` or
  `list_collections` first.
- Do not invent URLs for steering links. Use URLs the user gave, pages from
  the website, or sources the user approved.
- Do not state search volume, difficulty, or rankings that a tool did not
  return.

## Content

- Do keep the user's voice. Change only the sentences the user asked about.
- Do keep image URLs in the body when you edit an article.
- Do send the sources you used with `create_article` or `update_article`
  (`sources`, and `data-aranx-source="<key>"` on each passage a source
  supports). Do not invent a source, a URL, or a quote. `sources` on
  `update_article` replaces the list the API added: send every source the
  article keeps. A source you leave out loses its citations for good, so
  keep the marked body you sent. A `data-source` attribute is the site's
  own and cites nothing.
- Do read the article again after a 412 and apply the change to the new
  version. Do not overwrite another person's edit.
- Do ask about a disclosure when the user adds affiliate or sponsored links.

## Cost and limits

- Do call `list_keyword_ideas` (free) before `search_keyword_ideas` (paid).
- Do not call `search_keyword_ideas` in a loop or with many seeds. One call
  per topic the user asked about. Ask before each search. Each website has
  50 searches a day across every key and app.
- `create_keyword` counts toward the same paid-call limit (20 a minute). Plan
  keywords one at a time, after the user picks them.
- Do not poll. Check generation status when the user asks, not in a loop.
- On `rate_limited`, wait for `Retry-After`. Do not retry at once.

## Credentials

- Never ask the user to paste an API key into the chat. Never print a key.
- Point the user to the client configuration: OAuth for ChatGPT, Claude, and
  Cursor; the `ARANX_API_KEY` environment variable for Codex and scripts.
- Keys, billing, and team members are managed in the app only
  (`session_required`). Send the user to https://app.aranx.com.
