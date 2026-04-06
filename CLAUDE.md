# Project Guidelines & Architecture

> [!IMPORTANT]
> Before you start coding, please review the rules and best practices at:
> [.agents/skills/bun-dev/SKILL.md](file:///c:/WorkSpace/GitHub-Projects/bun-example-source/.agents/skills/bun-dev/SKILL.md)

## Project Structure
```text
my-app/
├── root
│   ├── package.json
│   ├── tsconfig.json
│   ├── bunfig.toml
│   └── .env
├── src/
│   ├── index.ts              # Entrypoint: bootstrap, DI container, start server
│   ├── config/               # env.ts, app.ts, database.ts — typed, validated env vars
│   ├── shared/               # types, utils, errors, constants — no domain logic
│   ├── infra/                # db/, cache/, queue/, logger/ — adapters, no business rules
│   ├── routes/               # index.ts — aggregates all module routers
│   └── modules/              # Self-contained vertical slices (one folder per domain)
│       └── users/            # Example domain module
│           ├── users.controller.ts     # HTTP handlers, input validation
│           ├── users.service.ts        # Business logic, orchestration
│           ├── users.repository.ts     # Data access, implements IUserRepo
│           ├── users.types.ts          # Domain types
│           ├── users.schema.ts         # Zod / Valibot schemas
│           ├── users.router.ts         # Route definitions, middleware binding
│           ├── index.ts                # Barrel export — only public API leaves
│           └── __tests__/              # Unit tests co-located with module
└── tests/                    # Integration, e2e, fixtures — cross-module, top level
```

## Layer Definitions
- **modules/`<domain>`/**: Each slice is an independent unit. Processing flow: Controller → Service → Repository.
- **infra/**: Technical adapters (DB, cache, queue), must not contain business rules.
- **shared/**: Global types, utils, errors, no domain logic.
- **config/**: Typed and validated environment variables (using Zod or t3-env).
- **routes/index.ts**: Aggregates routers from all modules and injects them into the app at `src/index.ts`.

## Coding Conventions
### File Naming
Use format: `<domain>.<layer>.ts` (e.g., `users.service.ts`, `orders.controller.ts`). This helps identify the function and layer of the file immediately.

### Public API (Encapsulation)
- Each module must only communicate with the outside through the `index.ts` file (Barrel export).
- Never import directly from the internal files of other modules.

### Business Logic
- Business logic must be concentrated in the **Service** layer.
- **Controller** is only responsible for receiving requests, validating input, and directing responses.
- **Repository** focuses solely on data access.
