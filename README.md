# Intent Agent

**An AI operations broker that never holds your credentials.**

Intent Agent turns a vague prompt into a compiled, reviewable intent, then
executes it against third-party SaaS APIs using short-lived tokens fetched at
call time from **Auth0 Token Vault**. Destructive actions are paused and require
an explicit, cryptographic **step-up approval** before they run.

The agent process only ever sees the scopes it was granted for one call — never a
long-lived refresh token, never a provider secret.

---

## Why

An agent that can read your mail and file GitHub issues needs credentials for
both. The usual shortcut — paste long-lived API keys into the agent's
environment — means one prompt-injection bug hands over everything, forever.

Intent Agent inverts that:

| Traditional agent | Intent Agent |
|---|---|
| Long-lived provider keys in env | Tokens minted per call from Token Vault |
| Broad scopes granted at setup | Scopes compiled from the intent, shown before execution |
| Destructive calls run silently | Step-up approval gate with a one-time ticket |
| Provider errors surface raw | Responses sanitized before they reach the model |

---

## Features

- **Intent compilation** — natural language → structured plan listing the
  services and OAuth scopes required, rendered in the UI *before* execution.
- **Token Vault exchange** — `@auth0/ai-vercel` swaps the Auth0 session for a
  scoped provider token at call time.
- **Step-up authentication** — risky tools return a pending ticket stored in
  SQLite; the UI asks the user to approve; the backend consumes the ticket once.
- **Prompt-injection hardening** — provider responses are sanitized (LLM control
  tokens stripped) before being fed back to the model.
- **Session-gated API** — every route validates the Auth0 session (or demo mode)
  so the server's LLM key cannot be used by anonymous callers.
- **Demo mode** — run the full UI and chat loop with only an LLM key, no Auth0
  tenant required.
- **Audit trail** — intent lifecycle and approvals are recorded in
  `data/intent-agent.db`.

---

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16.5 (App Router, Turbopack builds) |
| UI | React 19, Tailwind CSS 4 |
| Auth | `@auth0/nextjs-auth0` v4, `@auth0/ai-vercel` v5 (Token Vault) |
| AI | Vercel AI SDK 6, `@ai-sdk/groq`, `@ai-sdk/openai` |
| Persistence | SQLite via `better-sqlite3` |
| Language | TypeScript 5.9 (strict), ESLint 9 flat config |

---

## Quick start

```bash
git clone https://github.com/alizafarbati/intent-agent.git
cd intent-agent
npm ci

cp .env.example .env.local        # Windows: copy .env.example .env.local
# DEMO_MODE=true + GROQ_API_KEY is enough to boot the UI

npm run dev                       # -> http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

> The build runs type-checking. In demo mode the build succeeds with placeholder
> Auth0 values; production mode needs a real tenant (see below).

---

## Environment variables

Copy `.env.example` to `.env.local`. In demo mode only the first two rows matter.

| Variable | Required | Purpose |
|---|:--:|---|
| `DEMO_MODE` | yes | `true` bypasses Auth0 and returns canned connection statuses |
| `GROQ_API_KEY` | yes | LLM inference for the chat and intent compiler |
| `AUTH0_DOMAIN` | prod | Tenant domain, e.g. `tenant.eu.auth0.com` |
| `AUTH0_CLIENT_ID` | prod | Regular web app client ID |
| `AUTH0_CLIENT_SECRET` | prod | Regular web app client secret |
| `AUTH0_SECRET` | prod | 32-byte hex used to encrypt the session cookie |
| `AUTH0_AUDIENCE` | prod | API identifier for the custom API |
| `AUTH0_CUSTOM_API_CLIENT_ID` | prod | M2M client used for token exchange |
| `AUTH0_CUSTOM_API_CLIENT_SECRET` | prod | M2M secret |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REFRESH_TOKEN` | no | Live Gmail/Calendar tools |
| `GITHUB_TOKEN` | no | Live GitHub tools |
| `SLACK_BOT_TOKEN` | no | Live Slack tools |
| `APP_BASE_URL` | no | Absolute base URL used in redirects (`http://localhost:3000`) |

Generate `AUTH0_SECRET` with `openssl rand -hex 32`.

---

## Scripts

| Script | Description |
|---|---|
| `npm run dev` | Next.js dev server |
| `npm run build` | Production build (Turbopack + type-check + lint) |
| `npm start` | Serve the production build |
| `npm run lint` | ESLint 9 flat config over the repo |
| `npm run typecheck` | `tsc --noEmit` |

---

## Project layout

```
intent-agent/
├── src/
│   ├── proxy.ts                  # Edge middleware: Auth0 session + security headers
│   ├── app/
│   │   ├── page.tsx              # Chat surface
│   │   ├── dashboard/            # Connections + service health
│   │   ├── history/              # Audit log of intents and approvals
│   │   ├── patterns/             # Aggregated intent patterns
│   │   ├── settings/
│   │   └── api/
│   │       ├── chat/             # Streaming LLM loop + tool calls
│   │       ├── intent/           # Compile a prompt into a scoped plan
│   │       ├── step-up/          # Create / consume approval tickets
│   │       ├── connections/      # Token Vault connection status
│   │       ├── audit/  export/   # Audit trail, JSON export
│   │       ├── debug/            # Session-gated readiness probe
│   │       └── auth/[auth0]/     # Auth0 v4 mount point
│   └── lib/
│       ├── auth0/                # client.ts, ai.ts, token-vault.ts
│       ├── db/                   # database.ts + intents/preferences/stepups/audit
│       ├── intent/               # compiler.ts, types.ts
│       ├── security/             # validation.ts (origin, rate limit, headers, sanitizing)
│       ├── components/           # ChatWindow, IntentPanel, StepUpAuthModal, ...
│       └── hooks/
├── data/                         # SQLite database (gitignored)
├── .env.example
└── next.config.js
```

---

## How a request flows

```
prompt ──► /api/intent ──► compiler.ts          (services + scopes + risk)
                              │
                              ▼
                        IntentPanel (user reviews)
                              │
                              ▼
prompt ──► /api/chat ──► AI SDK stream ──► tool call
                              │                │
                              │                ├─ safe?     ──► token-vault.ts ──► provider
                              │                └─ risky?    ──► step-up ticket
                              │                                      │
                              ▼                                      ▼
                        audit logger  ◄───── user approves ── StepUpAuthModal
```

---

## Security notes

- **No provider secret in the agent's context.** Tokens are fetched per tool call
  from Token Vault and used immediately.
- **Origin + rate-limit checks** on every API route (`lib/security/validation.ts`),
  plus `Content-Security-Policy`, `X-Frame-Options: DENY`, HSTS, and
  `Referrer-Policy` set in `src/proxy.ts`.
- **Response sanitization** strips control-token sequences from external data to
  blunt indirect prompt injection.
- **One-shot tickets.** Step-up rows are consumed on approval, so replaying the
  request does not re-approve it.
- **Demo mode is explicit.** It is opt-in via `DEMO_MODE=true` and never falls
  back silently when Auth0 config is missing.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Redirected to `/auth/login` in a loop | `APP_BASE_URL` / Auth0 callback URLs do not match the origin you are browsing |
| `AUTH0_SECRET` error on boot | Value is shorter than 32 bytes — regenerate with `openssl rand -hex 32` |
| Chat replies "not configured" | `GROQ_API_KEY` missing; the intent panel still compiles locally |
| `better-sqlite3` fails to load | Reinstall on the target platform (`npm rebuild better-sqlite3`); it is a native module |
| `data/` missing | Created on first write; ensure the process can write to the project directory |
| Step-up modal never appears | The tool was classified as non-destructive — check `lib/intent/compiler.ts` risk mapping |

---

## License

MIT — see [LICENSE](LICENSE). Security reports: [SECURITY.md](SECURITY.md).
