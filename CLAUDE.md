Conventions and context for AI coding assistants working in this repo.

## Project

**SpecPlane** — a self-hosted, open-source alternative to SwaggerHub for managing OpenAPI specs across an organization. Engineers upload, version, render, search, and collaborate on API specs through a web UI.

The project ships in milestones (see **Roadmap** below). **M1 is the current target.** Build only for the current milestone unless explicitly asked — later milestones inform architecture but are not implemented ahead of time.

## Stack

- **Backend**: Python 3.12, Django 5.x, Django REST Framework
- **Database**: PostgreSQL 16 — also serves as the full-text search engine (no Elasticsearch / Meilisearch)
- **Frontend**: React + TypeScript (Vite), TanStack Query for server state, React Router
- **Spec rendering**: Redoc (primary)
- **Spec diff**: `oasdiff` invoked via subprocess (OpenAPI-aware diff, not raw JSON diff)
- **OpenAPI schema generation**: `drf-spectacular`
- **Storage model**: DB-primary; optional Git sync deferred but the data model must not preclude it

## Repo layout

```
/
├── backend/                 # Django project
│   ├── apps/
│   │   ├── specs/           # OpenAPI spec storage + versioning
│   │   ├── catalog/         # API metadata (name, owner, tags, lifecycle)
│   │   ├── search/          # Postgres FTS indexing
│   │   └── core/            # shared utilities, base models
│   ├── config/              # settings/, urls.py, wsgi.py
│   └── manage.py
├── frontend/                # React SPA
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── api/             # generated DRF client + hooks
│   │   └── lib/
│   └── package.json
├── docker-compose.yml       # postgres + backend + frontend (dev)
├── CLAUDE.md
└── README.md
```

## Roadmap

Each milestone is a coherent, shippable increment. Don't pull work forward across milestone boundaries without being asked. When a milestone introduces new models or major dependencies, they're noted inline.

### M1 — Core (current target)

*Goal: a usable single-org catalog you can put specs into and read.*

- Create / edit API entries (name, description, owner, tags)
- Upload OpenAPI 3.x specs (YAML or JSON) under an API entry
- **SemVer versioning** — versions immutable once published (`1.0.0`, `1.1.0`, …); one working draft per API until published
- Render specs via Redoc
- **Diff between two versions** of the same API (oasdiff)
- **Search** across APIs and spec content via Postgres FTS
- Django auth (username / password), single org
- *Models:* `Api`, `SpecVersion`

### M2 — Authoring & Quality

*Goal: author specs in-app and keep them clean.*

- Built-in editor: Monaco + live Redoc preview, YAML/JSON aware
- Validation + linting via **Spectral** (bundled default ruleset + per-API custom rules)
- Breaking-change detection on publish — classify oasdiff output (breaking / non-breaking) and warn or block
- Lint/validation status surfaced on each version
- *Models:* `Ruleset`, `ValidationResult`; new dep: Spectral (Node sidecar or CLI subprocess)

### M3 — Collaboration & Governance

*Goal: multiple people work safely on the same APIs.*

- Teams + role-based access (admin / editor / viewer) at API and global scope
- Review / approval flow — a draft must be approved before it can be published
- Inline comments on versions (path/operation-anchored where feasible)
- Audit log of who changed/published what, when
- *Models:* `Team`, `Membership`, `Role`, `Review`, `Comment`, `AuditEntry`

### M4 — Git Sync & Integrations

*Goal: connect SpecPlane to where code and pipelines already live.*

- **Git sync** — import specs from configured repos (GitHub/GitLab) and push published versions back; this is the deferred half of the hybrid storage model
- Webhooks (spec published, validation failed, breaking change detected)
- CI integration — validate specs in pipelines; publish on merge
- Mock servers via **Prism** (spin up a mock from any published version)
- *Models:* `GitRepoLink`, `SyncState`, `WebhookSubscription`

### M5 — Scale & Reach

*Goal: serve many teams, many spec kinds, external consumers.*

- Multi-tenancy — orgs / workspaces (the data model already permits this; this milestone activates it)
- SSO — OIDC / SAML
- Additional spec kinds: AsyncAPI, then GraphQL / gRPC
- Public developer-portal mode (read-only, curated, externally shareable)
- Client SDK / server stub generation (openapi-generator)
- *Models:* `Organization`/`Workspace` scoping across existing entities; `SpecKind` discriminator on `SpecVersion`

## Domain model (M1 baseline)

This is the M1 model. Later milestones extend it (see each milestone's *Models* note). Design choices here should not block those extensions — e.g. keep tenant/org scoping addable without a rewrite.

- **`Api`** — top-level entity: `slug`, `name`, `description`, `owner`, `tags`, `created_at`
- **`SpecVersion`** — belongs to `Api`:
  - `semver` (e.g. `"1.2.0"`)
  - `raw` — the original text, preserved verbatim (YAML or JSON, comments and ordering intact)
  - `content` — parsed JSONB, used for queries / search / diff
  - `status` — `draft` | `published`
  - `created_at`, `created_by`
  - **Immutable once `published`** — enforce at the service layer and DB-level where reasonable
- One `draft` per `Api` at a time; publishing freezes the draft into a SemVer version
- Search vector (`tsvector`, GIN-indexed) built from: API name, description, tags, spec `info.title`, `info.description`, path summaries, operation summaries and descriptions

## Conventions

### Python / Django

- Type hints everywhere; `mypy --strict` clean
- `ruff` for linting and formatting; line length 100
- Apps follow `apps/<name>/`; each app owns its models, serializers, views, urls
- **Business logic lives in `services.py` modules**, not in views or on models (Spring-style service layer)
- DRF `ViewSet` + `Router` for CRUD; explicit `APIView` subclasses for non-CRUD endpoints
- Migrations: one logical change per migration; never edit a committed migration

### TypeScript / React

- Strict TS; no `any`
- Functional components + hooks only
- TanStack Query for all server interactions; no `useEffect`-based fetching
- API client generated from the backend's OpenAPI schema (`drf-spectacular`); regenerate on backend changes
- Co-locate component, styles, and test in the same folder

### Testing

- Backend: `pytest` + `pytest-django`; cover services and API endpoints; ~80% on changed code
- Frontend: Vitest + React Testing Library; Playwright for one happy-path e2e
- Run the relevant test suite before declaring a task done

### Git / commits

- Conventional Commits: `feat:`, `fix:`, `refactor:`, `chore:`, `docs:`, `test:`
- One concern per PR; aim to keep PRs under ~400 lines

## Commands

Local dev:

```bash
docker compose up -d postgres
cd backend && uv sync && uv run python manage.py migrate && uv run python manage.py runserver
cd frontend && pnpm install && pnpm dev
```

Backend:

```bash
uv run pytest
uv run ruff check && uv run ruff format --check && uv run mypy .
uv run python manage.py makemigrations
uv run python manage.py spectacular --file schema.yml   # regenerate OpenAPI
```

Frontend:

```bash
pnpm test
pnpm lint
pnpm typecheck
pnpm generate:api   # regenerate client from backend schema.yml
```

## When in doubt

- Prefer the simplest thing that satisfies the **current milestone**. Don't gold-plate for future milestones.
- If a change touches the domain model, update the "Domain model" section in the same PR.
- If you're about to add a dependency, ask first. The stack above is the stack.
- If a feature belongs to a later milestone, stop and ask before building it.
