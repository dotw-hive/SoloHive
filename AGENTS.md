# AGENTS.md — SoloHive

Guide for AI coding agents (and humans) working on this repository.
Read this fully before changing anything.

## What SoloHive is

An open source, self-hosted blog engine that displays Hive blockchain
posts on the user's own domain. Pure client-side HTML, CSS, and vanilla
JavaScript. No backend. Drop the files on any static host, edit
`config.js`, done. The content lives on Hive; SoloHive is the
presentation layer.

## Mission and values

Help users organize and control their digital work with minimal
dependency on third-party services.

- **Values:** user ownership, simplicity, privacy, reliability, low dependency
- **Avoid:** vendor lock-in, feature bloat, unnecessary complexity,
  chasing trends that conflict with the mission

When in doubt, choose the simpler option with fewer dependencies.

## Hard rules (do not break these)

1. **No frameworks, no build tools, no npm, no bundlers.** Users edit
   these files by hand and deploy them as-is. Do not add React, Vue,
   Tailwind, TypeScript, minifiers, or a build step, even if it looks
   like an improvement.
2. **DOMPurify is a hard security requirement.** All rendered markdown
   must pass through it. If it fails to load, content rendering is
   blocked. Never make it optional or add a fallback that skips it.
3. **`config.js` must load before `app.js`.** Do not add `defer` or
   `async` to either script.
4. **Use the `siteUrl` constant** (trailing slash already stripped at
   startup), never `BLOG_CONFIG.siteUrl` directly.
5. **Never put `overflow-x: hidden` on `html` or `body`.** It breaks
   `position: sticky`.
6. **Keep new third-party dependencies at zero** unless the maintainer
   explicitly approves one. Ask first.

## File ownership

| File | Owner | Rule |
|------|-------|------|
| `config.js` | User | Users edit this. Document every option with clear comments. |
| `style.css` and `themes/*/style.css` | User | CSS variables are the customization surface. |
| `app.js` | Engine | Users should never need to touch it. |
| `index.html`, `post.html` | Shell | Only OG meta tags are user-edited. Otherwise hands off. |

Themes are CSS-only. `app.js` and `config.js` do not change between
themes, and HTML files rarely do.

## CSS and theme rules

CSS is where a well-meaning cleanup is most likely to break SoloHive,
because most of the markup is generated at runtime by `app.js`.

- **Do not delete "unused" selectors.** Classes such as `.comment-reply`,
  `.view-conversation`, `.yt-embed`, `.post-figure`, `.rep-badge`, and
  the `img[data-error="1"]` rule never appear in the static HTML. They
  are created by JavaScript. Purge tools and "dead code" cleanups will
  wrongly remove them.
- **Themes must be complete.** Every theme is a full drop-in
  `style.css`. Never strip, merge, or trim sections.
- **CSS variable names are a contract.** Themes, user customizations,
  and `app.js` depend on them. Do not rename or remove variables. The
  default theme and `y2k` use the `--color-*` names (for example
  `--color-accent`, `--color-border`). Check a theme's `:root` block
  before assuming which names it defines.
- **`app.js` injects a few styles at runtime** (the comment reply
  indent and the "View full conversation" link, in `initPage()`). They
  reference theme variables, so any variable name used there must exist
  in every theme. This has already caused one bug (wrong variable
  names), so verify names against the actual `:root` block.
- **Known layout traps:** `overflow-x: hidden` on `html`/`body` breaks
  sticky positioning. `height: auto !important` on `.post-body img`
  exists to stop avatar sizing from cascading into post images.
- **No minifying or bundling CSS.** Keep it readable and commented.
- **Performance changes need a measured reason.** State what is slow
  and how you measured it. Do not swap techniques just because they are
  trendier.
- **A theme's look is intentional.** For example, `y2k` uses zero border
  radius and always-underlined links on purpose. Do not "clean up" a
  theme toward a different style.

## Architecture

`app.js` is one file with numbered sections:

1. Page init helpers (favicon, analytics, dark mode, Open Graph tags)
2. Hive API (`hiveCall` with fallback nodes, post and comment fetching)
3. Content sanitizers (`sanitizePostBody`, `sanitizeCommentBody`)
4. Renderers (`renderMarkdown`, `linkMentionsAndTags`)
5. Utility helpers
6. Sidebar
7. Index page (post list, pagination)
8. Post page (single post, comments)

Auto-init at the bottom of the file detects the page by element ID and
calls `initIndex()` or `initPost()`.

Data flow: browser loads static files, `app.js` reads `BLOG_CONFIG`,
`hiveCall()` fetches from the Hive API with node fallback, content is
sanitized, rendered, passed through DOMPurify, then injected into the DOM.

## Hive-specific knowledge

- `get_discussions_by_blog` returns at most 20 results per call, so
  the maximum `postsPerPage` is 19 (one extra is fetched to detect a
  next page).
- Blog feeds include reblogs. Filter with
  `post.author === BLOG_CONFIG.hiveUsername`.
- Hive cursors are inclusive. Skip the first item on subsequent
  batch fetches. Batch fetching is capped at 5 per page load.
- Community mode uses `get_discussions_by_created` with the community
  tag. Single-user mode uses `get_discussions_by_blog`.
- Reputation is a raw integer, decoded to a 0-100 scale by
  `decodeReputation()`.
- Post bodies are markdown mixed with HTML from many apps. Always
  sanitize.
- PeakD inserts image filenames as alt text. The caption renderer
  filters these out.
- HiveBuzz posts achievement comments as HTML tables with markdown
  inside cells.
- `<center>` tags prevent marked.js from parsing markdown inside them.
- `get_content_replies` returns one level only. Comment threads are
  fetched recursively to a depth of 2 (`fetchCommentsRecursive`), and
  deeper threads link out to the user's configured Hive frontend.
- `post.html` only displays posts allowed by `restrictPostsTo`
  (default: the configured owner or community). This prevents URL
  parameter tampering. Do not weaken it.

## Config options worth knowing

`hiveUsername`, `hiveCommunity`, `hiveFrontend`, `restrictPostsTo`,
`siteTitle`, `siteTagline`, `siteUrl`, `postsPerPage`, `defaultTag`,
`showComments`, `minCommentReputation`, `ogDefaultImage`, `favicon`,
`htmlLang`, `analyticsCode`, plus sidebar and footer slots. New options
must default to the existing behavior so current installs are unaffected.

## Known limitations (not bugs)

- Open Graph tags are set by JS, so crawlers that do not run JS read
  the static defaults in the HTML.
- Opening files via `file://` breaks YouTube embeds and some fetches.
  Test on a local server or live host.
- Some static hosts cache aggressively. Updated files may not appear
  immediately.

## Workflow preferences

- **Output complete files, not snippets or partial diffs.** The
  maintainer is not a deep JavaScript developer and loses their place in
  large manual edits. When you change a file, give the whole file.
- Explain changes briefly in plain language, and suggest a short commit
  message.
- Test on real Hive data before calling something done.
- Ask before adding features. Keep the project small and focused.
- Match the existing code style: plain functions, clear comments,
  no clever abstractions.

## Before you finish a change

- [ ] No new dependencies, build steps, or frameworks
- [ ] DOMPurify still guards all rendered content
- [ ] No CSS selectors or variables removed or renamed
- [ ] Any variable used in injected styles exists in every theme
- [ ] New config options are documented in `config.js` and default safely
- [ ] This file is updated if architecture or rules changed
