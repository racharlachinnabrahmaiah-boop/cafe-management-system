# Copilot instructions — KOPPEE (static HTML template)

Summary
- Small static Bootstrap-based website and demo POS page. No build system, tests, or server-side code. Changes are applied directly to HTML/CSS/JS files.

Quick start / preview
- Open `index.html` (or any other `.html` file) in your browser.
- Recommended local preview (hot reload): use VS Code Live Server or run a static server from repo root:
  - PowerShell: `python -m http.server 8000` then open `http://localhost:8000`.

Key files & directories
- `index.html` — main landing page (Bootstrap markup, carousel, sections).
- `POS.html` — self-contained Smart POS demo. Uses inline CSS and inline JS with global functions: `addItem(name,price)`, `changeQty(name,val)`, and `renderOrder()`.
- `js/main.js` — site-wide behavior. jQuery-based plugin init and small UI patterns (dropdown hover, carousel, datetimepicker).
- `css/style.css` and `css/style.min.css` — visuals; edit `style.css` (non-minified) and keep `style.min.css` in sync if you ship minified assets.
- `lib/` — third-party libraries (OwlCarousel, Tempus Dominus, easing). Replace files here when upgrading libraries and verify plugin init options in `js/main.js`.
- `img/` — assets. Some demo pages use external Unsplash URLs (POS.html) and some use local images (index.html).
- `READ-ME.txt` and `LICENSE.txt` — template metadata and license.

Project-specific conventions & patterns
- Minimal toolchain: there is no bundler, linter, or test runner. Keep changes simple and direct.
- Two JS styles coexist:
  - jQuery-style initialization and plugins in `js/main.js` (wrapped in IIFE, expects `jQuery` global).
  - Vanilla JS in `POS.html` (global `order` object and click handlers via `onclick="..."`). When modifying small POS behavior, changing inline scripts is acceptable; for larger refactors, extract POS logic into a new `js/pos.js` file and include it from the HTML.
- DOM updates: `POS.html` uses template literals and `innerHTML` to render the order table. Be careful with embedded quotes when changing templates (use backticks or escape quotes).
- Styling: prefer editing `css/style.css`. If you change class names, update markup across all pages (many files reference the same classes).

Integration points & external behavior
- Client-side only: no backend or API integration in the repository. All state is in-memory (e.g., `order` in `POS.html`).
- Plugins to be aware of: OwlCarousel (testimonials), Tempus Dominus (datetime pickers). Upgrading them can change initialization options used in `js/main.js`.

Debugging & manual testing
- Use browser DevTools (console, network) for interactive debugging. For visual changes, take before/after screenshots and test at multiple viewport widths (the template is responsive).
- If external images fail, use local replacements in `img/` and update `src` references.

PR guidance
- Keep changes focused, one logical change per PR.
- For visual or UX changes include: screenshots, steps to reproduce, and target browser(s).
- For library upgrades: upgrade files in `lib/` and verify plugin initialization in `js/main.js` and CSS compatibility.

Safe edit examples & notes
- POS quantity change uses `changeQty(name, val)` and deletes items when qty ≤ 0; search for these global functions before introducing new behavior.
- Example snippet (POS): `addItem('Black Coffee',150)` — prices are integers and rendered with `₹` (INR symbol) in the template; keep currency usage consistent.
- Avoid introducing a build step unless you add a short `README` and `package.json` documenting how to run it.

If something in the repo is unclear or you want a different level of detail (e.g., suggested refactor plan for `POS.html`), point to the file/area and I will update these instructions. Thanks!