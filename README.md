# LLM Cheatsheets & Reference Library

Guides, templates, and cheatsheets for working with LLMs on data analysis, Quarto authoring, and Claude Code configuration. This repo is both a reference library and a bootstrapping toolkit for new or existing projects.

---

## What's Here

| Directory | Contents |
|-----------|----------|
| [`guides/`](guides/) | Claude Code setup, architecture review, Copilot primer, LLM usage patterns, Nix Flakes field guide, ontology website pattern, Posit AI ecosystem |
| [`skills/`](skills/) | Skill references: Quarto authoring, Quarto kit, Posit AI ecosystem, Rhino + Shiny, Tidymodels, txtarchive workflows, ontology website builder (load into an LLM) |
| [`cheatsheets/`](cheatsheets/) | Rendered Quarto cheatsheet (HTML) |
| [`templates/`](templates/) | Starter files for CLAUDE.md, settings.local.json, research papers, ontology scaffold |
| [`catalog/`](catalog/) | Reviewable template catalog (`templates.yaml` source of truth + generated `TEMPLATES.md`) |
| [`scripts/`](scripts/) | CI helpers and Quarto Kit CLI (`scripts/qk`) |

---

## Bootstrap a New Project

Use this checklist when starting a new project or upgrading an older one.

### Step 1: Create `.claude/` directory

```bash
mkdir -p myproject/.claude/rules
```

### Step 2: Add permissions

```bash
cp llmcheatsheets/templates/settings-local-project.json myproject/.claude/settings.local.json
# Edit to match the project (R, Python, or minimal)
```

See [`guides/claude-code-setup.md` Section 4](guides/claude-code-setup.md) for permission patterns by project type.

### Step 3: Create CLAUDE.md

```bash
cp llmcheatsheets/templates/claude-md-project.md myproject/CLAUDE.md
# Fill in: project overview, data sources, key outcome, analysis progression
```

Start small. A CLAUDE.md only needs to answer: *What is this project? What data does it use? What are we trying to do?*

### Step 4: Add rules files (when the project grows)

As the project matures, extract reference material from CLAUDE.md into `.claude/rules/`:

| File | Purpose | Add When |
|------|---------|----------|
| `data-dictionary.md` | Dataset schemas, field definitions | You have complex data |
| `coding-standards.md` | Language-specific patterns | You have conventions to enforce |
| `domain-constraints.md` | Domain invariants | Your domain has hard rules |
| `assumption-registry.md` | Explicit assumptions | You're making analytical claims |
| `validation-gates.md` | Review criteria | Work needs structured review |

**Rule of thumb:** If you'd Ctrl-F for it rather than reading it every time, it belongs in `rules/`, not CLAUDE.md.

**Private content:** Some rules files (career context, proprietary data dictionaries, org-specific constraints) should NOT be committed. Add them to `.gitignore`:

```gitignore
.claude/rules/career.md
.claude/rules/proprietary-*.md
.claude/settings.local.json
```

See [`guides/claude-code-setup.md` Section 5](guides/claude-code-setup.md) for details on what to keep private.

### Step 5: Verify

```bash
cd myproject
claude
# Ask: "What context do you see from CLAUDE.md?"
# Verify it loaded both global and project context.
```

### Reference implementations

| Project | Complexity | What It Demonstrates |
|---------|-----------|---------------------|
| `llmcheatsheets/` | Minimal | Short CLAUDE.md, no rules, CI only |
| `lhn/` | Medium | Knowledge graph navigation, YAML ontology, domain entry points |
| Knowledge Vault (see [guide](guides/knowledge-vault.md)) | Full | 5 rules files, mode selection, authority scoring, agent operations, LLM boundary |

---

## Fix an Older Project

Older projects may have configuration that pre-dates current Claude Code features. Common issues:

### `.claude/context/` does not auto-load

**Problem:** `.claude/context/` is not a Claude Code feature. Files there are invisible to Claude.

**Fix:**
```bash
mkdir -p myproject/.claude/rules
mv myproject/.claude/context/* myproject/.claude/rules/
rmdir myproject/.claude/context
# Update any references in CLAUDE.md from context/ to rules/
```

### CLAUDE.md is too large

**Problem:** CLAUDE.md over ~300 lines consumes context window with reference material irrelevant to the current task.

**Fix:**
1. Move data dictionaries, code recipes, and checklists to `.claude/rules/`
2. Keep only decisions, conventions, priorities, and invariants in CLAUDE.md
3. Add pointers: `See rules/feature-dictionary.md for full schema.`

### No `.claude/rules/` directory

**Problem:** All context is in CLAUDE.md or not documented at all.

**Fix:** Follow the architecture review guide's Phase 1a roadmap:
1. Create `.claude/rules/`
2. Extract reference material from CLAUDE.md
3. Slim CLAUDE.md to ~200-300 lines of rules

See [`guides/claude-code-architecture-review.md` Section 6](guides/claude-code-architecture-review.md) for the full roadmap.

### Stale memory files

**Problem:** `~/.claude/projects/<path>/memory/MEMORY.md` contains outdated information.

**Fix:** Open the file, review, and edit. Memory files are plain markdown.
```bash
ls ~/.claude/projects/
# Find the encoded path for your project, then edit MEMORY.md
```

---

## What Claude Code Auto-Loads

Every session, Claude Code automatically loads these files (in order):

| Source | Loaded | Notes |
|--------|--------|-------|
| `~/projects/CLAUDE.md` | Always (if working under ~/projects/) | Global cross-project context |
| `./CLAUDE.md` | Always | Project-specific context |
| `./.claude/CLAUDE.md` | Always (alternative location) | Same as above |
| `./CLAUDE.local.md` | Always | Personal project-local preferences |
| `./.claude/rules/*.md` | Always (recursive) | All markdown files, auto-discovered |
| `~/.claude/CLAUDE.md` | Always | Personal user preferences |
| `MEMORY.md` | Always | First 200 lines only |

**Not auto-loaded:** `.claude/context/`, `.claude/settings.local.json` content (permissions only, not instructions), files in `docs/` or other directories.

---

## Quick Start Guides

### New Machine Setup (Claude Code)

1. Install Claude Code and authenticate.
2. Copy [`templates/claude-md-global.md`](templates/claude-md-global.md) to `~/projects/CLAUDE.md` and fill in your paths.
3. Copy [`templates/settings-local-project.json`](templates/settings-local-project.json) to each project's `.claude/settings.local.json`.
4. Full walkthrough: [`guides/claude-code-setup.md`](guides/claude-code-setup.md)

### Copilot / ChatGPT Session

1. Copy the PREAMBLE block from [`guides/copilot-primer.md`](guides/copilot-primer.md).
2. Paste it as the first message in your chat session.
3. Attach or paste your txtarchive file as the second message.

### Quarto Help

- **Comprehensive reference:** [`skills/quarto-skill.qmd`](skills/quarto-skill.qmd) -- load into Claude Code or paste into an LLM session.
- **Rendered cheatsheet:** [`cheatsheets/quarto_llm_cheatsheet.html`](cheatsheets/quarto_llm_cheatsheet.html) -- open in a browser.
- **LLM workflow guide:** [`guides/llm-usage.md`](guides/llm-usage.md) -- diff-first editing patterns and prompt cookbook.

### TxtArchive (LLM-Friendly Code Archives)

- **Skill reference:** [`skills/txtarchive-skill.md`](skills/txtarchive-skill.md) -- load into an LLM for help creating, unpacking, and round-tripping notebooks.
- **Key workflow:** LLM writes plain-text cell markers, `extract-notebooks` produces valid `.ipynb` files.

### Ontology-Organized Website (Quarto)

- **Skill reference:** [`skills/quarto-ontology-website-skill.md`](skills/quarto-ontology-website-skill.md) -- load into an LLM to build a typed personal website with Quarto.
- **Conceptual guide:** [`guides/quarto-ontology-website.md`](guides/quarto-ontology-website.md) -- explains the pattern and how to adapt it.
- **Key idea:** Every page has a `node-type` in its front matter. Relationships are YAML metadata. Listings auto-generate. Schema variants for developers, researchers, consultants, artists.

### Posit AI Tooling & R/Python Agent Workflows

- **Conceptual guide:** [`guides/posit-ai-ecosystem.md`](guides/posit-ai-ecosystem.md) -- Positron, Posit Assistant (`AGENTS.md` + provider governance), MCP Console, `commons`, `mirai`, and package-shipped Agent Skills.
- **Skill reference:** [`skills/posit-ai-ecosystem-skill.md`](skills/posit-ai-ecosystem-skill.md) -- drop-in operational skill for configuring AI-assisted R/Python projects.

### Nix Flakes Field Guide

- **Field guide:** [`guides/nix-flakes-field-guide.md`](guides/nix-flakes-field-guide.md) -- universal Nix flake patterns for R, Python/`uv`, Positron & VS Code Remote-SSH, Quarto/Typst, SQL Server ODBC, Azure CLI, Playwright, and enterprise Linux servers.
- **Templates & scripts:** Companion repository at [`harlananelson/nix`](https://github.com/harlananelson/nix).

### Research Papers

Start from [`templates/research-paper-starter-pack/`](templates/research-paper-starter-pack/) -- a Quarto manuscript scaffold wired for DOCX/PDF with CSL and BibTeX.

### Architecture Review (Ontology-Driven Configuration)

- **Guide:** [`guides/claude-code-architecture-review.md`](guides/claude-code-architecture-review.md) -- maps Claude Code config layers to a typed reasoning architecture.
- **When to use:** When a project grows beyond a simple CLAUDE.md and needs structured constraints, assumption tracking, validation gates, or mode selection.
- **Worked example:** The [Knowledge Vault](guides/knowledge-vault.md) demonstrates the full pattern with 5 rules files, mode selection, and LLM boundary.

---

## Quarto Kit (template catalog + CLI + skill)

Single reviewable source documents the templates in this repo. Both the CLI and the agent skill consume it — no hardcoded inventory.

| Piece | Path |
|-------|------|
| Source of truth | [`catalog/templates.yaml`](catalog/templates.yaml) |
| Generated catalog | [`catalog/TEMPLATES.md`](catalog/TEMPLATES.md) |
| CLI | [`scripts/qk`](scripts/qk) |
| Skill | [`skills/quarto-kit-skill.md`](skills/quarto-kit-skill.md) |
| Draft candidates | [`catalog/drafts/`](catalog/drafts/) (human review only) |

### Try the CLI

```bash
python3 scripts/qk list
python3 scripts/qk list --tag quarto
python3 scripts/qk show research-paper-starter-pack
python3 scripts/qk install research-paper-starter-pack /tmp/demo
python3 scripts/qk install <extension-id> ./my-site --dry-run   # Quarto extensions: prints the `quarto add` command
python3 scripts/qk check
python3 scripts/qk check --require-quarto   # also fail if local Quarto is missing/too old
python3 scripts/qk update-docs
```

`install` refuses to overwrite an existing destination unless you pass `--force`.

### Agent skill

Load [`skills/quarto-kit-skill.md`](skills/quarto-kit-skill.md). It mirrors CLI operations and always loads `catalog/templates.yaml` rather than memorizing IDs.

### Contribute / expand the catalog

1. Edit `catalog/templates.yaml` (add `id`, `title`, `description`, `path`, `tags`, `kind`, `when_to_use`).
2. Ensure the `path` exists under `templates/`.
3. Run `python3 scripts/qk update-docs` then `python3 scripts/qk check`.
4. Open a PR. CI runs `scripts/qk check` and fails if `TEMPLATES.md` is out of sync.

**Extension-provided project types.** A Quarto extension can contribute a whole project type (`project: type: <name>`) that lives upstream. Catalog it with `kind: extension-project-type` and no `path`; instead give `install` (exactly `quarto add owner/repo`, optional `@ref`), `project_type`, `min_quarto` (copy the extension's `quarto-required`), `source`, and optionally `base_type`, `docs`, `usage` (minimal `_quarto.yml`), and `notes` (caveats, update policy). The field reference is in the header of `catalog/templates.yaml`. `qk install <id> [project-dir]` runs the `quarto add` command in that directory; `qk check` compares your local Quarto with every `min_quarto` (warning by default, so CI without Quarto still passes; `--require-quarto` makes it fatal). Only catalog extensions that carry configuration/styling — never data or PHI.

**Other Quarto extensions.** A filter, shortcode, or format extension that is not a project type (for example interactive `{webr-r}` or `{pyodide-python}` cells) is catalogued with `kind: extension` and no `path`: give `install`, `min_quarto`, `source`, and optionally `docs`, `usage` (minimal document YAML), and `notes`. `qk install` runs the same `quarto add` command; afterwards enable the extension as shown in `usage`.

**Typst packages.** Typst Universe packages (e.g. `keisen` display tables) are catalogued with `kind: typst-package` and no `path`: give `import` (the exact `#import "@preview/name:X.Y.Z": ...` line), `version` (must match the import), `min_typst` (the package `typst.toml` `compiler`), `source`, and optionally `docs`, `usage` (minimal Typst example), `notes`. Nothing is installed — Typst fetches the package on first compile; `qk install <id>` just prints the import line. `qk check` compares local Typst (`typst` on PATH or `QK_TYPST`) with every `min_typst`, warn-only by default (`--require-typst` makes it fatal, `--skip-typst` skips it).

Optional: propose external candidates from [awesome-quarto](https://github.com/mcanouil/awesome-quarto) for review:

```bash
python3 scripts/qk import-candidates
# writes a DRAFT under catalog/drafts/ — never auto-merged into templates.yaml
```

Promote selected drafts in a separate human-reviewed PR only.

## Licenses

- Documentation: CC BY-SA 4.0 (derives from the Quarto cheatsheet by Posit). See [LICENSE](LICENSE).
- Code and workflows: MIT. See [LICENSE-CODE](LICENSE-CODE).
- Journal CSL files retain their original licenses.

## PHI

Do not commit PHI. Use mock or de-identified data only.
