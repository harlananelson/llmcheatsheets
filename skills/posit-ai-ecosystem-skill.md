# Posit AI & R/Python Ecosystem Skill

> **Usage:** Load this file into Claude Code, Codex, or Positron / Posit Assistant (via `CLAUDE.md` / `AGENTS.md` pointer) when configuring AI-assisted R/Python workflows, selecting Posit tooling (Positron, MCP Console, `commons`, `mirai`), or curating package-shipped Agent Skills.

**Last updated:** 2026-12-08

For the conceptual background, see [`guides/posit-ai-ecosystem.md`](../guides/posit-ai-ecosystem.md).

---

## 1) Choose the Right Execution Surface

| Goal | Recommended Tool | Notes |
|------|------------------|-------|
| Interactive R/Python analysis, plots, notebooks with human in the loop | Positron + Posit Assistant (or Positron MCP tools) | Human and agent share one live session |
| Headless / unattended agent executing R, Python, or SQL | [`posit-dev/mcp-console`](https://github.com/posit-dev/mcp-console) | Rust MCP server giving agents persistent, sandboxed sessions |
| Shared vetted semantic/data definitions across multiple harnesses | Posit `commons` (0.2.0+) or `.claude/rules/` | Separates trusted definitions from the agent harness; supports Quarto & Connect artifacts |
| Parallel R resampling, `targets`, or non-blocking Shiny work | [`r-lib/mirai`](https://mirai.r-lib.org) | Stable, production-ready; do **not** depend on experimental `mizu`/`pymizu`/`mori` in production |

---

## 2) Align `CLAUDE.md` and `AGENTS.md`

Posit Assistant (1.13+) reads `AGENTS.md` from the workspace and parent directories above it, plus personal `AGENTS.local.md`. Claude Code reads `CLAUDE.md` and `.claude/rules/*.md`.

Keep one canonical rule file and point the other at it so rules never drift:

```markdown
# AGENTS.md — {PROJECT_NAME}

Same rules as `CLAUDE.md`. No sensitive data or PHI in prompts, logs, or commits.
```

Add `AGENTS.local.md` and `CLAUDE.local.md` to `.gitignore` for machine-specific or personal preferences.

---

## 3) Posit Assistant Provider & Safety Checklist

1. **Prefer governed enterprise routes** (Amazon Bedrock, Microsoft Foundry, Databricks Preview, Google Vertex AI Preview, Snowflake Cortex, or an approved LiteLLM/Portkey gateway) when working on organizational code.
2. **Custom OpenAI-compatible providers:** If a provider is not in the built-in list (e.g., xAI / Grok), configure a custom OpenAI-compatible provider (base URL `https://api.x.ai/v1`) or route via OpenRouter — only for non-sensitive / personal work unless approved.
3. **Do not assume compliance inherits across tools.** Confirm BAA, DPA, and data-residency coverage separately for the IDE/server, model gateway, and any MCP server.
4. **Lock down regulated workspaces:**
   - Keep external agent engines (Claude Agent, Copilot Agent, Codex, ACP) and workspace-external file reads/writes explicitly reviewed or disabled when handling regulated data.
   - On managed Posit Workbench servers where AI is not yet approved, keep `assistant-enabled=0` and verify whether external agent engines are gated separately.
   - Never pass PHI, credentials, or raw restricted records into prompts or third-party skills.

---

## 4) Curated External Agent Skills (Vet Before Enabling)

When setting up an R/Python project, inspect and selectively enable vetted upstream skills rather than rewriting framework basics:

| Ecosystem | Skill / Package | What to Watch |
|-----------|-----------------|---------------|
| **Shiny for R (1.15+)** | Bundled official Shiny Agent Skill | Autoreload is on by default in 1.15+; layer [`skills/rhino-shiny-skill.md`](rhino-shiny-skill.md) on top for Rhino `box` module isolation rules |
| **Async / Parallel R** | `r-mirai` in [`r-lib/mirai`](https://github.com/r-lib/mirai) | Repo moved from `shikokuchuo/mirai` to `r-lib/mirai`; prefer `mirai::daemons()` for parallel `tune` and `ExtendedTask` |
| **Data Visualization** | [`holtzy/dataviz-skills`](https://github.com/holtzy/dataviz-skills) (`ggplot2`, `roast-my-chart`, `matplotlib`) | MIT-licensed; skip network-fetching skills (e.g., `inspiration`) in restricted or air-gapped environments |
| **Quarto & Typst** | [`skills/quarto-skill.qmd`](quarto-skill.qmd) + [`skills/quarto-kit-skill.md`](quarto-kit-skill.md) | Load `catalog/templates.yaml` via `python3 scripts/qk list` instead of hardcoding `atelier` or `keisen` versions |
| **Modeling (R)** | [`skills/tidymodels-skill.md`](tidymodels-skill.md) | Covers `rsample`, `parsnip`, `recipes`, `probably`, `censored`, and `mirai` parallel tuning |

---

## 5) Agent Playbook

When asked to set up or audit an AI-assisted Posit / R / Python repository:

1. **Check data sensitivity first.** If regulated data or PHI may exist nearby, enforce default-deny gating (`skills/phi-scanning-skill.md`) and confirm which model provider/gateway is approved before enabling any assistant or MCP server.
2. **Standardize project instructions.** Ensure `CLAUDE.md` and `AGENTS.md` agree, keep reference tables in `.claude/rules/`, and gitignore `*.local.md` and `.env*`.
3. **Separate interactive vs. unattended execution.** Use Positron for interactive work and `posit-dev/mcp-console` (sandboxed) for unattended agent loops.
4. **Pin production dependencies; isolate experimental packages.** Use `r-lib/mirai` for async/parallel R; flag `mizu`/`pymizu`/`mori` as experimental/watch-only unless the user explicitly asks to prototype with them.
5. **Load Quarto/Typst versions from the catalog.** Run `python3 scripts/qk list` or read `catalog/templates.yaml` rather than quoting extension or Typst package versions from memory.
6. **Verify before trusting.** Run tests, `quarto render`, or `scripts/qk check` after edits; do not infer success from syntax alone.
