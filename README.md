# AriXport Flow – Doc Mode for WordPress

**AriXport Flow – Doc Mode for WordPress** is an experimental code-only preview for a document-oriented publishing layer on top of WordPress.

It transforms regular WordPress content into a focused document view with a floating toolbar, zoom controls, automatic document structure, table and figure references, keyboard shortcuts and print/PDF optimization.

> Current status: `v0.1.0-code-preview`  
> This is an early standalone HTML/CSS/JavaScript prototype and not a production-ready WordPress plugin yet.

---

## What is Doc Mode?

Doc Mode is a frontend-based document view concept for WordPress.

Instead of treating WordPress content only as a classic website page or blog post, Doc Mode explores a document-oriented layer that can be activated on top of existing content.

The goal is to make WordPress content easier to read, structure, reference, review and export.

Doc Mode can be understood as a bridge between:

- classic WordPress publishing
- document-oriented reading
- academic or technical article layouts
- structured references
- print/PDF workflows
- future semantic publishing flows

---

## Current Features

The current code preview includes:

- floating Doc Mode toolbar
- Doc Mode toggle
- zoom controls from 50% to 200%
- academic layout preset
- automatic table of contents
- support for heading levels H2, H3 and H4
- automatic table references
- automatic figure references
- page indicator while scrolling
- print/PDF optimization
- fullscreen toggle
- keyboard shortcuts
- localStorage-based state persistence
- WordPress content area fallback detection
- basic accessibility support with ARIA attributes
- MutationObserver-based update handling for dynamic content changes

---

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `d` | Toggle Doc Mode |
| `t` | Toggle layout theme |
| `+` | Zoom in |
| `-` | Zoom out |
| `f` | Toggle fullscreen |
| `p` | Print / PDF export |

Shortcuts are ignored while typing inside input fields or textareas.

---

## Project Status

This repository currently contains a **code-only preview**.

It is intended to demonstrate the core interaction model and technical direction of Doc Mode for WordPress.

It is not yet packaged as a WordPress plugin and should not be used in production environments without further review, hardening and integration work.

---

## Repository Structure

```text
doc-mode-for-wordpress/
│
├── README.md
├── LICENSE
├── .gitignore
└── prototype/
    └── doc-mode-for-wordpress.html
```

Recommended location for the current prototype:

```text
prototype/doc-mode-for-wordpress.html
```

---

## Usage

Open the prototype HTML file directly in a browser or test the code manually in a controlled WordPress development environment.

For manual WordPress testing, the script expects a content area such as:

```html
<div id="arixpf-content-root">
    ...
</div>
```

If no explicit `#arixpf-content-root` exists, the script tries to detect common WordPress content containers such as:

- `.entry-content`
- `article`
- `main`
- `body` as fallback

---

## WordPress Content Detection

Doc Mode uses a fallback strategy to identify the relevant content area:

1. `#arixpf-content-root`
2. `.entry-content`
3. `article`
4. `main`
5. `body`

This allows the prototype to work across different themes and simple static test documents.

---

## Print and PDF Export

The current version includes print-specific CSS rules for:

- hiding typical theme elements
- hiding the Doc Mode toolbar
- keeping tables, figures and protected elements together
- resetting transforms before printing
- improving PDF output readability

The print flow is currently handled through the browser's native print dialog.

---

## Accessibility Notes

The current prototype includes basic accessibility improvements such as:

- `aria-label` attributes for toolbar controls
- `aria-pressed` states for toggle buttons
- `role="navigation"` for the generated table of contents
- semantic heading roles for generated TOC section labels
- `aria-live` for the zoom indicator

Accessibility support is still experimental and should be reviewed before production use.

---

## Technical Notes

The prototype is written in plain HTML, CSS and JavaScript.

There are currently no external dependencies.

The script uses:

- a guarded initialization flag: `window.arixpfInitialized`
- localStorage for persistent UI state
- MutationObserver for content updates
- requestAnimationFrame for scroll-based page indicator updates
- CSS transforms for zoom handling

Main namespace/prefix:

```text
arixpf
```

---

## Roadmap

Possible next steps:

- package as a real WordPress plugin
- split CSS and JavaScript into separate assets
- add WordPress enqueue integration
- add plugin settings page
- add per-post activation
- add user role permissions
- add shortcode or block integration
- add export presets
- add semantic metadata support
- add JSON/JSON-LD preparation
- integrate with AriXport Flow
- integrate with Arimetion Publish

---

## Project Context

Doc Mode for WordPress is part of the broader **AriXport Flow** and **Arimetion Publish** concept.

The long-term idea is to develop a document-oriented publishing workflow for WordPress that supports writing, structuring, reviewing, exporting and semantically preparing content.

---

## Version

Current preview version:

```text
v0.1.0-code-preview
```

---

## Author

© 2026 Murat Arici

---

## License

This project is released under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

