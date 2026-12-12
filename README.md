# Scraping Skills

A standardized collection of **40 web scraping, crawling, browser automation, Apify Actor, and media/platform extraction skills** built for Antigravity, Claude Code, Codex, Gemini CLI, Cursor, and Windsurf.

## Categories

- **Modern Frameworks & CLI/MCP Extractors (15)**: `crawl4ai` (Async Python/CLI/Docker/MCP LLM crawler), `scrapling` (Python HTTP/Browser/Spiders/MCP), `webclaw` (Rust CLI/MCP/RAG chunks/WARC), `cyberscraper-2077` (AI + Patchright + Streamlit), `pixelrag` (Visual web screenshot tiling via `pixelshot` CDP/Playwright + `Qwen3-VL` FAISS/Qdrant Visual RAG), `researchclaw` (Research OS: paper search, browser/URL extraction, BibTeX/MCP), `papers-skill` (Semantic Scholar search + arXiv PDF download & PyMuPDF text extraction CLI), `defuddle` (Clean webpage-to-Markdown CLI extractor), `efficient-web-research` (Layered token-efficient URL/GitHub/file fetch protocol), `web-scraper`, `firecrawl-scraper`, `tavily-web`, `exa-search`, `hasdata`, `hasdata-cli`
- **AI News & Browser Agents (2)**: `ai-news-researcher` (AI release research -> video angles), `browser-agent-operator` (safe Browser Agent / Computer Use playbook)
- **Browser Automation (5)**: `browser-automation`, `playwright-skill`, `go-playwright`, `go-rod-master`, `skyvern-browser-automation`
- **Apify Ecosystem (12)**: `apify-ultimate-scraper`, `apify-ecommerce`, `apify-lead-generation`, `apify-brand-reputation-monitoring`, `apify-competitor-intelligence`, `apify-market-research`, `apify-trend-analysis`, `apify-audience-analysis`, `apify-content-analytics`, `apify-influencer-discovery`, `apify-actor-development`, `apify-actorization`
- **Platform & Media Extraction (8)**: `adhx`, `x-twitter-scraper`, `linkedin-cli`, `youtube-full`, `ingest-youtube`, `youtube-summarizer`, `video-content-extractor`, `web-media-getter`

See [AGENTS.md](AGENTS.md) for the full skill matrix, workflow guidance, and safety boundaries.

## Layout

```text
scraping-skills/
├── .claude-plugin/plugin.json
├── .codex-plugin/plugin.json
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── gemini-extension.json
├── plugin.json
└── skills/
    └── <skill-name>/SKILL.md (42 skills)
```

## Local files

Use `.env.example` or a skill's documented configuration as a template. Local credentials, generated output, and downloaded assets belong in ignored paths. Read the relevant skill or upstream reference for setup and download instructions.
