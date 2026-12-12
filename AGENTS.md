# Web Scraping, Crawling & Extraction Skills

A standardized collection of **42 skills** for extracting structured data, Markdown/LLM context, media, and feeds across HTTP APIs, headless browsers, Rust/Go/Python crawlers, Apify Actors, and social/media platforms.

## Skills

### Modern Scraping Frameworks & Engines (From Local Repos + Core)
| Skill | Read when |
|---|---|
| `skills/crawl4ai/SKILL.md` | LLM-friendly async crawler (`AsyncWebCrawler`), fit Markdown filters, CSS/XPath/LLM schema extraction, deep/adaptive crawling, `crwl` CLI, and Docker/Cloud MCP. |
| `skills/scrapling/SKILL.md` | Python scraping with `Scrapling` (`Fetcher`, `AsyncFetcher`, `StealthyFetcher`, `RemoteSession` CDP, adaptive selectors, `Spider`/`CrawlSpider`/`SitemapSpider`, MCP). |
| `skills/webclaw/SKILL.md` | Fast Rust CLI, MCP server (`webclaw-mcp`), HTTP API, and Python `webclaw_cli` for Markdown/LLM extraction, CSS/XPath/table pickers, RAG `--chunk`, and WARC archiving. |
| `skills/cyberscraper-2077/SKILL.md` | AI-driven scraping UI & Patchright extractor supporting OpenAI, Gemini, LiteLLM, Ollama, Tor routing, and Excel/SQL/Google Sheets export. |
| `skills/pixelrag/SKILL.md` | Visual web scraping & RAG (`PixelRAG` / `PixelBrowse`): `pixelshot` CDP/Playwright screenshot tiling (`--tile-height 1568 --wait-network-idle`), Pillow crop-and-zoom, and `Qwen3-VL` + FAISS/Qdrant visual indexing (`pixelrag index/serve`). |
| `skills/web-scraper/SKILL.md` | Multi-strategy structured extraction (tables, lists, pricing, pagination, CSV/JSON export). |
| `skills/defuddle/SKILL.md` | Clean webpage-to-Markdown/JSON/metadata CLI extraction (`defuddle parse <url> --md`), stripping nav and clutter. |
| `skills/efficient-web-research/SKILL.md` | Layered token-efficient URL, GitHub API, PDF/file, and web-search extraction protocol before browser fallback. |
| `skills/firecrawl-scraper/SKILL.md` | Deep web scraping, crawling, screenshots, and PDF parsing via Firecrawl API. |
| `skills/tavily-web/SKILL.md` | Web search, URL content extraction, and site crawling via Tavily API. |
| `skills/exa-search/SKILL.md` | Semantic/embeddings web search, similar-content discovery, and structured research via Exa API. |
| `skills/hasdata/SKILL.md` | Web scraping and structured web data extraction via HasData APIs. |
| `skills/hasdata-cli/SKILL.md` | Command-line search, scraping, and structured web data access via HasData CLI. |

### Browser Automation & Headless Clients
| Skill | Read when |
|---|---|
| `skills/browser-automation/SKILL.md` | Reliable browser automation architecture across scraping, form interaction, and web agents. |
| `skills/playwright-skill/SKILL.md` | Node/TypeScript Playwright scripting for dynamic pages and automated extraction. |
| `skills/go-playwright/SKILL.md` | Robust browser automation and scraping workflows using Playwright Go. |
| `skills/go-rod-master/SKILL.md` | Chrome DevTools Protocol automation and scraping in Go with `go-rod`. |
| `skills/skyvern-browser-automation/SKILL.md` | AI-powered form navigation, credentialed workflows, and structured extraction via Skyvern. |

### Apify Ecosystem (12 Skills)
| Skill | Read when |
|---|---|
| `skills/apify-ultimate-scraper/SKILL.md` | Selecting and running the right Apify Actor across 55+ prebuilt platform scrapers. |
| `skills/apify-ecommerce/SKILL.md` | Extracting product catalogs, prices, reviews, and seller data from e-commerce sites. |
| `skills/apify-lead-generation/SKILL.md` | Collecting business/contact leads across supported directories and platforms. |
| `skills/apify-brand-reputation-monitoring/SKILL.md` | Monitoring reviews, ratings, and brand mentions across platforms. |
| `skills/apify-competitor-intelligence/SKILL.md` | Analyzing competitor pricing, listings, ads, and market positioning. |
| `skills/apify-market-research/SKILL.md` | Extracting geographic, pricing, consumer behavior, and validation datasets. |
| `skills/apify-trend-analysis/SKILL.md` | Tracking trend signals across Google Trends and social platforms. |
| `skills/apify-audience-analysis/SKILL.md` | Extracting audience demographics and engagement breakdowns across social channels. |
| `skills/apify-content-analytics/SKILL.md` | Measuring campaign and post engagement metrics across social platforms. |
| `skills/apify-influencer-discovery/SKILL.md` | Discovering and evaluating creators/influencers and campaign metrics. |
| `skills/apify-actor-development/SKILL.md` | Authoring custom Apify Actors (`.actor/actor.json`, Crawlee/Playwright/Cheerio). |
| `skills/apify-actorization/SKILL.md` | Packaging existing scrapers or CLI tools into serverless Apify Actors. |

### Platform & Media Extractors
| Skill | Read when |
|---|---|
| `skills/adhx/SKILL.md` | Converting X/Twitter URLs into clean, structured LLM-friendly JSON. |
| `skills/x-twitter-scraper/SKILL.md` | Automating tweet search, exports, and X/Twitter API/SDK workflows. |
| `skills/linkedin-cli/SKILL.md` | Querying LinkedIn profiles, people, companies, and workflows via CLI. |
| `skills/youtube-full/SKILL.md` | Fetching YouTube transcripts, channel videos, search, and playlists via TranscriptAPI. |
| `skills/ingest-youtube/SKILL.md` | Pulling YouTube transcripts into Markdown notes via `yt-dlp` and VTT cleanup. |
| `skills/youtube-summarizer/SKILL.md` | Extracting YouTube video transcripts and producing structured summaries. |
| `skills/video-content-extractor/SKILL.md` | Extracting MP4 keyframes + Tesseract OCR transcripts into timestamped Markdown. |
| `skills/web-media-getter/SKILL.md` | Querying free stock/archival/GIF media APIs with license metadata and downloads. |
| `skills/researchclaw/SKILL.md` | Local-first AI Research OS (`ResearchClaw`) combining arXiv/Semantic Scholar paper search, URL/browser extraction, BibTeX/LaTeX tools, and MCP. |
| `skills/papers-skill/SKILL.md` | Lightweight Python CLI (`scripts/papers.py`) for Semantic Scholar search, citations, arXiv PDF downloads, and PyMuPDF text extraction. |
| `skills/ai-news-researcher/SKILL.md` | Latest AI releases/keynotes from the web -> ready-to-film YouTube and livestream angles. |
| `skills/browser-agent-operator/SKILL.md` | Safe playbook + prompt templates for Browser Agent / Computer Use (Docs drafting, WordPress, inbox triage, forms). |

## How to work

1. **Pick the lightest tool that works.** Prefer official feeds, sitemaps, HTTP requests (`webclaw`, `Scrapling Fetcher`, `hasdata`), or dedicated APIs before spinning up headless browsers.
2. **Use headless browsers only for JS-rendered pages.** Choose `Scrapling StealthyFetcher`, `webclaw --render auto`, `playwright-skill`, or `go-rod-master` when content requires client-side execution or DOM interaction.
3. **Output compact, structured formats.** Prefer `--format llm`, `--only-main-content`, CSS/XPath pickers, JSON/JSONL, or RAG chunks rather than dumping raw HTML boilerplate into context.

## Boundaries

- Only access publicly available or explicitly authorized resources; respect `robots.txt`, rate limits, and Terms of Service.
- Never solve, bypass, or defeat CAPTCHAs, anti-bot verification gates (Cloudflare Turnstile, reCAPTCHA, hCaptcha, etc.), paywalls, or authentication controls.
- Clean up temporary HTML/Markdown dumps after reading and never log or commit API keys, proxy credentials, or cookies.

## Local files and publishing

Keep credentials, caches, generated output, and downloaded assets out of commits. Before using a missing asset, follow the source and revision recorded in the skill or package documentation. Store downloads in the documented ignored location.
