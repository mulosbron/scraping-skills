---
name: webclaw
description: High-speed Rust web scraping and RAG extraction engine via CLI, MCP server, HTTP API, or Python package (webclaw_cli). Turns URLs into clean Markdown, LLM-optimized text, structured JSON via CSS/XPath/tables, chunked RAG streams, and WARC archives.
---

# Webclaw (`0xMassi/webclaw`)

Use this skill when extracting clean Markdown, structured JSON records, tables, PDFs, or RAG chunks from web pages using **webclaw** via its CLI (`webclaw`), MCP server (`webclaw-mcp`), self-hosted Firecrawl-compatible API, or Python bindings (`webclaw_cli`).

## Installation

### Agent MCP Setup (Claude Code, Codex, Cursor, Windsurf, OpenCode)
```bash
npx create-webclaw
```

### CLI / Prebuilt / Docker
- **Homebrew**: `brew tap 0xMassi/webclaw && brew install webclaw`
- **Cargo (from Git)**:
  ```bash
  cargo install --git https://github.com/0xMassi/webclaw.git --locked webclaw-cli
  cargo install --git https://github.com/0xMassi/webclaw.git --locked webclaw-mcp
  ```
- **Windows x64**: Download the prebuilt release ZIP (`webclaw.exe`) from GitHub Releases (requires Microsoft Visual C++ Redistributable x64), or build with MSVC + CMake 3.22+ + LLVM (`LIBCLANG_PATH`) + NASM.
- **Docker**: `docker run --rm ghcr.io/0xmassi/webclaw https://example.com`

### Python Wrapper (`webclaw_cli`)
```bash
cd python && uv build --wheel && pip install dist/webclaw_cli-*.whl
```
```python
import webclaw_cli as wc

md = wc.scrape("https://example.com", "llm")
titles = wc.select("https://books.toscrape.com", css="h3 a::attr(title)")
for page in wc.crawl("https://quotes.toscrape.com", max_pages=10):
    print(page["url"])
```

---

## CLI Extraction Patterns

### 1. Clean Markdown & LLM Context
```bash
# Full Markdown conversion
webclaw https://stripe.com --format markdown

# Compact LLM-optimized output
webclaw https://docs.anthropic.com --format llm

# Isolate article body & prune navigation/ads
webclaw https://example.com/blog/post --only-main-content
webclaw https://example.com --include "article, main" --exclude "nav, footer, .sidebar, .ad"
```

### 2. Structured Selection (CSS, XPath, Similar & Tables)
```bash
# Extract attributes or child fields into JSON objects
webclaw https://books.toscrape.com --select "h3 a::attr(href)"
webclaw https://books.toscrape.com --select "article.product_pod" \
  --field "title=h3 a::attr(title)" --field "price=.price_color"

# XPath 1.0 queries
webclaw https://books.toscrape.com --xpath "//article[@class='product_pod']" \
  --field "title=.//h3/a/@title" --field "price=.//p[@class='price_color']"

# Data tables -> normalized JSON arrays (skips layout/presentation tables)
webclaw "https://en.wikipedia.org/wiki/List_of_S%26P_500_companies" --tables

# Find by visible text/regex and generalize with --similar
webclaw https://books.toscrape.com --find-text "Tipping the Velvet" --similar
```

### 3. Question-Focused Filtering, RAG Chunking & Citations
```bash
# Score blocks by relevance to a question (-f llm)
webclaw "https://en.wikipedia.org/wiki/Rust_(programming_language)" -f llm \
  --query "Who began the language as a personal project?"

# Token-bounded chunks for RAG (with heading_path, index, url)
webclaw https://quotes.toscrape.com --crawl --depth 1 --chunk 512 --chunk-overlap 50

# Move links into numbered Markdown footnotes
webclaw https://en.wikipedia.org/wiki/Web_scraping --citations
```

### 4. Caching, Archiving (WARC) & JS Rendering
```bash
# Reuse cached HTTP responses (~/.cache/webclaw or WEBCLAW_CACHE_DIR)
webclaw https://example.com --cache

# Archive ISO 28500 WARC responses
webclaw https://docs.example.com --crawl --depth 2 --warc site.warc.gz > site.md

# Headless/local Chrome rendering (when built with `--features browser`)
webclaw https://example.com --render auto
webclaw https://example.com --render always --wait-for "#app li" --block images,fonts,media
webclaw https://quotes.toscrape.com/scroll --scroll
webclaw https://example.com --actions '[{"type": "click", "selector": "button.load-more", "repeat": 3}]'

# Screenshots, PDF print, MHTML snapshot
webclaw https://example.com --screenshot page.png --full-page
webclaw https://example.com --save-pdf page.pdf --paper a4 --print-background
webclaw https://example.com --save-mhtml page.mhtml --scroll
```

---

## Architecture Notes & Guardrails

- **MCP Server Tools**: `webclaw-mcp` exposes `scrape`, `crawl`, `batch`, `select`, and `screenshot` with matching options (`query`, `chunk`, `citations`, `block`, `actions`).
- **SSR/SSRF Safety in Browser Mode**: Built-in Chrome launches enforce private/loopback/link-local blocking for HTTP/WebSockets and disable WebRTC UDP leaks unless routed behind an explicit proxy or existing `--cdp-url` browser.
- **Compliance**: Respect site terms, `robots.txt`, and rate limits; do not use automated tools to defeat CAPTCHAs or anti-bot access controls.
