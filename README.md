# OMNIX

OMNIX is a community-operations workspace for Florida State RP. The current dashboard includes demo-only department, staff, and application data. Discord authentication and the multi-provider AI chat are connected; the sample operational records are not yet backed by a database or Discord/ER:LC integrations.

## What is connected

- Discord OAuth sign-in, with access limited to members of the configured Discord server.
- Server-side model discovery and chat for OpenRouter, OpenAI, Anthropic, and Google Gemini. Members can choose from the models available through configured provider keys.
- HttpOnly signed sessions, per-user AI request limits, provider request bounds, and a Redis-backed limiter in production.
- A React/Vite frontend served by the FastAPI app from one container.

Provider keys are only read by the backend. Chat prompts are sent to the selected AI provider, so do not enter passwords, API keys, or sensitive member information. No provider is configured by default.

The public draft Terms of Service and Privacy Policy are available at `/terms/` and `/privacy/`, including without Discord sign-in. Before publishing them as final, the Omnix Team should have them reviewed, provide a public privacy contact outside Discord, and confirm the actual operators, providers, data retention, and applicable requirements. Update the policy whenever the bot or website's data practices change.

## Local setup

Copy `.env.example` to `.env`, add the Discord and AI provider values you want to test, then create a random session secret:

```powershell
Copy-Item .env.example .env
node -e "console.log(require('node:crypto').randomBytes(48).toString('base64url'))"
```

Put the generated value in `SESSION_SECRET`. In the Discord Developer Portal, add this exact local OAuth redirect URI:

```text
http://localhost:8000/api/auth/discord/callback
```

The easiest local run uses Docker Compose:

```powershell
docker compose up --build
```

Open `http://localhost:8000`. Docker Compose runs the web app and Redis; Discord sign-in requires valid Discord application credentials and a configured guild ID. At least one AI provider API key is needed for chat.

For frontend development with Vite, install the frontend dependencies and run the backend and frontend separately:

```powershell
docker compose up -d redis
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend\requirements-dev.txt
uvicorn app.main:app --app-dir backend --reload --env-file .env
```

In another terminal:

```powershell
npm --prefix frontend ci
npm --prefix frontend run dev
```

The Vite server proxies `/api` requests to `http://127.0.0.1:8000`. For this mode, set `FRONTEND_ORIGIN` and `CORS_ORIGINS` to `http://localhost:5173` in `.env`; keep the OAuth callback URI on port 8000.

## Tests and frontend checks

```powershell
pytest -q backend\tests
npm --prefix frontend run lint
npm --prefix frontend run build
```

## Railway deployment checklist

Deploy the repository root as a single Railway web service. Railway will build the root `Dockerfile`; the container reads Railway's `PORT` and serves both the frontend and API. Add a Railway Redis service and reference its connection URL as `REDIS_URL` on the web service.

Set these variables in Railway (never commit their values):

| Variable | Value |
| --- | --- |
| `APP_ENV` | `production` |
| `FRONTEND_ORIGIN` | The deployed HTTPS origin, for example `https://omnix.example.com` |
| `CORS_ORIGINS` | The allowed HTTPS origin(s), comma-separated |
| `DISCORD_CLIENT_ID` | Discord application client ID |
| `DISCORD_CLIENT_SECRET` | Discord application client secret |
| `DISCORD_GUILD_ID` | Florida State RP Discord server ID |
| `DISCORD_REDIRECT_URI` | `https://your-domain/api/auth/discord/callback` |
| `SESSION_SECRET` | A random secret of at least 32 characters |
| `SESSION_COOKIE_SECURE` | `true` |
| `SESSION_COOKIE_SAMESITE` | `lax` |
| `REDIS_URL` | Railway Redis connection URL |
| `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` | Add at least one key for the providers you want to offer |

In Discord Developer Portal → OAuth2, register the same HTTPS callback URI used in `DISCORD_REDIRECT_URI`. The app requests the `identify` and `guilds` scopes to verify the user's identity and server membership. The backend refuses to start in production if required security, Redis, or provider configuration is missing.

Before inviting members, verify `/api/healthz`, Discord membership restriction, model selection, chat responses, and the configured provider's usage limits. The dashboard's department, staff, and application records are still sample data; do not treat them as live community records.

## Discord AI bot

The optional bot is a separate process from website sign-in. It replies to messages containing the standalone words `Omnix`, `Omix`, or `Omnics` (case-insensitive) in channels it can access in the configured server. It ignores other bots, direct messages, and other servers. Only the triggering message is sent to the configured AI provider; the bot does not have access to website records or earlier conversation history. The reply is visible in the channel, so tell members not to include sensitive information.

In the Discord Developer Portal, enable the **Message Content Intent** on the Bot page. Invite the bot to your server with permissions to view channels, read message history, and send messages; grant thread permissions if it should reply in threads. Channel permission overrides determine where it can respond. Keep the bot token private and rotate it if exposed.

Set `DISCORD_BOT_TOKEN`, `DISCORD_GUILD_ID`, `DISCORD_AI_PROVIDER` (`openrouter`, `openai`, `anthropic`, or `google`), `DISCORD_AI_MODEL` (an exact model ID available to that provider), and the corresponding provider API key. `REDIS_URL` is required in production so bot and website requests share per-user rate limits. The bot uses one configured model; the website model picker does not change it.

To run locally after installing `bot\requirements.txt`, set those variables in your environment and run:

```powershell
$env:PYTHONPATH = "backend"
.\.venv\Scripts\python.exe bot\main.py
```

For Railway, create a **separate service** from the same source with the root build context and `deploy/Dockerfile.bot` as its Dockerfile. Configure the bot variables and Redis URL on that service; it has no HTTP port. The bot has not been installed or connected to Discord automatically.
