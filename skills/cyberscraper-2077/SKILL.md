---
name: cyberscraper-2077
description: AI-powered Python web scraper and Streamlit assistant using Patchright/Playwright, BeautifulSoup4/lxml, LangChain (OpenAI, Gemini, LiteLLM, Ollama), optional Tor routing, multi-page URL ranges, and JSON/CSV/SQL/Excel/Google Sheets exports.
---

# CyberScraper 2077

Use this skill when setting up, customizing, or running [`CyberScraper-2077`](https://github.com/itsOwen/CyberScraper-2077) for LLM-driven structured extraction from dynamic web pages using Patchright (`PlaywrightScraper`), BeautifulSoup4, and LangChain.

## Stack & Key Modules

- **UI Entrypoint**: `main.py` + `app/streamlit_web_scraper_chat.py` (Streamlit chat interface)
- **Extraction & Prompting**: `src/web_extractor.py`, `src/prompts.py`, `src/models.py`, `src/ollama_models.py`
- **Browser Engine**: `src/scrapers/playwright_scraper.py` (`Patchright` undetected Playwright fork + `ScraperConfig`)
- **Tor Routing**: `src/scrapers/tor/` (`TorScraper`, `TorConfig`, `PySocks`, `aiohttp-socks`)
- **Exports**: `pandas` (`JSON`, `CSV`, `HTML`, `SQL`, `openpyxl`/`xlsxwriter` Excel) and Google Sheets OAuth (`src/utils/google_sheets_utils.py`)

---

## Setup & Model Configuration

**Requires Python 3.10+**.

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
playwright install
```

### Supported LLM Backends
1. **OpenAI / Gemini**:
   Set `OPENAI_API_KEY` or `GOOGLE_API_KEY` in `.env` / environment variables.
2. **LiteLLM Proxy** (any OpenAI/Anthropic/custom model):
   ```bash
   export LITELLM_API_KEY="your-proxy-key"
   export LITELLM_BASE_URL="http://localhost:4000/v1"
   export LITELLM_MODELS="my-gpt-model,my-claude-model"
   ```
3. **Local Ollama**:
   ```bash
   ollama pull llama3.1
   ```
   Select `ollama:<model>` in the UI (with Docker, pass `-e OLLAMA_BASE_URL=http://host.docker.internal:11434`).

### Run UI / Docker
```bash
streamlit run main.py
# Or Docker (recommended on Windows):
docker build -t cyberscraper-2077 .
docker run -p 8501:8501 -e OPENAI_API_KEY="..." -e GOOGLE_API_KEY="..." cyberscraper-2077
```

---

## Multi-Page Scraping & Export Syntax

CyberScraper parses paginated URL range patterns directly from chat prompts:

```text
https://example.com/products 1-5
https://example.com/search?q=items&page={page} 1-10
https://example.com/p/ 1-5,7,9-12
```

- **Caching**: `async-lru` + hash-based HTML/query caching (`_get_tiktoken_encoding()` singleton avoids repeated `tiktoken` initialization cost).
- **Google Sheets Upload**: Place Google OAuth `client_secret.json` in project root (`handle_oauth_callback()` in `main.py`).

---

## Operational Notes & Guardrails

- **Windows support**: Upstream recommends Docker on Windows for browser/native compatibility.
- **Compliance**: Only scrape public or authorized URLs; respect `robots.txt`, rate limits, and site Terms of Service. Do not attempt to bypass CAPTCHAs, authentication gates, or anti-bot challenges.
