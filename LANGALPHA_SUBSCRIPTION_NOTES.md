# LangAlpha - Using Your Anthropic Subscription (temporary notes)

> Scratch notes. Not for commit/push. Delete when done.
> Repo: https://github.com/dhishan/LangAlpha

## Goal
Try LangAlpha for $0 using your existing Claude Pro/Max subscription (via
LangAlpha's built-in "Connect Claude" OAuth), running locally on Docker.

## Why this works
LangAlpha ships a first-class OAuth login for subscriptions (not a hack):
- `src/server/services/claude_oauth.py` - OAuth handshake
- `src/server/app/oauth.py` - endpoints
- `src/server/database/oauth_tokens.py` - encrypted token store (pgcrypto)
- `src/llms/extension/anthropic_oauth.py` - `ChatAnthropicOAuth` sends
  `Authorization: Bearer <sk-ant-oat...>` + the Claude Code identity block
  (required for Sonnet/Opus on a subscription token).

## Steps
1. Start Docker Desktop (give it ~8GB RAM).
2. Clone + start (no LLM key needed to boot):
   ```bash
   git clone https://github.com/dhishan/LangAlpha.git
   cd LangAlpha
   make config   # can skip the API-key prompts
   make up
   ```
3. Open http://localhost:5173
4. Go to model / provider (BYOK) settings -> choose "Connect Claude"
   (Claude Code OAuth).
5. Popup runs OAuth against Anthropic. Log in with the account that has your
   Pro/Max subscription and authorize. Token is stored encrypted.
6. Set agent models to Claude (e.g. Sonnet for subagents, Opus for the
   smart role).

Endpoints after `make up`:
- Web: http://localhost:5173
- API + docs: http://localhost:8000/docs
- Health: `curl http://localhost:8000/health`

## Free data / sandbox (keep it $0)
- Market data: Yahoo Finance is built in, no key (no real-time/intraday/macro/options).
- Sandbox (PTC): local Docker sandbox, no `DAYTONA_API_KEY` (weaker isolation, fine locally).
- Search: skip, or add a free-tier `TAVILY_API_KEY` later.
- Optional upgrade later: free-tier `FMP_API_KEY` for real fundamentals/macro/filings/options.

## Caveats (important)
- Rate limits: Pro/Max caps are sized for interactive Claude Code, not a swarm
  of parallel subagents. Big "screen the market" runs WILL throttle. Test on
  1-2 tickers while evaluating.
- ToS: Anthropic gates subscription tokens to Claude Code. Using them in a
  third-party app is gray-area even though LangAlpha supports it. Keep usage
  modest; treat as evaluation, not daily driver; account-ban risk exists.
- Fragile: Anthropic can change the OAuth/identity gating and break it anytime.

## If you'd rather stay fully supported
- Use a Console API key (`ANTHROPIC_API_KEY`, pay-per-token) instead of the
  subscription. Or evaluate for free with a Gemini free-tier key
  (`GEMINI_API_KEY` from aistudio.google.com/apikey) - LangAlpha is
  provider-agnostic.
