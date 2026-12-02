## Hi 👋

**Solution architect and full-stack developer from Tashkent.**
I connect systems that were never designed to talk to each other: CRMs and websites, IP cameras and intercoms, LLMs and business processes. Writing code since I was 12.

### What I build

- **Integrations:** webhooks, one database shared by a CRM and a website, idempotent event processing, signed payloads.
- **Cameras and devices:** IP telephony (Grandstream PBX), IP cameras and intercoms, connected to CRMs and to web and mobile apps.
- **AI integrations:** LLMs embedded in business workflows.
- **Cross-platform apps:** web, Android, iOS and desktop.

### Featured projects

| Project | What it shows |
|---|---|
| **[Catalog-Project](https://github.com/Alex1Senpai/Catalog-Project)** | Offline-first product catalogue for a CCTV dealer's sales agents. A Windows admin app runs an embedded FastAPI server. An Android app syncs the SQLite database by hash, then works without a network: login, catalogue, and Excel estimates. *Python · FastAPI · SQLite · Flet* |
| **[telegram_admisssions](https://github.com/thebekhruz/telegram_admisssions)** | Telegram admissions bot for a private school; I wrote all the code. It speaks four languages, qualifies leads and books campus tours with reminders. It syncs contacts, leads, tasks and notes to Kommo, and managers can reply to parents from a CRM note. *Python · Kommo/amoCRM API · Telegram Bot API* |
| **[typeform-amocrm-bridge](https://github.com/Alex1Senpai/typeform-amocrm-bridge)** | Webhook bridge from Typeform to amoCRM, extracted from a client project. HMAC signature check, idempotent processing so a retried webhook never creates a second lead, OAuth token refresh, config-driven field mapping. *TypeScript · Node.js · PostgreSQL · Docker* |
| **[microcore](https://github.com/Alex1Senpai/microcore)** | Micro-kernel plugin platform. Each plugin runs in its own OS process and talks to the kernel over Redis RPC. Manifests are read via AST without executing plugin code, and a heartbeat watchdog monitors the plugins. *Python · Redis · SQLAlchemy · Docker* |

Each of my own repositories has a README with an architecture diagram, the design decisions, known limitations and tests that run without external services.

### Client work (private repositories, can be shown on request)

- **IP telephony ↔ CRM integration.**
  - Middleware that connects two Grandstream UCM6304 PBXs with amoCRM.
  - PBX call webhooks are turned into amoCRM calls, with contact and lead resolution by phone number and call recordings attached.
  - Live call events reach an amoCRM widget over an authenticated WebSocket.
  - Self-hosted on the client's server behind Cloudflare Tunnel, with Postgres, Redis, backups and runbooks. *TypeScript · Fastify · Redis · PostgreSQL · Docker*

- **Mobile app with phone-number login.**
  - Flutter client and a Dart backend on Serverpod.
  - SMS one-time codes through Eskiz, with hashed single-use storage, rate limiting and a brute-force guard.
  - Session tokens with an audit log, and biometric re-login.
  - CI/CD, an ERD of the schema, and tests. *Flutter · Dart · Serverpod · PostgreSQL*
- **Admissions analytics inside amoCRM.**
  - Eight dashboard widgets rendered on the amoCRM desktop.
  - Stale-while-revalidate caching, so a slow or rate-limited CRM API never blanks a widget.
  - OAuth token self-refresh shared with the website, with race-safe rotation.
  - A security pass covering TLS verification, constant-time token checks, CSP and `Retry-After` handling.
  - 73 tests. *TypeScript · Express · Postgres (Neon) · Vercel*
- **Restaurant website with an admin panel.**
  - CMS for the menu and gallery, with soft-deletable default content and discount pricing.
  - Multilingual UI.
  - A server-side booking proxy that keeps the booking API token out of the browser. *TypeScript · React*

### Stack

<img src="https://skillicons.dev/icons?i=py,ts,js,nodejs,fastapi,postgres,sqlite,redis,docker,git,php,wordpress&perline=12" alt="Python, TypeScript, JavaScript, Node.js, FastAPI, PostgreSQL, SQLite, Redis, Docker, Git, PHP, WordPress" />
