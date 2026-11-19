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
- **Excalidraw / Whiteboard Sketch Style (Never Dark SaaS Bento Cards):** Render diagrams as organic hand-drawn whiteboard sketches (`rough.js`-style double-stroke cubic Beziers, diagonal `-41°` hachure shading, curved arrows with open V-heads, and `Shantell Sans` handwritten typography) that adapt cleanly to both Light Mode (`#fcfbf7` warm dot-grid paper) and Dark Mode (`#181920` chalkboard) via `--sketch-*` CSS variables in `main.scss` and `light.scss`.
- **Visual-First & Minimal Text:** Strip box text to the bare minimum (2–4 words per node, zero multi-line subtitle walls) so each diagram lands in 3 seconds while the prose carries detailed explanations. Break out wider on desktop (`.blog-diagram-card--wide` at `124%` width) for generous breathing room.
- **Valid XML & Unique DOM IDs:** Prefix any `<defs>` `id` attributes uniquely per file to prevent DOM ID collisions on multi-diagram pages, and validate every `<svg>` with an XML parser (`&amp;`, never raw `&`).

## Jekyll / Minimal Mistakes Build & Verification
- **Always Run `bundle exec jekyll build`:** Verify clean compilation after every content, `_includes/`, or SCSS edit so `_site/` stays current.
- **Verify Every Link:** Confirm all internal `/...` links resolve to real files in `_site/` (`permalink: /:categories/:title/`) and verify all external URLs before adding them—never guess URL slugs.
- **Minimal Mistakes Theme Safety:** Never reuse `.search__toggle` on custom navbar buttons (`assets/js/_main.js` binds it to hide `.initial-content`). For alternate theme stylesheets (`light.css` / `main.css`), declare both `<link>` tags as `media="all"` in `_includes/head.html` (with the default dark sheet second for no-JS fallback) so browsers treat both as render-blocking and script-blocking, then disable the inactive sheet with `media="not all"` in the synchronous inline `<script>` right after them. Never put `media="not all"` in static HTML for a sheet that JS activates on load, or browsers treat it as non-render-blocking and flash unstyled HTML (FOUC) on navigation.
