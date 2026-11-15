---
name: researchclaw
description: Local-first AI Research OS (`MingxinYang/ResearchClaw`) combining paper search/download (`arxiv`, `semantic_scholar_search`), URL/browser extraction (`browse_url`, `browser_use`), BibTeX/LaTeX tooling, claim/evidence graphs, multi-agent control plane, cron automation, and `SKILL.md`/MCP support. Use when setting up or automating persistent literature discovery, paper synthesis, and research workflows.
license: Apache-2.0
metadata:
  homepage: "https://github.com/MingxinYang/ResearchClaw"
  repository: "https://github.com/MingxinYang/ResearchClaw"
---

# ResearchClaw (`MingxinYang/ResearchClaw`)

Use this skill when deploying or operating **ResearchClaw** (`Python >=3.10,<3.14`, Apache-2.0, FastAPI + Web Console + CLI) for persistent academic literature search, web/URL extraction, paper synthesis, BibTeX/LaTeX workflows, and experiment tracking.

## Quick Start

```bash
git clone https://github.com/MingxinYang/ResearchClaw.git
cd ResearchClaw
pip install -e .

# Initialize workspace (~/.researchclaw) and secret dir (~/.researchclaw.secret)
researchclaw init --defaults --accept-security

# Configure an LLM provider
researchclaw models config
# or non-interactively:
researchclaw models add openai --type openai --model gpt-5 --api-key sk-...

# Build web console (first run) & start FastAPI server on http://127.0.0.1:8088
cd console && npm install && npm run build && cd ..
researchclaw app --host 127.0.0.1 --port 8088
```

Supported provider types: `openai`, `anthropic`, `gemini`, `ollama`, `dashscope`, `deepseek`, `minimax`, `other`, `custom`.

## Built-in Research & Extraction Capabilities

- **Literature & Web Tools**: `semantic_scholar_search`, `browse_url`, `browser_use`, `memory_search`
- **Academic & Writing Tools**: `bibtex_search`, `bibtex_add_entry`, `bibtex_export`, `latex_template`, `latex_compile_check`, `data_describe`, `data_query`
- **Bundled Agent Skills** (`src/researchclaw/agents/skills/`): `arxiv`, `citation_network`, `literature_review`, `paper_summarizer`, `news`, `pdf`, `docx`, `pptx`, `xlsx`, `figure_generator`, `experiment_tracker`, `research_notes`, `research_workflows`, `browser_visible`, `cron`
- **Control Plane APIs**: `/api/health`, `/api/version`, `/api/control/*`, `/api/automation/*`, `/api/providers`, `/api/skills`, `/api/mcp`, `/api/workspace`
- **Persistent Stages**: `literature_search` -> `paper_reading` -> `note_synthesis` -> `hypothesis_queue` -> `experiment_plan` -> `experiment_run` -> `result_analysis` -> `writing_tasks` -> `review_and_followup`

## Workspace Separation

- State & artifacts live in `~/.researchclaw/` (`config.json`, `jobs.json`, `research/state.json`, `papers/`, `references/`, `experiments/`, `active_skills/`, `memory/`).
- Provider keys and persisted secrets live separately in `~/.researchclaw.secret/` (`envs.json`, `providers.json`).

## Guardrails

- Keep credentials in `~/.researchclaw.secret/` rather than committing keys inside `~/.researchclaw/` workspace files.
- Bind `researchclaw app` to `127.0.0.1` unless properly authenticated behind a reverse proxy.
