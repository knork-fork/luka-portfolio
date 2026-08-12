# luka-portfolio

Static personal site + blog. **No JS framework, no build tool, no package manager at
the root.** Pages are plain HTML assembled by bash scripts and served by two nginx
containers. Read this before exploring — it covers where almost everything lives.

## Where things are

| What | Path |
|---|---|
| **The only stylesheet you edit** | `containers/webserver/static/files/styles/style.css` |
| Client JS (only two files) | `containers/webserver/static/files/js/{blog,lightbox}.js` |
| Static pages (home, about, projects, 404) | `containers/webserver/static/pages/` |
| **Blog post source (Markdown)** | `containers/blog/templates/blogs/<slug>.md` |
| Generated post pages | `containers/blog/static/posts/*.html` — **generated, don't hand-edit** |
| Blog index page | `containers/blog/static/pages/index.html` — generated |
| Blog sitemap | `containers/blog/sitemap.xml` — generated |
| Page shell (navbar/footer/`<head>`) | `containers/blog/templates/components/base.html` |
| **Generated, never edit** | `containers/webserver/static/files/dist/` |

Routing: `containers/webserver/config/nginx.conf` proxies `^~ /blog` to the blog
container; `containers/blog/config/nginx.conf` maps `/blog/<slug>` → `/posts/<slug>.html`.

## CSS: read this before any styling change

`style.css` is one hand-written file, ~1660 lines, plain CSS with `:root` custom
properties. **No Tailwind, no preprocessor, no CSS modules.** Sections are marked with
`/* --- Name --- */` comments — `grep -n '^/\* ---' style.css` gives you the map in one
call, which is usually all the orientation you need.

Key tokens at the top: `--max-width: 800px` (→ `1100px` at ≥1100px), `html { font-size: 16px }`,
`body { line-height: 1.7 }`. A global reset zeroes all margins/padding, so list
`padding-left` has to be restored manually.

### ⚠️ The cascade trap — this file has bitten us before

There is **no CSS layering or specificity discipline** here; everything relies on source
order. Media queries add no specificity, so a `@media` block placed *before* the rules
it targets loses every tie and silently does nothing.

The general `@media (max-width: 600px)` block sits at the `/* --- Responsive --- */`
section, **which is before the blog-post rules**. Mobile post overrides once lived there
and never applied for months — the fix was a second `@media (max-width: 600px)` block in
`/* --- Mobile post layout --- */`, placed after all the `.post-*` rules.

**Rule of thumb:** put a responsive override *after* the base rules it overrides, and
verify in the built bundle rather than by eye:

```bash
grep -ob 'post-card{' containers/webserver/static/files/dist/style.*.css   # later byte wins
```

Breakpoints in use, in source order: `min-width: 1100px` (raises `--max-width`),
`min-width: 768px` (about page), `max-width: 600px` (general mobile),
`min-width: 1110px` (`.post-card` desktop padding), `max-width: 600px` (mobile post layout).

### Post page DOM (for selector work)

```
main.post
  header.post-header.<gradient>      full-bleed; no .page wrapper on this route
    div.post-header-inner            max-width column
      a.post-back  div.post-meta > ul.post-tags + time.post-date
      h1.post-title  p.post-lead
  div.post-body                      max-width column
    article.post-card
      div.post-content               rendered markdown
```

Inside `.post-content`: standalone images/videos are auto-wrapped in
`figure.post-figure` with the `alt` promoted to `<figcaption>`; `blog.js` wraps
`pre.hljs` in `.code-block` and injects `.code-copy-btn`; `lightbox.js` binds every
`.post-content img`.

## Blog post structure

A post is one Markdown file at `containers/blog/templates/blogs/<slug>.md`. **The
filename is the URL** — `foo.md` → `/blog/foo` — and must match `^[a-z][a-z0-9-]*$`
with no doubled or trailing hyphens.

Every file **must open on line 1** with `### metadata` and close the block with a
second `### metadata`. Exactly two fences, no more. All 13 keys below are required to
be present — an empty value is written as the literal `null`, never left blank:

```
### metadata
title: AI Makes You Faster, But Not More Productive
subtitle: Why speed alone does not always lead to faster delivery
card_label: AI Productivity
force_gradient: blog-card-grad-4

seo_description: An exploration of why AI can increase the speed of individual work...
embed_text: Why working faster with AI does not automatically translate into...

is_published: true
is_featured: true

tags: ["AI", "Engineering", "Productivity"]
topic: null

thumbnail: null

created_at: 2026-07-21T09:30:00+02:00
modified_at: null
### metadata
```

| Key | Rules |
|---|---|
| `title` | Falls back to the slug if empty. Drives `<h1>`, `<title>`, og/twitter titles |
| `subtitle` | Rendered as the `.post-lead` under the title, and on the blog card |
| `card_label` | Small label on the blog index card |
| `force_gradient` | `null`, or `blog-card-grad-0` … `blog-card-grad-5`. Header band + card share it; defaults to `blog-card-grad-0` |
| `seo_description` | `<meta name="description">` |
| `embed_text` | `og:description` + `twitter:description` |
| `is_published` | Exactly `true` or `false`. `false` = excluded from index **and sitemap** |
| `is_featured` | Promotes the post to the large card on `/blog` |
| `tags` | A **JSON array** (parsed with `jq`), e.g. `["AI", "Engineering"]` |
| `topic` | `null` or a string |
| `thumbnail` | `null` or a path |
| `created_at` | **Never `null`.** RFC-3339 with offset: `2026-07-08T22:57:57+02:00` |
| `modified_at` | `null` or the same RFC-3339 shape |

Tag links point at `/blog?tags=<slug>` where the slug is lowercased with spaces turned
into hyphens — that transform must stay identical to `slugify()` in `blog.js`, or the
tag filter silently fails to pre-select.

The metadata block is validated on every build (fence placement, all keys present,
`is_published` boolean, timestamp shapes, gradient range) and the build **fails** on a
violation, so mistakes here are loud rather than silent.

## SEO

`base.html` carries seven placeholders — `__PAGE_TITLE__`, `__META_DESCRIPTION__`,
`__OG_TITLE__`, `__OG_DESCRIPTION__`, `__OG_URL__`, `__TWITTER_TITLE__`,
`__TWITTER_DESCRIPTION__` — plus a fixed `robots`, `og:type`, `og:locale`,
`og:site_name` and `twitter:card` block that isn't per-page.

Per-post they're filled from metadata:

| Placeholder | Source | Fallback |
|---|---|---|
| `__PAGE_TITLE__` | `title` + ` — Luka Knežić` | slug |
| `__OG_TITLE__` / `__TWITTER_TITLE__` | `title` | slug |
| `__META_DESCRIPTION__` | `seo_description` | hardcoded site default |
| `__OG_DESCRIPTION__` / `__TWITTER_DESCRIPTION__` | `embed_text` | hardcoded site default |
| `__OG_URL__` | `https://luka-knezic.com/blog/<slug>` | — |

A `null` or missing value silently falls back to the site default, so a post with no
`seo_description` still ships valid tags — check the generated HTML rather than
assuming metadata took effect.

**Gotcha:** the `/blog` index page does *not* read metadata — its seven values are
hardcoded. Adding a placeholder to `base.html` means filling it in **two** places
under `containers/blog/scripts/` (the post renderer and the index renderer); miss one
and a literal `__FOO__` ships to production.

### Timestamps

- The visible byline is `<time class="post-date" datetime="YYYY-MM-DD">`, reading
  **"Updated \<date\>" when `modified_at` is set, otherwise "Published \<date\>"**.
- Sitemap `<lastmod>` uses `modified_at` if set, else `created_at`, emitted verbatim.
- **Editing a published post means setting `modified_at`** — nothing infers it from
  git or mtime.

### Sitemap & robots

`containers/blog/sitemap.xml` is regenerated by `build_blog_htmls.sh` and served at
`/blog/sitemap.xml` via an nginx `alias` (the file deliberately lives outside
`static/`). It lists the `/blog` index plus one entry per **published** post, sorted by
slug.

The `/blog` entry's own `lastmod` is **deliberately sticky**: the build diffs the
current post set against the previous sitemap and only re-stamps when a post is added,
removed, or its lastmod changed. This keeps a CSS-only rebuild from falsely telling
crawlers the listing changed. It looks like over-engineering — leave it alone.

`containers/webserver/static/robots.txt` allows everything and points at both
`/sitemap.xml` and `/blog/sitemap.xml`.

## Scripts

These three are the entire interface. Everything else under `containers/*/scripts/` is
an implementation detail they call — don't invoke it directly.

| Script | When |
|---|---|
| `scripts/create_blog_template.sh` | Starting a new blog post |
| `scripts/build_blog_htmls.sh` | Building posts — usually right after `create_blog_template.sh`, and after any Markdown edit |
| `containers/webserver/scripts/build.sh` | After any change to `style.css` or `js/*.js` |

`build.sh` needs Docker (it pulls an esbuild image). It wipes `dist/`, emits a
content-hashed `style.<md5>.css` plus a `<name>.<md5>.js` for every file in `files/js/`,
then rewrites
the matching tags across the webserver pages, the blog templates, the blog index and
every post: `<link href=… data-build="style.css">` and
`<script src=… data-build="<name>.js">`. The `data-build` attribute is the anchor the
rewrite keys on — keep it on any new tag you add, or it will never get a hashed path.

Expect a large but boring diff: old hashed files show as deleted and many HTML files
change by an attribute or two. Pass `--no-minimization` for readable output when
debugging.

## Running

```bash
docker compose up -d
```

webserver on `:24242` (start here — it proxies `/blog`), blog container on `:24243`.
Check whether it's already running before starting it.

## Known rough edges (not bugs to fix unasked)

- `.post-content table` is `width: 100%` with no scroll wrapper — wide tables overflow on mobile.
- `.code-copy-btn` is `opacity: 0` until `:hover` — unreachable on touch devices.
- `--max-width` bumps at 1100px but `.post-card` desktop padding kicks in at 1110px — a
  10px window where the layout shifts twice.
