# Template Catalog

> **Generated file.** Do not edit by hand.
> Source of truth: [`catalog/templates.yaml`](templates.yaml).
> Regenerate with: `python3 scripts/qk update-docs`

Reviewable via pull request. Candidates from external lists belong under
`catalog/drafts/` until a human promotes them into `templates.yaml`.

| ID | Title | Kind | Path / install | Tags |
|----|-------|------|------|------|
| `claude-md-global` | Global CLAUDE.md | file | `templates/claude-md-global.md` | `claude-code`, `bootstrap`, `markdown` |
| `claude-md-project` | Project CLAUDE.md | file | `templates/claude-md-project.md` | `claude-code`, `bootstrap`, `markdown`, `project` |
| `settings-local-project` | Project settings.local.json | file | `templates/settings-local-project.json` | `claude-code`, `bootstrap`, `json`, `permissions` |
| `ontology-scaffold` | Ontology scaffold | directory | `templates/ontology-scaffold` | `claude-code`, `ontology`, `scaffold`, `directory` |
| `research-paper-starter-pack` | Research paper starter pack | directory | `templates/research-paper-starter-pack` | `quarto`, `manuscript`, `research`, `directory` |
| `atelier` | Atelier documentation-website project type (mcanouil/quarto-atelier) | extension-project-type | `quarto add mcanouil/quarto-atelier` | `quarto`, `extension`, `project-type`, `website`, `documentation`, `brand` |
| `keisen` | Keisen display tables for Typst (@preview/keisen) | typst-package | `#import "@preview/keisen:0.3.0": *` | `typst`, `package`, `tables`, `reporting`, `pdf` |

## `claude-md-global` — Global CLAUDE.md

- **Path:** `templates/claude-md-global.md`
- **Kind:** `file`
- **Tags:** `claude-code`, `bootstrap`, `markdown`

Cross-project Claude Code context for ~/projects (or similar root). Covers txtarchive, analysis numbering, Quarto pointers, and ontology bootstrap conventions. Copy to your projects root and fill placeholders.

**When to use:** New machine setup or when establishing shared global Claude Code context across multiple projects.

## `claude-md-project` — Project CLAUDE.md

- **Path:** `templates/claude-md-project.md`
- **Kind:** `file`
- **Tags:** `claude-code`, `bootstrap`, `markdown`, `project`

Project-level CLAUDE.md scaffold with data sources, key outcome, analysis progression, packages, gotchas, profiling protocol, and review checklist. Placeholders use {ALL_CAPS} form.

**When to use:** Starting or upgrading a project that needs a short, decision-oriented CLAUDE.md (not a dump of reference material).

## `settings-local-project` — Project settings.local.json

- **Path:** `templates/settings-local-project.json`
- **Kind:** `file`
- **Tags:** `claude-code`, `bootstrap`, `json`, `permissions`

Minimal Claude Code project permissions allow-list (WebSearch, git, gh, txtarchive). Copy to .claude/settings.local.json and tighten for the project stack (R, Python, or minimal).

**When to use:** Bootstrapping .claude/ permissions for a new or older project.

## `ontology-scaffold` — Ontology scaffold

- **Path:** `templates/ontology-scaffold`
- **Kind:** `directory`
- **Tags:** `claude-code`, `ontology`, `scaffold`, `directory`

Directory template for ontology-driven Claude Code configuration: CLAUDE.md.template plus rules/ (schema, constraints, assumptions, authority scoring, method tree, validation gates, output conventions). Replace {PLACEHOLDERS} after install.

**When to use:** When a project outgrows a flat CLAUDE.md and needs typed constraints, assumption tracking, and validation gates (architecture review Level 1+).

## `research-paper-starter-pack` — Research paper starter pack

- **Path:** `templates/research-paper-starter-pack`
- **Kind:** `directory`
- **Tags:** `quarto`, `manuscript`, `research`, `directory`

Quarto manuscript starter (ZIP + README) wired for DOCX/PDF with manuscript.yml, section includes, BibTeX, and CSL placeholder. Unzip, replace CSL/journal reference as needed, then quarto render.

**When to use:** Starting a Quarto research paper / manuscript with citation and multi-format output scaffolding.

## `atelier` — Atelier documentation-website project type (mcanouil/quarto-atelier)

- **Install:** `quarto add mcanouil/quarto-atelier`
- **Kind:** `extension-project-type`
- **Project type:** `atelier` (inherits `website`)
- **Requires:** Quarto >= 1.12.1
- **Source:** <https://github.com/mcanouil/quarto-atelier>
- **Docs:** <https://mickael.canouil.fr/posts/2026-10-05-quarto-atelier-project-type/>
- **Tags:** `quarto`, `extension`, `project-type`, `website`, `documentation`, `brand`

Quarto extension by Mickaël Canouil that contributes the `atelier` project type, a `website` underneath. A site's _quarto.yml only needs `project: type: atelier` plus its title, URLs, and navbar. The extension supplies the footer, a light/dark theme driven by the site's _brand.yml, Open Graph and Twitter card tags, a search overlay in the navbar, llms.txt, page navigation, and accessibility scripts (skip link and fixes). Configuration and styling only; it carries no data.

**When to use:** Standing up a documentation website with consistent chrome from a short _quarto.yml, or as the reference implementation when building your own extension-provided project type to share one configuration across many repos.

Minimal `_quarto.yml`:

```yaml
project:
  type: atelier

website:
  title: "My Site"
  site-url: https://example.org/my-site
  repo-url: https://github.com/example/my-site
  navbar:
    left:
      - href: index.qmd
        text: Home

# Quarto does not pass the website block to filters, so repeat the URL
# here for the og:url tag.
extensions:
  atelier:
    site-url: https://example.org/my-site
```

**Notes / caveats:** Overrides merge key by key and the site wins (e.g. move search to the sidebar with website.search.location). List settings such as include-after-body scripts and filters stack with the extension's and cannot be removed; if a site needs to drop one, that default does not belong in a shared project type. Every site moves with the extension, so a bad default reaches all of them: each site keeps its own copy under _extensions/ (commit it), and upstream keeps sites current with a monthly Quarto Extensions Updater pull request that is reviewed before merge. atelier carries the author's own choices (en-GB locale, his footer); it is a model for writing your own project type (e.g. a branded team docs/report site), not necessarily one to adopt as-is. Upstream README pins a release, e.g. `quarto add mcanouil/quarto-atelier@0.19.0`. Since 0.11.0 (2026-10-29) atelier needs Quarto >= 1.9.38 and bundles the iconify, gitlink, code-window, toc-depth and collapse-output extensions; a site that also has its own copy of any of those must remove it and its `filters` entry, or both copies run. 0.11.0 also adds opt-in landing-page classes (hero, feature rows, link-card grid). 0.12.0 (2026-11-16) needs Quarto >= 1.12.1, which is a pre-release until Quarto 1.12 ships; on stable Quarto 1.11.x pin `quarto add mcanouil/quarto-atelier@0.11.0`. 0.12.0 also bundles div-reuse, highlight-text, offset-headings, preview-colour, prism, remember and veil (remove any own copy and its `filters` entry), derives surfaces and accents from _brand.yml held to WCAG AA, adds `atelier-preset` (default, quarto, terminal) in _brand.yml, ships English and French interface text, and adds a workshop mode (`extensions: atelier: mode: workshop`, per-page `duration`, module progress, session timer, `.objectives`/`.exercise`/`.solution` divs; `.answer` since 0.16.0) with two starter templates: `quarto use template mcanouil/quarto-atelier/templates/<name>` (documentation with navbar, or sidebar-only workshop). 0.13.0 (2026-11-18): an embedded filter no longer runs when the project has its own copy of that extension and names it in `filters`, so only the project's copy runs (a render warns for an unnamed own copy of iconify); this supersedes the remove-your-copy advice above. 0.14.0 adds a version pill in the sidebar header of navbar-less sites. 0.15.0 (2026-11-19) frames every code block in a code window with its language in the title bar; set `extensions: code-window: auto-filename: false` to frame only blocks with a `filename`. 0.15.1-0.15.3 (2026-11-20..23) are layout and navbar fixes. 0.16.0 (2026-11-30) adds two formats besides the website: `atelier-typst` (one PDF document type in the site's colours, fonts and highlighting, tagged PDF/UA-1, with optional cover, contents, chapter dividers and closing page under `extensions.atelier`, plus a header/footer with title, affiliation, licence, logo and page number) and `atelier-revealjs` (1280x720 deck, light or dark via `brand-mode`). It also adds `.prerequisites`/`.checkpoint` blocks, a CRediT table from author `roles`, native `funding` display, a closing block, and Atkinson Hyperlegible fonts in the default preset. Breaking: the workshop `.solution` block is now `.answer` (option `extensions.atelier.answers`; `.solution` is Quarto's own block again), the `atelier-solution-*` language keys are renamed `atelier-answer-*`, and the hero `.gradient` modifier is removed. 0.16.1-0.16.2 (2026-11-30..12-01) are deck logo, TOC hover and code-annotation fixes. 0.17.0 (2026-12-12) is breaking: interface labels move from `atelier-*` to shared `kit-*` language keys (credit, funding, closing, author, chapter/part, TOC, code window, workshop `kit-ws-*`), markup classes move from `atelier-*` to `kit-*` (custom CSS that targets them must be renamed), the `quarto` and `terminal` presets take their colours from shared preset files (a project `theme:` file no longer overrides preset/chrome Sass variables; use brand or extension options), the HTML title block and Reveal.js title slide get a new shared layout, and an invalid `extensions.atelier.answers` value in a Typst handout now stops the render. Typst gains: bundled typst-extras 0.4.0 (formulas with no alt text get their TeX source, task lists build under PDF/UA-1), `extensions.atelier.chapter-toc-depth`, and a Typst document with no `title` now stops before Typst runs. 0.17.1 (2026-12-13) fixes regressions; 0.18.0 (2026-12-13) adds `$atelier-sidebar: page` and warns when a project copy of typst-render runs after Code Window. 0.19.0 (2026-12-18) is breaking: the CSS class `.atelier-title-tools` is renamed `.kit-title-tools` (update any site CSS targeting the old class), and the language key `atelier-table-scroll` is renamed `kit-table-scroll` (wide Bootstrap `table-responsive` tables get a scroll-box tab stop and an uncaptioned "Scrollable table" label). Accessibility and layout: the search overlay keeps focus on the selected result; on a wide screen the title and code-tools no longer overlap the TOC card; listing category a11y; Quarto 1.13 back-to-top keyboard handling is left alone. Ships the `quarto-docs` skill as a Claude Code plugin (`atelier`) that scaffolds a documentation site pinned to the release version. Still needs Quarto >= 1.12.1 (pre-release as of 2026-12-23; stable is 1.11.10). Unreleased main after 0.19.0 raises the minimum Quarto to 1.12.4. Licence: MIT.

## `keisen` — Keisen display tables for Typst (@preview/keisen)

- **Import:** `#import "@preview/keisen:0.3.0": *`
- **Kind:** `typst-package`
- **Version:** 0.3.0
- **Requires:** Typst compiler >= 0.15.0
- **Source:** <https://github.com/mcanouil/keisen>
- **Docs:** <https://m.canouil.dev/keisen/>
- **Tags:** `typst`, `package`, `tables`, `reporting`, `pdf`

Typst package by Mickaël Canouil that implements the display-table grammar of gt (R) and great_tables (Python): describe the header, stub and row groups, column labels and spanners, formats (integer, currency, percent with decimal arithmetic), summary rows, footnotes, and source notes; Keisen lays out the table. Row groups that cross a page break reprint their label. Works in plain Typst and in Quarto documents rendered with `format: typst`.

**When to use:** Publication-quality tables (clinical summaries, regression tables, grouped reports) in Typst PDFs or Quarto Typst output, including reMarkable-friendly layouts, without hand-writing #table cells.

Minimal Typst example:

```typst
#import "@preview/keisen:0.3.0": *

#let sales = (
  (region: "North", product: "A", units: 120, revenue: 2400, margin: 0.12),
  (region: "North", product: "B", units: 80, revenue: 1900, margin: 0.03),
  (region: "South", product: "A", units: 95, revenue: 2100, margin: 0.08),
)

#display-table(
  sales,
  table-header(title: [Mock sales]),
  table-stub(rowname: "product", group: "region", label: [Product]),
  format-integer("units"),
  format-currency("revenue", currency: "USD", decimals: 0),
  format-percent("margin", decimals: 1),
  table-source-note([Mock data only.]),
  theme: theme-booktabs(),
)
```

**Notes / caveats:** Pinned to 0.3.0 (2026-12-14; still needs Typst >= 0.15.0, MIT); the usage example compiles unchanged with Typst 0.15.1. 0.3.0 lets `columns-combine` take `align: false`, formats and substitutes row-group labels named in `table-stub` (a `rows` selector on a group-only column is now an error), keeps signs and currency symbols beside their digits, fills the whole spanner row when styled, and fixes combined-column spacing. 0.2.0 was 2026-10-30; 0.1.0 was announced 2026-10-22 (https://mickael.canouil.fr/posts/2026-10-22-keisen-0-1/). 0.2.0 breaks nanoplot renderers (now called as functions, e.g. `nanoplot-line()`, and custom renderers are dictionaries with draw/readings/axis), adds `nanoplot-value-bar` and nanoplot axis rows, and keeps decimal alignment on bold or styled cells; the usage example above is unaffected. Upstream says the API is still settling, so pin the version and re-check on upgrade. min_typst is the `compiler` field of the package's typst.toml. Default currency formatting uses a thin-space thousands separator ("$2 400"). An LLM-readable copy of the docs is at https://m.canouil.dev/keisen/llms.txt. Tables are built from data in the document: use mock or de-identified data only, never PHI.
