# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A Telegram bot that analyzes food (from photos or text descriptions), estimates nutrition (calories/protein/carbs/fats), stores entries in PostgreSQL, and reports per-user stats and history. It talks to the Anthropic API directly over HTTP.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run the bot (long-polling; blocks)
python bot.py
```

There is **no test suite, linter, or build step** configured — `python bot.py` is the only entrypoint. The `run_bot.sh`, `start_bot.sh`, `run_in_tmux.sh` scripts and `com.user.foodtrackerbot.plist` are macOS-specific launchers with hardcoded local paths (`/Users/DimaH/...`) and are not portable.

## Required environment variables

Loaded via `python-dotenv` from a `.env` file (see `bot.py` / `ai_services.py` / `database.py`):

- `TELEGRAM_BOT_TOKEN` — from @BotFather
- `ANTHROPIC_API_KEY` — Anthropic API key
- `DATABASE_URL` — PostgreSQL connection string. **Required by `database.py` but not documented in README.md or listed in `render.yaml`** — it must be added wherever the bot is deployed or it will crash on startup.

## Architecture

Three modules, each a single responsibility, wired together in `bot.py`:

- **`bot.py`** — Telegram entrypoint and handlers. Instantiates one module-level `AIService` and `Database`. Registers command handlers (`/start`, `/help`, `/stats`, `/history`, `/delete`) plus a `filters.PHOTO` handler and a text handler. Every message handler calls `db.add_user(...)` (upsert) before doing work, so users are created lazily on first interaction. Uses `run_polling()` — not webhooks.

- **`ai_services.py`** — All Anthropic calls. Note it uses raw `httpx` against `https://api.anthropic.com/v1/messages`, **not** the `anthropic` SDK (even though `anthropic` is pinned in `requirements.txt`). Two different models are hardcoded: text analysis uses `claude-3-5-sonnet-20241022`; image analysis uses `claude-3-sonnet-20240229`. The prompts instruct Claude to return **only a JSON object**; the public methods are `get_combined_analysis(text)` and `get_image_analysis(bytes)`.

- **`database.py`** — `psycopg2` (RealDictCursor). `ensure_tables()` runs `CREATE TABLE IF NOT EXISTS` for `users` and `food_entries` on construction, so no separate migration step exists. A **single shared connection** is opened in `__init__` and reused for all queries (not connection-pooled or per-request).

### Data flow

1. Photo/text arrives → handler downloads/preprocesses input.
2. `AIService` sends it to Claude, expecting a JSON object back.
3. **JSON parsing is defensive**: on parse failure the text path retries with a `re.search(r'\{.*\}', ...)` regex to extract embedded JSON; the image path has a **fallback** that re-describes the image and re-runs it through the text analyzer.
4. On success the result dict is written via `db.add_food_entry` and formatted back to the user.
5. Errors surface as `{"error": ...}` dicts (sometimes with `raw_response`) that handlers detect by checking `"error" in result` and reply with the message.

## Conventions and gotchas

- **Error handling is dict-based, not exceptions**: AIService methods return `{"error": "..."}` rather than raising; callers must check `"error" in result`. Preserve this pattern when adding analysis paths.
- **Nutrition result contract**: downstream code expects the keys `calories`, `protein`, `carbs`, `fats`, `analysis` (plus `description` for images). `db.add_food_entry` coerces the numeric fields with `float(...)` and defaults missing keys to `0`/`""`.
- `ai_services.py` runs `test_claude_api()` **at import time**, which makes a live blocking Anthropic call on startup and logs the result — importing the module has network side effects.
- Logging is set to `DEBUG` and full Claude request/response bodies are logged, which can be noisy/sensitive in production.
- The text handler rejects messages over 1000 chars and normalizes whitespace/bullets before analysis.
- Deployment target is Render (`render.yaml`, `env: python`), though the bot uses polling rather than a web server.
