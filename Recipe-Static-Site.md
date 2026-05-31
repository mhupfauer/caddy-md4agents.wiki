# Recipe: static site

For Hugo, Jekyll, Eleventy, Astro `output: static`, or any pile of `.html`
files on disk.

## The shape

```
/var/www/site/                # what your generator produced
  index.html
  about.html
  posts/foo/index.html
  ...

/var/cache/md4agents/         # generated; safe to delete; grows lazily
  index.html.md
  about.html.md
  posts/foo/index.html.md
```

The first request to each HTML page pays the conversion cost (~ms);
every subsequent request — even after restart — serves from the sidecar.

## Caddyfile

```caddy
example.com {
    root * /var/www/site

    markdown_for_agents {
        root      /var/www/site
        cache_dir /var/cache/md4agents

        # Optional: focus the conversion on the article body.
        main_selector article
        strip_selectors nav footer aside ".site-chrome" "#cookie-banner"
    }

    file_server
}
```

That's the whole config for a typical Hugo/Jekyll deploy.

### What the directive order does

Caddy automatically orders `markdown_for_agents` immediately **before**
`file_server`. So the chain is:

```
request → markdown_for_agents → file_server
```

- Markdown-asking request → handler serves the `.md` itself (and never
  calls `file_server`).
- HTML-asking request → handler is a no-op and passes through to
  `file_server`.

This means any auth middleware placed by Caddy's default ordering (e.g.
`basicauth`, before `file_server`) runs *before* `markdown_for_agents`
and still protects markdown responses correctly. See the [FAQ](FAQ#authorization-placement)
for unusual orderings.

## Author-written Markdown wins

If you ship `posts/foo/index.md` alongside `posts/foo/index.html`, the
author-written file is served verbatim — no conversion, no sidecar.
Useful when:

- You have hand-tuned Markdown that the auto-conversion can't quite match
- You want a different structure for the agent representation
- You're testing a layout change without invalidating cache

The generator-vs-author distinction is purely the filename: `*.md`
sitting next to `*.html` is author-written; sidecars live at
`<cache_dir>/.../*.html.md` (double extension) and never collide.

## Pregeneration: warm the cache at startup

If you can afford a slower startup and want zero cold-start latency:

```caddy
markdown_for_agents {
    root /var/www/site
    pregenerate
}
```

On `Provision()` this walks `root`, finds every `*.html`, and converts
each one. RAM cost is bounded by `cache_size` × `cache_entry_bytes`.
Sidecars are written to disk regardless.

## Janitor: clean up sidecars for deleted pages

If your site shrinks over time (e.g. retired posts), opt in to periodic
orphan cleanup:

```caddy
markdown_for_agents {
    root /var/www/site
    janitor_interval 6h
}
```

Every 6h the janitor walks `cache_dir` and removes `*.html.md` sidecars
whose source HTML no longer exists. Cheap; runs in a background
goroutine.

## Test it

```sh
curl -sI https://example.com/posts/foo/ -H "Accept: text/markdown"
# Content-Type: text/markdown; charset=utf-8
# ETag: "..."
# Vary: Accept

# All three negotiation paths produce identical output:
curl https://example.com/posts/foo/
curl https://example.com/posts/foo/?format=md
curl https://example.com/posts/foo/index.md
```

ETag round-trip:

```sh
ETAG=$(curl -sI --compressed https://example.com/index.md | awk -F'"' '/^etag:/{print $2}')
curl -sI --compressed https://example.com/index.md -H "If-None-Match: \"$ETAG\""
# HTTP/2 304
```

## Common variations

### Disable the URL-suffix path (Accept-header only)

If `.md` URLs collide with your routing, turn the suffix off:

```caddy
markdown_for_agents {
    root /var/www/site
    url_suffix ""
}
```

Now Markdown is only available via `Accept: text/markdown` (or
`?format=md`).

### Strip more chrome

PaperMod, Astro starter themes, and similar tend to embed footers and
"go to top" buttons that translate badly. Throw them away pre-conversion:

```caddy
markdown_for_agents {
    root /var/www/site
    strip_selectors \
        "#cookie-banner" \
        ".comments" \
        ".social-share" \
        nav \
        footer \
        aside
}
```

(IDs are `#`-prefixed, which Caddyfile treats as a comment — quote them.)

### Sidecar dir on a separate volume

```caddy
markdown_for_agents {
    root      /var/www/site
    cache_dir /mnt/fast-ssd/md4agents-cache
}
```

Useful if `root` is on slow/network storage and you want the cache local.

## See also

- [Recipe: reverse proxy](Recipe-Reverse-Proxy) — for dynamic backends
- [Configuration](Configuration) — full directive reference
- [FAQ](FAQ)
