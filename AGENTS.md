# AI Agent Instructions

## Git & Workspace Safety
- **Do NOT push** any changes to remote repositories without explicit approval from the user.
- **NEVER run `git add .` blindly.** Always verify `git status` first to ensure no unintended files (like `_site/`, `vendor/`, or `.DS_Store`) are being staged.
- **Check `.gitignore`** if untracked files appear in `git status` that should not be committed.
- Always follow the project's established conventions and style, and verify changes with existing tests and build tools.

## Blog Writing & Editorial Voice (`_posts/`)
- **Human, First-Person SRE/Builder Voice:** Write in a direct, conversational, opinionated voice matching existing posts (e.g., `Shameless AI`). Every sentence must earn its place; cut filler, throat-clearing, and academic padding.
- **Zero AI-Slop Markers:**
  - **NEVER** use emojis or em-dashes (`—`) in blog prose (use colons, commas, parentheses, or clean sentence breaks).
  - **No top disclaimer banners** (the author bio already states *"Opinions are my own."*).
  - **No bottom textbook bibliographies** (use sparse, verified inline links instead), no `toc: true` clutter unless requested, and no synthetic pseudo-math equations or contrived JSON/code snippets unless truly necessary.
- **Full-Arc Coherence on Pivots:** When retitling or reframing a post, audit the entire draft top-to-bottom to remove leftover framing, duplicate sections, or out-of-context tangents from earlier iterations.
- **Never Leak Internal Agent Rules into Content:** Never copy operator prompt instructions from global `GEMINI.md` or `AGENTS.md` into public blog posts unless explicitly asked.

## Inline SVG Diagrams (`_includes/*.html`)
- **Calm 2-Color Palette:** Use a clean matte-slate card (`#181c24` / `#1e232d`), at most **2 semantic accent colors** (`#2dd4bf` teal and `#f87171` coral) plus neutral slate text (`#e2e8f0` / `#94a3b8`), and zero neon glows or noisy background grids.
- **Legible Sizing & Breakout Width:** Use readable system sans-serif fonts (`12px–15px`) and break out wider on desktop (`width: 120%–124%` with negative `margin-left` at `@media (min-width: 1024px)`) so diagrams never feel cramped.
- **Visual Scanning & Valid XML:** Use simple geometric icons (e.g., brain/bot avatars) for fast scanning, prefix all `<defs>` / `<marker>` `id` attributes uniquely per file to prevent DOM ID collisions on multi-diagram pages, and validate every `<svg>` with an XML parser (`&amp;`, never raw `&`).

## Jekyll / Minimal Mistakes Build & Verification
- **Always Run `bundle exec jekyll build`:** Verify clean compilation after every content, `_includes/`, or SCSS edit so `_site/` stays current.
- **Verify Every Link:** Confirm all internal `/...` links resolve to real files in `_site/` (`permalink: /:categories/:title/`) and verify all external URLs before adding them—never guess URL slugs.
- **Minimal Mistakes Theme Safety:** Never reuse `.search__toggle` on custom navbar buttons (`assets/js/_main.js` binds it to hide `.initial-content`). For alternate theme stylesheets (`light.css` / `main.css`), toggle `media="all"` vs. `media="not all"` rather than `disabled` so browsers preload inactive skins without flicker.
