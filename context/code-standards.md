# Code Standards

## General
- Match PRD directory contract exactly (`architecture-context.md`); new top-level folders need a context amendment first.
- Small functions, pure domain logic separated from I/O; comments explain why, not what. No dead code, no debug prints in commits.
- English identifiers; UI strings only via locale dictionary (ID/EN). Commit messages name the feature (`feat(04): …`).

## TypeScript
- `strict: true`; `any` forbidden in committed code (use `unknown` + Zod parse at boundaries). No `@ts-ignore` without a tracking note.
- Boundary types come from Zod schemas (`z.infer`), never hand-duplicated.
- Prisma types only inside `infrastructure/`; application layer uses domain types from `domain/`.

## Next.js
- Next.js 16: read `node_modules/next/dist/docs/` for changed APIs before using them (see `AGENTS.md`).
- Server Components by default; Client Components only for interactivity (wizard state, toggle simulator, kanban drag, charts).
- Mutations via Server Actions or Route Handlers that call module use-cases and return the error envelope (`error-handling.md`); no Prisma in `src/app/**`.

## Styling
- Tailwind tokens from `ui-context.md` only; shadcn/ui primitives protected (extend via variants/composition in module `presentation/`).
- Money/dates formatted with `Intl.*` + active locale; tabular-nums for figures.

## API Routes
- Route Handlers live in `src/app/api/**` thin: auth/rate-limit/honeypot → Zod parse → module `index.ts` call → envelope.
- Public AI routes (`adaptive-questions`, scope generation): rate limit checked before any provider call.
- Health: `GET /api/health` returns envelope with DB status only — no versions/secrets.

## Data and Storage
- Money `Int` minor units; no float math on money (catalog tenths conversion only at pricing boundary, half-up).
- All storage access via `core/storage` adapter; code never builds filesystem paths from user input (logo uploads: server-generated keys, type/size checks).

## File Organization
```
src/app/            thin routing/composition only
src/core/           db auth ai event-bus storage notifications rate-limit errors
src/modules/<m>/    domain/ application/ infrastructure/ presentation/ index.ts
test/               unit+integration mirroring src/modules; e2e/ for Playwright
prisma/             schema.prisma migrations/ seed.ts
design/             approved prototypes (protected)
```
- One module per feature spec (crossing = split or explicit Depends-On + composition use-case owned by one feature).
