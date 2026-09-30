---
created: 2026-02-03T21:27
updated: 2026-09-14T17:10
---
# BLOG KNOWLEDGE BASE

**Generated:** 2026-02-03T21:34
**Commit:** 27b219f

## OVERVIEW
Blog content organized by year with mixed Korean/English posts. Each post is a
page bundle: a folder named after the post, holding the post itself and its
images.

## STRUCTURE
```
blog/
├── content/2025/<post>/<post>.md       # 2025 posts
│                      └── img/         # that post's images
├── content/2026/<post>/<post>.md       # 2026 posts
│                      └── img/
├── content/2026/RealMySQL 8.0/<post>/  # series get a folder of their own
└── content/index.md                    # site homepage, not a bundle
```

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| 2025 posts | content/2025/\<post\>/ | Previous year content |
| 2026 posts | content/2026/\<post\>/ | Current year content |
| A post's images | content/\<year\>/\<post\>/img/ | Owned by that one post |
| Technical posts | content/2026/RealMySQL 8.0/ | Series of technical tutorials |

## CONVENTIONS
- Year-based organization under content/YYYY/
- One folder per post, named exactly like the post's `.md` file. Quartz collapses
  the repeated tail (`<post>/<post>` → `<post>/index`), so the published URL stays
  `/YYYY/<post>/` — renaming the folder without the file, or vice versa, doubles
  the slug in the URL.
- A post's images live in its own `img/`; nothing is shared between posts
- Image filenames stay descriptive and unique (`reader_view.png`, not `01.png`) —
  `markdownLinkResolution: shortest` resolves `![[name.png]]` by filename
- Mixed Korean/English content maintained
- Frontmatter follows vault standards

## ANTI-PATTERNS (BLOG)
- NEVER create posts outside year-based directories
- NEVER reference an image that lives outside content/ (e.g. the vault's
  `attachment/img/`) — Obsidian resolves it, but Quartz only sees content/, so it
  silently 404s on the published site
- NEVER publish without proper frontmatter
- NEVER use inconsistent date formats
- NEVER put a colon in a post filename — Quartz slugifies it differently in file
  paths and in wikilinks, which breaks every `[[link]]` to that post

## PUBLISHING
Quartz v5 lives at `~/dev/personal/blog` (separate repo). `./publish.sh sync`
mirrors this folder into it; `./publish.sh preview` serves locally; `./publish.sh`
commits and pushes to the `v5` branch for GitHub Actions to deploy.

The local `plugins/bundle-links` transformer there resolves `[[post]]` wikilinks
to their bundle slug — without it, every post-to-post wikilink breaks, since page
bundle slugs all end in `index`.
