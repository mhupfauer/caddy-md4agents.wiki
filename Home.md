# caddy-md4agents

A Caddy v2 HTTP middleware that serves a Markdown rendition of HTML pages
when a client — typically an AI agent — negotiates for it. Implements
Cloudflare's [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/)
convention on top of Caddy's static and dynamic handlers.

Live reference deployment: <https://hupfauer.one> — try
`curl https://hupfauer.one/ -H "Accept: text/markdown"`.

## Docs

- **[Installation](Installation)** — `xcaddy build`, Docker, image tags
- **[Configuration](Configuration)** — every directive, defaults, what each one does
- **[Recipe: static site](Recipe-Static-Site)** — Hugo / Jekyll / any HTML on disk
- **[Recipe: reverse proxy](Recipe-Reverse-Proxy)** — dynamic backend, capture-and-convert
- **[FAQ](FAQ)** — Caddyfile gotchas, auth ordering, cache invariants

## What it does, in one paragraph

Mounts as a Caddy handler before `file_server` (or any upstream). On every
request it (a) decides whether the client asked for Markdown, (b) if yes,
either serves an author-written `*.md`, a cached sidecar, or converts the
HTML on the fly, (c) writes `Content-Type: text/markdown; charset=utf-8`
with a strong `ETag` and `Vary: Accept`. Same URL, same auth, same upstream
— just a different representation.

## Coverage

![Coverage](coverage.svg)

[View the full HTML coverage report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/mhupfauer/caddy-md4agents/coverage.html) — per-file, per-line annotated source coverage. Auto-updated by CI on every push to `main`.

Raw assets (updated each CI run):

- `coverage.svg` — badge
- `coverage.html` — full report (HTML)
- `coverage.log` — coverage summary text

## Links

- [Repository](https://github.com/mhupfauer/caddy-md4agents)
- [Module docs on caddyserver.com](https://caddyserver.com/docs/modules/http.handlers.markdown_for_agents)
- [Container image (GHCR)](https://github.com/users/mhupfauer/packages/container/package/caddy-md4agents)
- [Releases](https://github.com/mhupfauer/caddy-md4agents/releases)
