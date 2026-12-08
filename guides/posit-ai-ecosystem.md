# Posit AI Tooling & R/Python Agent Workflows

A practical guide to combining modern Posit open-source tools (Positron, Posit Assistant, MCP Console, `commons`, `mirai`) with external coding agents (Claude Code, Codex, Copilot) and package-shipped Agent Skills for R and Python data science projects.

For the drop-in operational skill you can load directly into an LLM session, see [`skills/posit-ai-ecosystem-skill.md`](../skills/posit-ai-ecosystem-skill.md).

---

## Who This Is For

You work in R, Python, or mixed R/Python data science projects (Quarto, Shiny, tidymodels) and want a clean, repeatable setup where:

- One set of project control files (`CLAUDE.md` / `AGENTS.md`) governs both terminal agents and IDE assistants.
- Agents can run R, Python, and SQL reproducibly — either interactively alongside you or in isolated sessions.
- Team conventions live in versioned, auditable Agent Skills rather than ad-hoc chat prompts.
- Sensitive or regulated data stays strictly separated from unapproved AI surfaces.

---

## 1. Two Interaction Surfaces: Shared IDE vs. Agent-Owned Console

Modern Posit AI tooling splits cleanly into two distinct models. Pick the right surface for the job rather than forcing one into the other:

| Surface | Tool | Who owns the session | Best for |
|---------|------|----------------------|----------|
| **Interactive IDE** | Positron + Posit Assistant (and Positron MCP tools) | Human and agent share the live R/Python console, plots, and notebooks | Exploratory analysis, debugging, interactive visualization, iterative Shiny/Quarto work |
| **Agent-owned sandbox** | [Posit MCP Console](https://github.com/posit-dev/mcp-console) | Coding agent (Claude Code, Codex, etc.) owns persistent, sandboxed R/Python/SQL sessions via MCP | Unattended batch tasks, automated verification, headless agent loops |

Keeping these two surfaces mentally and operationally separate prevents surprises: interactive exploration stays visible in the IDE, while headless agent runs stay sandboxed inside MCP Console.

---

## 2. Shared Project Instructions (`AGENTS.md` + `CLAUDE.md`)

As of Posit Assistant 1.13+, Positron/Assistant loads `AGENTS.md` from the workspace and **parent directories above the workspace**, plus a personal `AGENTS.local.md`. External agent engines (Claude Agent, Copilot Agent, Codex, ACP) can also load Assistant skills and use Positron tools (console history, plots, notebooks) as of Assistant 1.15+.

To avoid duplicating project instructions across tools, keep `CLAUDE.md` as your concise source of truth (or vice versa) and point `AGENTS.md` to it:

```markdown
# AGENTS.md — {PROJECT_NAME}

Follow `CLAUDE.md` in this directory for project rules, data boundaries, and conventions.
Keep sensitive data out of prompts, commits, and generated outputs.
```

Use `AGENTS.local.md` (gitignored) for personal preferences that should not affect collaborators.

---

## 3. AI Providers and Governance Boundaries

Posit Assistant supports 18 built-in provider integrations (as of December 2026):

- **Cloud & enterprise gateways:** Amazon Bedrock, Anthropic, Databricks (Preview), Google Gemini, Google Vertex AI (Preview), LiteLLM (Preview), Microsoft Foundry, Portkey (Preview), Snowflake Cortex.
- **Aggregators & IDE-tied:** GitHub Copilot (Positron only, Preview), OpenAI, OpenCode (Preview), OpenRouter, Posit AI Pass.
- **Local / self-hosted:** LM Studio, Ollama.
- **Custom:** OpenAI Compatible (legacy) — plus custom providers built on any of the types above.

If a provider is not in the built-in list (for example, xAI / Grok), configure it as a custom **OpenAI-compatible** provider (e.g., base URL `https://api.x.ai/v1`) or route through OpenRouter.

### Safety and Compliance Hygiene

- **Verify agreements per component.** A BAA, DPA, or SOC 2 attestation on a cloud model gateway (such as Bedrock, Microsoft Foundry, or Databricks-hosted models) does **not** automatically cover third-party hosted passes, local IDE extensions, or external MCP tools. Confirm each layer separately before touching regulated data.
- **Watch workspace boundaries.** Posit Assistant 1.13–1.15 prompts for approval on built-in reads and writes outside the workspace, offers a Read-only mode, and supports admin `classifierModels` for Auto mode. In regulated workspaces, keep Assistant disabled (e.g., `assistant-enabled=0` on managed servers) until your organization approves the model route and agent-engine controls.
- **Default-deny on sensitive data.** Never paste PHI, credentials, or raw restricted rows into prompts or commit them to a repository. Run a pre-commit scan (see [`skills/phi-scanning-skill.md`](../skills/phi-scanning-skill.md)).

---

## 4. Trusted Context Layer (`commons`)

As agent harnesses multiply (Posit Assistant, Claude Code, Codex), teams run into drift when each tool re-invents metric definitions or table joins. Posit's [`commons`](https://opensource.posit.co/blog/2026-11-19_commons-0-2-0/) (0.2.0 on CRAN) separates vetted **data, semantic, and context layers** from the agent harness itself, and supports publishing outputs as Share-to-Connect and Quarto report artifacts.

Even without `commons`, the same architectural rule applies: keep canonical definitions, data dictionaries, and validation gates in version-controlled files (`.claude/rules/` or a semantic layer) so every agent reads the same source of truth.

---

## 5. Package-Shipped & Community Agent Skills

A major shift in late 2026 is that R, Python, and Quarto packages increasingly ship their own `SKILL.md` files alongside the code. Instead of writing long framework reminders from scratch, audit and adopt upstream skills selectively:

| Skill / Source | What it covers | Adoption notes |
|----------------|----------------|----------------|
| **Shiny for R 1.15+** (bundled) | Idiomatic Shiny app authoring; autoreload is now on by default | Combine with [`skills/rhino-shiny-skill.md`](../skills/rhino-shiny-skill.md) when using Rhino + `box` modules |
| [`r-lib/mirai`](https://github.com/r-lib/mirai) (`r-mirai`) | Async and parallel R across local sockets, HPC, or cloud | Production-ready parallel backend for `tune`, `targets`, and Shiny `ExtendedTask` |
| [`holtzy/dataviz-skills`](https://github.com/holtzy/dataviz-skills) (MIT) | `ggplot2`, `roast-my-chart` (61 chart caveats), `matplotlib` | Vet individual skills before enabling; skip skills that fetch external web galleries in restricted environments |
| [`rfortherestofus/ally`](https://rfortherestofus.com/ai-resources) | R helper package for installing curated skills | Useful for bootstrapping individual machines; commit vetted skills in team repos for reproducibility |
| **Quarto Kit** ([`skills/quarto-kit-skill.md`](../skills/quarto-kit-skill.md)) | Cataloged Quarto templates, extension project types (`atelier`), and Typst packages (`keisen`) | Run `python3 scripts/qk list` / `show` instead of memorizing versions |

---

## 6. Async, Parallel, and R/Python Interop: Production vs. Watch-Only

When scaling R or mixed R/Python workloads on a single machine or cluster, keep production dependencies clearly separated from experimental packages:

- **Use in production:** [`r-lib/mirai`](https://mirai.r-lib.org) (now under the `r-lib` GitHub org, redirected from `shikokuchuo/mirai`). Integrates cleanly with tidymodels `tune`, `targets`, and Shiny `promises`/`ExtendedTask`.
- **Watch-only (experimental):** [`r-lib/mori`](https://github.com/r-lib/mori) (shared-memory R object references) and [`shikokuchuo/mizu`](https://github.com/shikokuchuo/mizu) / `pymizu` / `libmizu` (lock-free single-machine zero-copy shared-memory IPC passing vectors, data frames, and Arrow tables between R and Python, with `later`/`promises` hooks). Promising for single-host mixed-language compute, but keep out of production dependencies until lifecycle status leaves experimental.

---

## 7. Related Resources in This Repo

- **Drop-in skill:** [`skills/posit-ai-ecosystem-skill.md`](../skills/posit-ai-ecosystem-skill.md)
- **Quarto authoring & Typst:** [`skills/quarto-skill.qmd`](../skills/quarto-skill.qmd) and [`skills/quarto-kit-skill.md`](../skills/quarto-kit-skill.md)
- **Shiny with Rhino:** [`skills/rhino-shiny-skill.md`](../skills/rhino-shiny-skill.md)
- **Tidymodels:** [`skills/tidymodels-skill.md`](../skills/tidymodels-skill.md)
- **Sensitive data gating:** [`skills/phi-scanning-skill.md`](../skills/phi-scanning-skill.md)
