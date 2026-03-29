# Agent Guidelines

`mm` — a Node.js/TypeScript CLI for browsing, inspecting, and migrating [Magnolia CMS](https://www.magnolia-cms.com/) nodes via the REST Nodes API.

## Tech Stack

- **Node.js v20+** — runtime; env loaded via `--env-file=.env` (no dotenv library)
- **TypeScript 5 (strict)** — ESM only, `nodenext` module resolution
- **tsx** — dev-only transpiler; never a runtime dependency
- **No test framework** — validate manually against a live Magnolia instance
- **No lint/format tooling** — follow conventions in arch-standards (see below)

## Common Commands

```sh
npm run dev -- <command> [args]   # Run without build (tsx/esm)
npm run build                     # tsc → dist/
npm start -- <command> [args]     # Run built output
npm link                          # Install as global `mm` CLI (requires build)
```

## Pre-Commit Verification

Before every commit, verify the build passes:

```sh
npm run build
```

There are no automated tests. If touching API or migration logic, manually verify against a live instance before committing.

## Code Style & Architecture

@.claude/skills/arch-standards/SKILL.md

## File Organization

```
src/
├── index.ts              # CLI entry — command routing only, no business logic
├── config.ts             # All env vars — single source of truth
├── schema.ts             # Page schema builder (transforms MagnoliaNode → PageSchema)
├── api/
│   ├── client.ts         # Source HTTP fetch wrapper (Basic Auth, error handling)
│   ├── nodes.ts          # Source Magnolia API calls (get, list, schema, components)
│   ├── target-client.ts  # Target HTTP fetch wrapper (.rest-v2 endpoint)
│   └── migrate.ts        # Migration API calls (create page/area/component/contentNode)
└── types/
    ├── magnolia.ts        # MagnoliaNode, NodeProperty, PropertyType
    ├── schema.ts          # PageSchema, AreaSchema, ComponentSchema, ContentNodeSchema
    └── migration.ts       # MigrationConfig (pageTemplate, componentTemplates, targetParentPath)

docs/code-level/
├── architecture.mmd       # Mermaid flowchart — module relationships
└── sequence.mmd           # Mermaid sequence diagram — schema + migrate flows
```

## Workflow — Schema + Migrate

The primary use case: export a page from one Magnolia instance, remap templates, recreate on a target instance.

1. `mm schema /website/my-page` → writes `schema.json`
2. Author `migration.json` mapping source → target templates
3. Set target credentials in `.env`
4. `mm migrate` (or `mm migrate my-schema.json my-migration.json`)

Components not listed in `componentTemplates` are **skipped with a warning** (not an error).

## Environment Variables

Copy `.env.example` → `.env`. Source instance vars are required for all commands; target vars are required only for `migrate`.

```
MAGNOLIA_BASE_URL
MAGNOLIA_USERNAME
MAGNOLIA_PASSWORD
MAGNOLIA_INSTANCE_PATH         # e.g. magnoliaAuthor

MAGNOLIA_TARGET_BASE_URL       # migrate only
MAGNOLIA_TARGET_USERNAME       # migrate only
MAGNOLIA_TARGET_PASSWORD       # migrate only
MAGNOLIA_TARGET_INSTANCE_PATH  # migrate only
```

## Gotchas

- **Two REST API versions**: source uses `.rest/nodes/v1/…`, target uses `.rest-v2/nodes/v1/…`. Keep `client.ts` and `target-client.ts` separate — do not merge them.
- **`--env-file` flag**: env is loaded by the Node.js runtime flag, not at module load time. Config values are available immediately when `config.ts` is imported.
- **stdout vs stderr**: `console.log` → stdout (structured data), `console.error` → stderr (status messages, debug URLs). Do not mix them.
- **`dist/` is gitignored**: always build before testing the global `mm` CLI.
- **Target parent must exist**: `migrate` POSTs to the parent path. If the parent doesn't exist on the target, the migration fails with a 4xx error.

## Further Documentation

- [Architecture diagram](docs/code-level/architecture.mmd)
- [Sequence diagram](docs/code-level/sequence.mmd)
- [README](README.md) — setup, commands, and migration walkthrough
