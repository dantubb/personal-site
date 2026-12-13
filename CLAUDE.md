# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A one-page personal site for Daniel Tubb in plain HTML and CSS: `index.html` + `styles.css`. There is no build step, package manager, linter or test suite.

**Constraint: no JavaScript.** The owner chose a pure-CSS dark-mode toggle knowing the choice won't persist across reloads. Don't add JS (e.g. localStorage persistence) unless asked.

## Running

`open index.html` — loads directly from disk; no server needed.

## How the theme works (spans both files)

- A visually hidden `<input type="checkbox" id="theme-toggle">` is the **first child of `<body>`**; the `<label class="switch">` in the header targets it. Keep the input outside `.page` and before it — focus styling uses the sibling selector `#theme-toggle:focus-visible ~ .page .switch`.
- The checkbox does not mean "dark". It means **"opposite of the OS theme"**. `:root` sets `color-scheme: light`, `:root:has(#theme-toggle:checked)` flips it, and both rules are mirrored inside `@media (prefers-color-scheme: dark)`. Any per-theme non-colour value (`--thumb-x`, `--press-shift`, `--icon`) must be set in all four of those blocks.
- All colours are tokens defined with `light-dark(light, dark)` and resolve from the current `color-scheme`. Add new colours the same way. `light-dark()` accepts only colours, so shadows are composed from colour tokens (`--shade` → `--shadow`).
- Requires modern browsers (`:has()`, `light-dark()`; roughly mid-2024+).

## Design conventions

- Apple-inspired: Apple system colours (`#f5f5f7` / black backgrounds, `#0066cc` / `#2997ff` accent), system font stack, frosted sticky bar, iOS-style switch, size-specific letter-spacing (tight on large headings).
- Bio text is `--secondary` with key phrases in `<strong>` at full text colour.
- Link icons are inline SVGs with `fill: currentColor` and `aria-hidden="true"`, so the link text remains the accessible name.
- Respect `prefers-reduced-motion`, `prefers-reduced-transparency` and `prefers-contrast` — the blocks at the end of `styles.css` must cover any new animation, blur or shadow.
