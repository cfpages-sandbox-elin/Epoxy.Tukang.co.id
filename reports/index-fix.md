# Index Fix Report

- Mode: apply
- Fixes: canonical, noindex, title, meta_description, images_alt, schema, sitemap
- Files scanned: 33
- Files changed: 3

## Changes by fix

| Fix | Changes |
|---|---:|
| canonical | 2 |
| meta_description | 2 |
| noindex | 1 |
| schema | 1 |
| title | 1 |

## Self-verification (audit before vs after)

| Verdict | Before | After |
|---|---:|---:|
| WORTHY | 29 | 31 |
| FIX-FIRST | 1 | 1 |
| NOT-INDEXABLE | 3 | 1 |
| Regressions | - | 0 |

## Per-file (first 200)

| File | Changes |
|---|---|
| `404/index.html` | canonical inserted -> https://epoxy.tukang.co.id/404/, robots noindex removed, meta description inserted (160) |
| `category/uncategorized/index.html` | meta description inserted (85) |
| `feed/index.html` | canonical inserted -> https://epoxy.tukang.co.id/feed/, title: 'Redirecting...' -> 'Redirecting... - epoxy.tukang.co.id', BreadcrumbList JSON-LD injected |
