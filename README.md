## Hi 👋

**Solution architect and full-stack developer from Tashkent.**
I connect systems that were never designed to talk to each other: CRMs and websites, IP cameras and intercoms, LLMs and business processes. Writing code since I was 12.

### What I build

- **Integrations:** webhooks, one database shared by a CRM and a website, idempotent event processing, signed payloads.
- **Cameras and devices:** IP cameras and intercoms connected to web and mobile apps.
- **AI integrations:** LLMs embedded in business workflows.
- **Cross-platform apps:** web, Android, iOS and desktop.

### Featured projects

| Project | What it shows |
|---|---|
| **[Catalog-Project](https://github.com/Alex1Senpai/Catalog-Project)** | Offline-first product catalogue for a CCTV dealer's sales agents. A Windows admin app runs an embedded FastAPI server. An Android app syncs the SQLite database by hash, then works without a network: login, catalogue, and Excel estimates. *Python · FastAPI · SQLite · Flet* |
| **[typeform-amocrm-bridge](https://github.com/Alex1Senpai/typeform-amocrm-bridge)** | Webhook bridge from Typeform to amoCRM, extracted from a client project. HMAC signature check, idempotent processing so a retried webhook never creates a second lead, OAuth token refresh, config-driven field mapping. *TypeScript · Node.js · PostgreSQL · Docker* |
| **[microcore](https://github.com/Alex1Senpai/microcore)** | Micro-kernel plugin platform. Each plugin runs in its own OS process and talks to the kernel over Redis RPC. Manifests are read via AST without executing plugin code, and a heartbeat watchdog monitors the plugins. *Python · Redis · SQLAlchemy · Docker* |

Each repository has a README with an architecture diagram, the design decisions, known limitations and tests that run without external services.

### Stack

<img src="https://skillicons.dev/icons?i=py,ts,js,nodejs,fastapi,postgres,sqlite,redis,docker,git,php,wordpress&perline=12" alt="Python, TypeScript, JavaScript, Node.js, FastAPI, PostgreSQL, SQLite, Redis, Docker, Git, PHP, WordPress" />
