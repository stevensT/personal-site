# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Hard Rules
- Never delete or overwrite files without telling me first
- Always explain what you're about to do before doing it
- If you're unsure about something, ask — don't guess
- When introducing a new concept or pattern, briefly explain it
- Don't install new packages without asking me first

## Developer Context
I am new to software engineering. Explain your reasoning when making architectural decisions. Flag anything I should learn or understand before moving on. Don't assume I know the "obvious" approach.

I work across 3 computers — a desktop (preferred, bigger screen) and 2 laptops for travel — and I travel frequently. Projects must move between machines via Git/GitHub, never file-sync (e.g. OneDrive). Because of this, durable context belongs in committed files like this one, not in machine-local memory.

Note on my background: I'm new to *software development* specifically, not to IT in general. I have a networking/sysadmin/cybersecurity background (B.A.S. in Network Operations; A.A.S. in Systems Administration/Networking with a cybersecurity concentration) and run a home lab. Calibrate accordingly — I'm comfortable with systems, networking, and the command line, so don't over-explain those; do explain software-development and language/framework concepts.

## Workflow
- Write the plan/spec to `tasks/todo.md` and get my approval before writing code.
- Keep the "Where We Left Off" block at the top of `tasks/todo.md` current.
- Don't commit or push automatically. Commit only when I ask; push only when I
  explicitly say so. I often want to review changes before they're committed.
- At the end of a work session, update the "Where We Left Off" block. Then, once
  I've asked to commit, remember that pushing is what lets me resume on another
  machine via `git pull` — so prompt me to push before I switch computers.

## Project Status

Live at **https://stanferd.dev** (Cloudflare Pages, static output, auto-builds on
every push to `main`). All build phases (0–8) and the approved audit fixes are done; remaining work is content
(Career details, an `og:image`) and ongoing writing. Repo:
`github.com/stevensT/personal-site`.

## Tech Stack
- Framework: Astro 7 (static output)
- Styling: Tailwind CSS v4 (no `tailwind.config.js` — tokens live in `@theme` in
  `src/styles/global.css`)
- Language: TypeScript (strict mode)
- Package manager: npm (Node 22.12+)
- Hosting: Cloudflare Pages

## Setup

- `npm install` — install dependencies
- `npm run dev` — start the local dev server (http://localhost:4321)
- `npm run build` — type-check, build into `dist/`, then run regression tests
- `npm run preview` — serve the built `dist/` locally to test the production build
- `npm run gen:worldmap` — regenerate `src/data/world-dots.json` for the About map
- `npm run check` — run the TypeScript / Astro checker without building
- `npm test` — rerun the Node regression tests after a fresh build

Tests use Node's built-in runner. After a fresh build, run one file with
`node --test tests/site-controls.test.mjs`. Tests inspect actual control logic
and generated pages; `npm run build` fails on type errors or failed tests.
`@astrojs/check` and TypeScript are installed development dependencies.

**Machine switches:** never copy `node_modules` between computers/OSes — the bin
files lose their exec bit and symlinks break, which shows up as a
`Permission denied` on `astro` when you run `npm run build`. `node_modules` is
gitignored, so after switching machines just do a clean
`rm -rf node_modules && npm install` if the build fails oddly.

## Architecture

Static Astro site. Pages are built to plain HTML at build time. `BaseLayout`
keeps the early theme script and console egg; `site-controls.ts` binds the
shared theme, shortcut preference, and native Help dialog controls.

- `src/pages/` — file-based routing; each file is a route. Home (`index.astro`)
  is the terminal "app window"; `about`, `career`, `colophon`, and `blog/` are
  plain inner pages. `blog/[...slug].astro` renders one post per Markdown file.
  `tags/[tag].astro` builds tag archives; the blog index lists every tag.
- `src/layouts/` — `BaseLayout` (shared `<head>`, chrome, Help and control wiring;
  imports `global.css`; `wide` aligns the blog chrome at 1200px) and
  `BlogLayout` (article with a right Tags/Contents sidebar).
- `src/components/` — reusable UI: `Nav`, `Footer`, `AppWindow`, `PostCard`,
  `WorldMap`, `ShortcutHelp` (native dialog; no props). The prompt and cursor live in
  `index.astro` / `global.css` — they only ever had one caller.
- `src/scripts/site-controls.ts` — shared browser behavior, tested with storage
  and DOM fixtures; real focus/layout are verified in a browser.
- `src/scripts/post-contents.ts` — tracks the current h2/h3 section and its rail
  highlight without rewriting fragments or moving keyboard focus.
- `src/utils/tags.ts` — shared tag path encoder; preserves distinct labels and
  avoids inconsistent reserved percent-escape decoding in Astro static routes.
- `tests/` — Node checks for controls, section tracking, tag membership, contrast,
  generated links, dates, and markup.
- `src/content/blog/` + `src/content.config.ts` — the `blog` content collection.
  Add a post = drop a `.md` file (frontmatter: title, date, description, tags?).
- `src/styles/global.css` — Tailwind entry, design tokens via `@theme` (colors,
  fonts; light theme under `html[data-theme="light"]`), and blog `.post-body`
  prose styles.
- `src/data/world-dots.json` — generated by `scripts/gen-world-dots.mjs`
  (`npm run gen:worldmap`), consumed by `WorldMap`.
- `astro.config.mjs` — Tailwind Vite plugin + `site: 'https://stanferd.dev'`
  (used for canonical / Open Graph URLs); `compressHTML: true` preserves Astro 6
  inline spacing through the Astro 7 migration.
- `public/` — static assets served as-is (favicons, `humans.txt`, and `images/`
  for blog post diagrams).

### Design system
Terminal / CLI aesthetic, dark by default. Tokens: bg `#0d1117` (window),
`#010409` (desktop), text `#c9d1d9`, accent green `#1cb03a`, muted `#8b949e`.
Fonts: Space Grotesk (display), Newsreader (body), Space Mono (terminal/code),
loaded from Google Fonts. Light-theme accent is `#0f7625`, muted `#5a6270`.
`[d]` toggles theme; `[a]/[b]/[c]/[x]` navigate; `[h]` opens Help. Help is also
reachable by button on every page and contains a theme button and shortcut
off switch. Preferences persist when storage is available; with it blocked,
controls still work and the shortcut choice lasts only for the current page.

## Code Style
- Write clean, readable code over clever code
- Add comments explaining WHY, not just what the code does
- Every function needs a JSDoc comment describing what it does and its parameters
- Prefer explicit over implicit — no magic
- Keep files under 200 lines; split if larger

## Writing & Content
- Write site copy in Trevor's own plain, direct voice. Avoid AI-writing tells:
  hype/promotional words, em-dash overuse, forced rule-of-three, and filler like
  "serves as" / "a testament to." Plain over polished.
- When adapting content from a reference or example site, verify every claim
  against this actual project (colors, fonts, stack, facts). Never carry over the
  reference's details as if they're ours.

## Documentation
- Every new component needs a comment block explaining its purpose and props
- If a decision was non-obvious, leave a comment explaining why we did it this way
- `public/humans.txt` has a hand-maintained `Last update:` date (YYYY/MM/DD).
  Bump it whenever you ship a meaningful site change — it does not auto-update.