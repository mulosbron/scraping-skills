---
name: crawl4ai
description: Open-source LLM-friendly async web crawler and scraper (`crawl4ai` v0.9.5) via Python API, `crwl` CLI, self-hosted Docker REST/MCP server, or Crawl4AI Cloud. Use when turning web pages into clean/fit Markdown for RAG, extracting structured JSON via CSS/XPath/regex/LLM schemas, running deep or adaptive multi-page crawls, or managing persistent Playwright browser profiles.
version: "0.9.5"
license: Apache-2.0
metadata:
  homepage: "https://docs.crawl4ai.com/"
  repository: "https://github.com/unclecode/crawl4ai"
---

# Crawl4AI (`unclecode/crawl4ai`)

Use this skill when building web-to-Markdown pipelines, structured JSON extractors, deep/adaptive crawls, or headless browser automation using **Crawl4AI** (`Python >=3.10`, Apache-2.0).

## Installation & Setup

### Python Library + `crwl` CLI
```bash
pip install -U crawl4ai
crawl4ai-setup        # installs and configures Playwright Chromium once
crawl4ai-doctor       # verifies browser and dependency health
```
If browser setup fails:
```bash
python -m playwright install --with-deps chromium
```
Optional extras in `pyproject.toml`: `crawl4ai[pdf]`, `crawl4ai[torch]`, `crawl4ai[transformer]`, `crawl4ai[cosine]`, `crawl4ai[all]`.

### Self-Hosted Docker Server (REST + MCP)
```bash
export CRAWL4AI_API_TOKEN="$(openssl rand -hex 32)"
docker run -d -p 11235:11235 --name crawl4ai --shm-size=1g \
  -e CRAWL4AI_API_TOKEN="$CRAWL4AI_API_TOKEN" \
  unclecode/crawl4ai:latest
```
- REST endpoints (require `Authorization: Bearer $CRAWL4AI_API_TOKEN`): `/md`, `/html`, `/crawl`, `/crawl/stream`, `/screenshot`, `/pdf`, `/execute_js`
- Dashboard & Playground: `http://localhost:11235/dashboard` and `http://localhost:11235/playground`

### Crawl4AI Cloud / Hosted MCP
Hosted API base URL: `https://api.crawl4ai.com` (`CRAWL4AI_KEY`, endpoints `/scrape`, `/scrape/batch`, `/scrape/jobs`, `/extract`, `/search`, `/serp`, `/answer`).
```bash
claude mcp add --transport http crawl4ai https://api.crawl4ai.com/mcp \
  --header "Authorization: Bearer $CRAWL4AI_KEY"
```

## Core Python API (`crawl4ai`)

### 1. Basic Async Crawl to Markdown
```python
import asyncio
from crawl4ai import AsyncWebCrawler

async def main():
    async with AsyncWebCrawler() as crawler:
        result = await crawler.arun(url="https://news.ycombinator.com")
        print(result.markdown)

asyncio.run(main())
```

### 2. Clean & Fit Markdown (Content Filtering)
Use `DefaultMarkdownGenerator` with `PruningContentFilterLXML`, `PruningContentFilter`, `BM25ContentFilter` (query-focused), or `LLMContentFilter` to strip navigation/boilerplate into `result.markdown.fit_markdown`:
```python
import asyncio
from crawl4ai import AsyncWebCrawler, BrowserConfig, CrawlerRunConfig, CacheMode
from crawl4ai.content_filter_strategy import PruningContentFilterLXML
from crawl4ai.markdown_generation_strategy import DefaultMarkdownGenerator

async def main():
    run_config = CrawlerRunConfig(
        cache_mode=CacheMode.BYPASS,
        markdown_generator=DefaultMarkdownGenerator(
            content_filter=PruningContentFilterLXML(
                threshold=0.48,
                threshold_type="fixed",
                min_word_threshold=0,
            )
        ),
    )
    async with AsyncWebCrawler(config=BrowserConfig(headless=True)) as crawler:
        result = await crawler.arun(
            url="https://en.wikipedia.org/wiki/Web_crawler",
            config=run_config,
        )
        print(len(result.markdown.raw_markdown), len(result.markdown.fit_markdown))

asyncio.run(main())
```

### 3. Dynamic Pages & Non-LLM Structured Extraction (`JsonCssExtractionStrategy`)
Scroll infinite/lazy pages with `scan_full_page=True` and extract structured JSON with zero LLM cost using `JsonCssExtractionStrategy` (or `JsonXPathExtractionStrategy`, `JsonLxmlExtractionStrategy`, `RegexExtractionStrategy`):
```python
import asyncio, json
from crawl4ai import AsyncWebCrawler, BrowserConfig, CrawlerRunConfig, CacheMode, JsonCssExtractionStrategy

schema = {
    "name": "Quotes",
    "baseSelector": "div.quote",
    "fields": [
        {"name": "text", "selector": "span.text", "type": "text"},
        {"name": "author", "selector": "small.author", "type": "text"},
        {"name": "tags", "selector": "a.tag", "type": "list", "fields": [{"name": "tag", "type": "text"}]},
    ],
}

async def main():
    run_config = CrawlerRunConfig(
        extraction_strategy=JsonCssExtractionStrategy(schema),
        scan_full_page=True,
        scroll_delay=0.5,
        cache_mode=CacheMode.BYPASS,
    )
    async with AsyncWebCrawler(config=BrowserConfig(headless=True)) as crawler:
        result = await crawler.arun(url="https://quotes.toscrape.com/scroll", config=run_config)
        items = json.loads(result.extracted_content)
        print(len(items), items[0])

asyncio.run(main())
```

### 4. Typed LLM Extraction (`LLMExtractionStrategy` + Pydantic)
Supports any LiteLLM provider string (e.g., `"openai/gpt-4o-mini"` or local `"ollama/llama3.3"` with `api_token="no-token"`):
```python
import os, asyncio
from pydantic import BaseModel, Field
from crawl4ai import AsyncWebCrawler, CrawlerRunConfig, CacheMode, LLMConfig, LLMExtractionStrategy

class ModelFee(BaseModel):
    model_name: str = Field(..., description="Name of the model.")
    input_fee: str = Field(..., description="Fee for input tokens.")
    output_fee: str = Field(..., description="Fee for output tokens.")

async def main():
    run_config = CrawlerRunConfig(
        cache_mode=CacheMode.BYPASS,
        extraction_strategy=LLMExtractionStrategy(
            llm_config=LLMConfig(provider="openai/gpt-4o-mini", api_token=os.getenv("OPENAI_API_KEY")),
            schema=ModelFee.model_json_schema(),
            extraction_type="schema",
            instruction="Extract every model name with its input and output token fee.",
        ),
    )
    async with AsyncWebCrawler() as crawler:
        result = await crawler.arun(url="https://openai.com/api/pricing/", config=run_config)
        print(result.extracted_content)

asyncio.run(main())
```

### 5. Persistent Browser Profiles & Sessions
```python
from pathlib import Path
from crawl4ai import AsyncWebCrawler, BrowserConfig, CrawlerRunConfig, CacheMode

user_data_dir = str(Path.home() / ".crawl4ai" / "browser_profile")
browser_config = BrowserConfig(headless=True, user_data_dir=user_data_dir, use_persistent_context=True)
run_config = CrawlerRunConfig(cache_mode=CacheMode.BYPASS)
```

### 6. Multi-URL, Deep & Adaptive Crawling
Exported top-level primitives in `crawl4ai`:
- **Batch concurrency**: `await crawler.arun_many(urls, config=run_config, dispatcher=MemoryAdaptiveDispatcher())` (also `SemaphoreDispatcher`, `RateLimiter`, `CrawlerMonitor`).
- **Deep crawling**: `BFSDeepCrawlStrategy(max_depth=..., max_pages=..., filter_chain=FilterChain(...), url_scorer=..., include_external=False, resume_state=...)`, `DFSDeepCrawlStrategy`, `BestFirstCrawlingStrategy`, plus `URLPatternFilter`, `DomainFilter`, `ContentTypeFilter`, `KeywordRelevanceScorer`.
- **Adaptive crawling & seeding**: `AdaptiveCrawler`, `AdaptiveConfig`, `AsyncUrlSeeder` (`SeedingConfig`), `DomainMapper` (`DomainMapperConfig`), `VirtualScrollConfig`.
- **HTTP-only / Docker client**: `HTTPCrawlerConfig`, `Crawl4aiDockerClient`, `ProxyConfig`, `RoundRobinProxyStrategy`.

## `crwl` Command-Line Reference

```bash
# Single page as Markdown
crwl https://news.ycombinator.com -o markdown

# Fit (filtered) Markdown to file
crwl https://example.com -o markdown-fit -O page.md

# Deep crawl (bfs | dfs | best-first)
crwl https://docs.crawl4ai.com --deep-crawl bfs --max-pages 10

# Ask a question using configured LLM (set via: crwl config)
crwl https://www.example.com/products -q "Extract all product prices"

# Structured JSON extraction with schema + inline crawler/browser options
crwl https://example.com -s schema.json -j "Extract items" -o json -c scan_full_page=true -b headless=true

# Manage profiles and local CDP browser sessions
crwl profiles
crwl cdp --port 9222
```

Valid `-o/--output` choices: `all`, `json`, `markdown`, `md`, `markdown-fit`, `md-fit`.
Other CLI commands: `crwl config`, `crwl browser`, `crwl examples`, `crawl4ai-download-models`, `crawl4ai-migrate`.

## Guardrails

- Prefer `JsonCssExtractionStrategy` / `JsonXPathExtractionStrategy` / `RegexExtractionStrategy` over `LLMExtractionStrategy` for repetitive structured templates to avoid token cost and latency.
- Set `CacheMode.BYPASS` during active development or when fresh live content is required; keep default caching for repeatable parsing experiments.
- Respect site terms of service, `robots.txt`, rate limits (`RateLimiter`), and access controls; never use automation tools to bypass CAPTCHAs or interactive anti-bot/human-verification gates.
