# Hi, I'm Abdelkader

I build data and AI infrastructure for AI-native startups. Pipelines, RAG systems, LLM orchestration, and the production ops to keep it all running.

I operate as Beyondapex.

## Recent work

### Creator Agent

A pipeline that turns a URL, YouTube video, or plain text into a finished short-form or long-form video. Voice cloning, lip-synced avatar, AI-generated backgrounds, animated captions, data overlays.

Built on LangGraph with checkpoint-resumable state in Postgres. Nine services coordinated end to end. Two human review gates so nothing ships without a sign-off. Retry from any node, so a failure at step 7 doesn't restart from step 1. Telegram integration for approve and reject from a phone.

### LexSQL

Live at [lexsql.com](https://lexsql.com).

Upload a CSV or Excel file, ask "what were last quarter's top-selling products," get a formatted table and a chart. Every user's data sits in its own DuckDB instance. Every LLM-generated query is validated before execution.

Provider-agnostic via LiteLLM, so you can swap GPT, Gemini, or Claude with one env var. Dedicated security test suite covering SQL injection and unsafe query patterns. Schema metadata cached at upload time with a transparent fallback to live queries. Conversation context sends metadata only, not full result rows, so follow-up questions stay cheap on tokens.

### CryptoSight

A crypto market dashboard that tells you the historical win rate of the current setup by matching it against thousands of past patterns.

Vector similarity on pgvector with an ivfflat index and cosine distance. Numerical indicators (RSI, MACD, Bollinger) are textualized into pseudo-narrative so they live in the same latent space as language. Every trade recommendation is grounded in past outcomes, not LLM intuition.

### FAA Aircraft Tracker

Production system for a US aircraft brokerage. Scrapes the FAA registry daily, detects field-level changes across 60K+ aircraft, and sends a prioritized morning email with deal scores and suggested actions.

3-tier scrape with TLS fingerprint spoofing (curl_cffi) to get past Akamai on the FAA CDN. SHA-256 partial-hash diff that skips 95% of per-aircraft fetches once the system is in steady state. Generator-based streaming so a 20K-record batch never fully lives in memory.

Ops layer: Kamal deployment, nightly pg_dump with rotation, off-site email backup. fcntl run-locking and production-secret validation at startup.

## Stack

Backend: Python (FastAPI, async, SQLAlchemy 2.x), PostgreSQL, DuckDB, Redis.

AI and data: LangGraph, LiteLLM, OpenAI, Gemini, Anthropic, ElevenLabs, pgvector.

Infra: Docker, Kamal, GitHub Actions, MinIO, S3, Cloudflare.

Frontend when needed: Next.js, React, Tailwind, HTMX.

## Work with me

I'm currently taking on a few engagements with AI-native startups who need:

- Data and AI infrastructure built from scratch.
- Existing pipelines hardened for production.
- A specific subsystem built (a RAG layer, an agent loop, an internal tool).

If that sounds like you, DM me on LinkedIn. Tell me what you're building and where it's bottlenecking. We'll figure it out from there.

LinkedIn: [linkedin.com/in/aeklaz](https://www.linkedin.com/in/aeklaz)
