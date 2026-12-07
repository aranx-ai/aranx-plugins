# Keyword steering

Steering is part of `create_keyword` and `update_keyword`:

```json
{
  "steering": {
    "instructions": "Compare 5 trail shoes for wide feet. Mention our 30-day return policy.",
    "links": [
      { "url": "https://shop.example.com/pages/returns", "kind": "internal", "anchor": "30-day returns" },
      { "url": "https://www.example.org/study", "kind": "reference" }
    ],
    "products": { "mode": "auto", "max": 4 }
  }
}
```

Steering can change until generation starts. After that, the tools answer
`generation_started`.

## Instructions

Up to 2000 characters. Write what the user wants: the angle, the audience,
the points to cover, facts to state, and things to avoid. Use the user's own
words where you can. Do not add claims the user did not make. `null` clears
the instructions.

## Links

Up to 10 links. Each has `url`, an optional `kind`, and an optional `anchor`
(at most 120 characters; omit it and the writer picks the anchor text).

| kind | Use it for | What the article gets |
| --- | --- | --- |
| `internal` | A page of this website that the article must link | Link in the same tab, no rel |
| `reference` | An outside source the article must cite | `target="_blank"`, `rel="noopener"` (followed) |
| `affiliate` | An affiliate link the article must contain | `target="_blank"`, `rel="sponsored nofollow noopener"` |
| `sponsored` | A paid placement the article must contain | `target="_blank"`, `rel="sponsored nofollow noopener"` |
| `research_only` | A page the writer reads for facts | Never linked |

Without a `kind`, a URL on the website's own domain becomes `internal` and
any other URL becomes `reference`. Set the kind when you know it.

Choose the kind this way:

- The user gets paid for the click or the sale: `affiliate`.
- A partner paid for the mention: `sponsored`.
- The user wants the source cited: `reference`.
- The user wants the facts but no link (a competitor, a paywalled study):
  `research_only`.
- A page on the user's site: `internal`.

### Disclosure for paid links

Aranx sets the `sponsored` rel on affiliate and sponsored links. It does not
add a disclosure sentence. Many markets require one (for example, the US FTC
rules on endorsements). When the user adds an `affiliate` or `sponsored`
link, ask whether the article needs a disclosure. If yes, add the wording to
`steering.instructions`, such as: "Add this sentence before the first
affiliate link: We earn a commission if you buy through these links." Use
the user's wording when they have one.

### Required links

The writer must place every link that is not `research_only`. After
generation, `get_article` lists the links it could not place in
`warnings.unresolvedRequiredLinks` (`missing`, or `anchor_text` when the
anchor differs). Report them. The user can add them with `update_article`.

`update_keyword` with `steering.links` replaces every saved link. Read the
links with `get_keyword`, change the list, and send the full list with the
etag as `ifMatch`. `[]` removes all links. A link that stays in the list
keeps its title. A `research_only` link keeps the kind and anchor it had
before, and the Planner restores them when the user turns "Research only"
off.

## Products (Shopify only)

The website must publish to Shopify and share its catalog with Aranx. Check
with `get_catalog_status` (`connected: true`) or `get_website`. Otherwise the
tools answer `not_shopify` or `catalog_not_connected`.

| mode | Input | Products the article features |
| --- | --- | --- |
| `products` | `productIds`: 1 to 6 IDs | Exactly these, in this order |
| `collection` | `collectionId`, `max` 1 to 6 (default 4) | The products of the collection closest to the keyword |
| `auto` | `max` 1 to 6 (default 4) | The products of the whole catalog closest to the keyword |

- Take IDs only from `list_products`, `get_product`, or `list_collections`.
  Never build an ID from a product name or a URL.
- Only `ACTIVE` products can be featured.
- Pick `products` when the user names products. Pick `collection` when the
  user names a category of products. Pick `auto` when the user wants
  products but names none.
- Product pages become internal links. Product photos are references for the
  article images, so the images show the real products.
- `products: null` removes the products.

## Checks before you send

- The website matches the user's request.
- Every URL is a full `https://` URL that the user gave or approved.
- Each paid link has the right kind, and the user decided on a disclosure.
- Run `create_keyword` with `dryRun: true` first and show the result.
