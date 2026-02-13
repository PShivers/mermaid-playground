# Mermaid Repository Reference

This document is a comprehensive reference for the [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) codebase. Use it as project context when working with Claude on contributions, bug fixes, or features.

---

## Project Overview

Mermaid is an open-source (MIT) JavaScript library that generates diagrams and charts from Markdown-inspired text definitions. It supports 25+ diagram types and is widely used in GitHub Markdown, documentation tools, and web applications.

- **Repository:** https://github.com/mermaid-js/mermaid
- **Live Editor:** https://mermaid.live/
- **Documentation:** https://mermaid.js.org/
- **Monorepo root version:** 10.2.4
- **Core `mermaid` package version:** 11.12.1

---

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | TypeScript (strict mode) | ~5.7.3 |
| Runtime | Node.js | 22.14.0 (`.node-version`) |
| Package Manager | pnpm (workspaces) | 10.4.1 |
| Bundler | esbuild (primary), Vite (dev server) | 0.25.12+, 7.0.8+ |
| Unit Testing | Vitest + jsdom | 3.2.4+ |
| E2E Testing | Cypress | 14.5.4+ |
| Visual Regression | Argos CI, Applitools Eyes, cypress-image-snapshot | — |
| Linting | ESLint v9, typescript-eslint | 9.26.0+ |
| Formatting | Prettier | 3.6.2+ |
| Spell Check | CSpell | 9.3.2+ |
| Git Hooks | Husky + lint-staged | 9.1.7+ / 16.1.6+ |
| Docs Engine | VitePress + TypeDoc | 1.6.4+ |
| Versioning | Changesets | 2.29.8+ |
| CI/CD | GitHub Actions (18 workflows) | — |

### Key Runtime Dependencies (mermaid package)

- **d3** (v7) — SVG rendering and data visualization
- **dagre-d3-es** (v7) — directed graph layout (Dagre algorithm)
- **cytoscape** + fcose/cose-bilkent — graph analysis and force-directed layout
- **dompurify** — HTML/SVG sanitization (security-critical)
- **roughjs** — hand-drawn/sketchy rendering style (has a patched dependency — see `patches/roughjs.patch`)
- **khroma** — color manipulation for theming
- **dayjs** — date/time handling (Gantt charts)
- **marked** — Markdown parsing
- **katex** — math/LaTeX rendering
- **stylis** — CSS preprocessing for diagram styles
- **@mermaid-js/parser** (Langium-based) — modern parser for newer diagram types

---

## Monorepo Structure

### Workspace Configuration (`pnpm-workspace.yaml`)

```yaml
packages:
  - 'packages/*'
  - 'packages/mermaid/src/docs'
  - 'packages/mermaid/src/vitepress'
  - 'tests/*'
```

### Packages

| Package | npm Name | Purpose |
|---------|----------|---------|
| `packages/mermaid` | `mermaid` | Core library — all diagram types, rendering, config |
| `packages/parser` | `@mermaid-js/parser` | Langium-based parser for modern diagram syntax |
| `packages/mermaid-layout-elk` | `mermaid-layout-elk` | ELK layout engine plugin |
| `packages/mermaid-layout-tidy-tree` | `mermaid-layout-tidy-tree` | Tidy tree layout algorithm plugin |
| `packages/mermaid-zenuml` | `mermaid-zenuml` | ZenUML sequence diagram plugin |
| `packages/mermaid-example-diagram` | — | Template/example for creating new diagram types |
| `packages/examples` | — | Usage examples |
| `packages/tiny` | — | Minimal mermaid bundle |
| `packages/mermaid/src/docs` | `@mermaid-js/docs` | Documentation content |
| `packages/mermaid/src/vitepress` | — | VitePress docs site |
| `tests/webpack` | `@mermaid-js/webpack-test` | Webpack integration tests |

### Key Top-Level Directories

```
.esbuild/        — esbuild build scripts and dev server
.vite/           — Vite dev server and plugins
.build/          — Build utilities (type generation, etc.)
.github/         — GitHub Actions workflows, PR templates, labeler config
.changeset/      — Changeset config and pending changesets
.husky/          — Git hook scripts
.cspell/         — CSpell dictionaries and config
patches/         — Patched dependencies (roughjs)
scripts/         — Build/CI utility scripts
cypress/         — E2E test specs and fixtures
```

---

## Development Commands

### Building

```bash
pnpm build              # Full build (esbuild + types)
pnpm build:esbuild      # esbuild bundle only
pnpm build:types        # TypeScript declarations only
pnpm build:mermaid      # Build only the mermaid package
pnpm build:viz          # Build with bundle size visualizer
pnpm build:types:watch  # Watch mode for type declarations
```

### Build Output Formats

The build produces multiple formats in `packages/mermaid/dist/`:

- `mermaid.core.mjs` — ESM core (default export)
- `mermaid.mjs` — Full ESM with all features
- `mermaid.min.mjs` — Minified ESM
- `mermaid.js` — IIFE (browser `<script>` tag)
- `mermaid.min.js` — Minified IIFE
- `mermaid.tiny.min.js` — Minimal IIFE (excludes large features)

### Development Servers

```bash
pnpm dev           # esbuild dev server (port 9000)
pnpm dev:vite      # Vite-based dev server (alternative)
pnpm dev:coverage  # Vite dev server with Istanbul coverage instrumentation
```

### Testing

```bash
pnpm test              # Lint + unit tests (vitest run)
pnpm ci                # Unit tests only (vitest run, no lint)
pnpm test:watch        # Vitest in watch mode
pnpm test:coverage     # Unit tests with coverage report

pnpm e2e               # Full E2E suite (starts dev server + Cypress)
pnpm e2e:coverage      # E2E with coverage collection
pnpm cypress           # Cypress run (requires dev server already running)
pnpm cypress:open      # Cypress interactive UI

pnpm coverage          # Merge unit + E2E coverage reports
```

### Linting & Formatting

```bash
pnpm lint          # ESLint + Prettier check + Jison lint
pnpm lint:fix      # Auto-fix ESLint + Prettier issues
pnpm lint:jison    # Lint Jison grammar files only
```

### Documentation

```bash
pnpm docs:dev          # Live dev server for docs
pnpm docs:build        # Build static docs site
pnpm docs:serve        # Serve built docs locally
pnpm docs:verify       # Verify docs build integrity
```

### Release & Versioning

```bash
pnpm changeset:version    # Bump versions from pending changesets
pnpm changeset:publish    # Publish packages to npm
pnpm copy-readme          # Sync root README to packages
```

### Docker Development

```bash
./run pnpm install     # Install deps inside container
./run pnpm test        # Run tests inside container
./run pnpm dev         # Dev server inside container
```

The `Dockerfile` uses `node:22.12.0-alpine3.19` with `NODE_OPTIONS=--max_old_space_size=8192`. Ports exposed: 9000 (dev), 3333 (docs).

---

## Architecture

### Rendering Pipeline

Every diagram follows this pipeline:

```
Text Definition → Parser → Diagram DB → Layout Engine → Renderer → SVG Output
```

1. **Parser** — Tokenizes and parses the text syntax into an AST. Two parser systems:
   - **Jison** (`.jison` files) — LALR parser generator; used by most existing diagrams
   - **Langium** (`@mermaid-js/parser`) — modern language engineering framework; used for newer diagrams
2. **Diagram DB** — Stateful store that accumulates parsed data (nodes, edges, labels, etc.)
3. **Layout Engine** — Positions nodes and edges. Options: dagre (default), ELK, cytoscape (fcose/cose-bilkent), tidy-tree
4. **Renderer** — Generates SVG using d3. Sanitized via dompurify before insertion into the DOM
5. **Styles** — Theme-aware CSS generation per diagram type via stylis

### Diagram Registration

Each diagram type exports a `diagram` object conforming to this interface:

```typescript
// Example: packages/mermaid/src/diagrams/flowchart/flowDiagram.ts
export const diagram = {
  parser: flowParser,       // Jison or Langium parser
  get db() {
    return new FlowDB();    // Fresh DB instance per render
  },
  renderer,                 // SVG rendering logic
  styles: flowStyles,       // Theme-aware CSS generator
  init: (cnf: MermaidConfig) => { /* optional init logic */ },
};
```

Diagrams are detected via **detector** functions (e.g., `flowDetector.ts`) that match the opening keyword of a definition.

### Standard Diagram File Structure

Each diagram type under `packages/mermaid/src/diagrams/<type>/` follows this pattern:

```
<type>/
├── <type>Db.ts              — Diagram state/data store
├── <type>Db.spec.ts         — Unit tests for DB
├── <type>Detector.ts        — Detects if text matches this diagram type
├── <type>Diagram.ts         — Diagram registration (exports `diagram` object)
├── <type>Renderer*.ts       — SVG rendering logic
├── styles.ts                — Theme/CSS generation
├── types.ts                 — TypeScript type definitions
├── parser/                  — Jison grammar files or Langium integration
│   └── <type>.jison         — Jison grammar (if applicable)
└── <type>Shapes.js          — Shape rendering helpers (if applicable)
```

### Supported Diagram Types (25+)

**Flow & Structure:** flowchart, block, architecture, class, er (entity-relationship), requirement, c4 (C4 architecture)

**Sequences & Timelines:** sequence, gantt, timeline, user-journey, git (git graph)

**Hierarchical:** mindmap, treemap

**Data Visualization:** pie, xychart, quadrant-chart, sankey, radar, packet

**Other:** kanban, state, info, error

---

## Testing Patterns

### Unit Tests (Vitest)

- **Config:** Defined in root `vite.config.ts` with `vitest.workspace.js`
- **Environment:** jsdom (browser-like DOM)
- **Globals:** `vitest/globals` — `describe`, `it`, `expect` available without imports
- **Coverage:** `@vitest/coverage-v8` → reports: text, json, html, lcov
- **Include source:** `packages/*/src/**/*.{js,ts}`
- **Convention:** Test files named `*.spec.ts` or `*.spec.js` co-located with source

### E2E Tests (Cypress)

- **Config file:** `cypress.config.ts`
- **Spec pattern:** `cypress/integration/**/*.{js,ts}`
- **Base URL:** `http://localhost:9000` (configurable via `MERMAID_PORT` env var)
- **Viewport:** 1440 x 1024
- **Visual regression:** Argos CI (primary) or cypress-image-snapshot (fallback)
- **Coverage:** Istanbul instrumentation via `vite-plugin-istanbul`, merged with vitest via NYC
- **Parallel execution:** `cypress-split` for CI parallelism

### Coverage Merging

```bash
pnpm coverage  # Runs: vitest coverage → cypress coverage → merge script
```

Coverage reports go to `coverage/vitest/` and `coverage/cypress/`, then get merged by `scripts/coverage.ts`.

---

## CI/CD Workflows (GitHub Actions)

Key workflows in `.github/workflows/`:

| Workflow | Purpose |
|----------|---------|
| `lint.yml` | ESLint, Prettier, config type verification, circular dependency check, docs verification |
| `e2e.yml` | Cypress E2E on multiple browser/OS combinations |
| `e2e-applitools.yml` | Visual regression with Applitools |
| `build-docs.yml` | Documentation build verification |
| `publish-docs.yml` | Deploy docs to production |
| `release.yml` | Publish releases to npm |
| `release-preview.yml` | Preview release builds |
| `codeql.yml` | CodeQL security analysis |
| `dependency-review.yml` | License and vulnerability review |
| `autofix.yml` | Auto-fix lint issues on PRs |
| `pr-labeler.yml` | Auto-label PRs based on branch prefix |
| `check-readme-in-sync.yml` | Ensure README consistency across packages |

---

## Contributing Conventions

### Branch Naming

```
[feature | bug | chore | docs]/[issue-number]_[short-description]
```

Examples: `feature/2910_new-diagram`, `bug/2911_fix-parser-issue`

### PR Workflow

- All PRs target the `develop` branch
- Branch prefixes auto-apply labels via `.github/pr-labeler.yml`
- CI runs lint, unit tests, and E2E tests on every PR

### Changeset Workflow

When making user-facing changes:

1. Create a changeset: `pnpm changeset` (interactive prompt)
2. A markdown file is added to `.changeset/` describing the change
3. Maintainers run `pnpm changeset:version` to bump versions and update `CHANGELOG.md`
4. Release via `pnpm changeset:publish`

**Changeset config** (`.changeset/config.json`):

- Base branch: `master`
- Access: `public`
- Ignored packages: `@mermaid-js/docs`, `@mermaid-js/webpack-test`, `@mermaid-js/mermaid-example-diagram`

### Code Style

| Rule | Setting |
|------|---------|
| Print width | 100 |
| Quotes | Single quotes |
| Tabs | Spaces (2-wide) |
| Trailing commas | ES5 style |
| End of line | Auto |
| Semicolons | Yes (default) |

Enforced via Prettier (`.prettierrc.json`) and ESLint. Pre-commit hooks run `lint-staged` via Husky.

### TypeScript Conventions

- **Target:** ES2018
- **Module:** nodenext (ESM)
- **Lib:** DOM, ES2022
- **Strict mode:** enabled
- **Type-only imports:** preferred for type-only usage
- **All source is ESM** (`"type": "module"` in package.json)

---

## Key Configuration Files

| File | Purpose |
| ------ | --------- |
| `package.json` | Monorepo root — scripts, devDependencies, pnpm config |
| `pnpm-workspace.yaml` | Workspace package locations |
| `tsconfig.json` | Root TypeScript config (strict, ES2018 target, nodenext modules) |
| `.prettierrc.json` | Prettier formatting rules |
| `eslint.config.ts` | ESLint v9 flat config |
| `vite.config.ts` | Vite + Vitest configuration |
| `vitest.workspace.js` | Vitest workspace (multi-package) |
| `cypress.config.ts` | Cypress E2E configuration |
| `.changeset/config.json` | Changeset versioning config |
| `.lintstagedrc.mjs` | lint-staged rules for pre-commit |
| `.husky/pre-commit` | Husky pre-commit hook |
| `.cspell/cspell.json` | Spell check dictionaries and config |
| `.node-version` | Required Node.js version (22.14.0) |
| `Dockerfile` | Docker dev environment |
| `renovate.json` | Renovate bot auto-dependency updates |
| `.editorconfig` | Editor indentation/encoding settings |

---

## Common Patterns & Gotchas

1. **Patched dependency:** `roughjs` has a local patch (`patches/roughjs.patch`). If updating roughjs, verify the patch still applies.

2. **NODE_OPTIONS:** Docker and some CI steps use `--max_old_space_size=8192` due to the large build.

3. **pnpm onlyBuiltDependencies:** Only `canvas`, `cypress`, and `esbuild` are allowed to run build scripts. Other native deps (sharp, vue-demi) are ignored.

4. **Jison parser linting:** `.jison` files have their own lint step (`pnpm lint:jison`). Jison parsers don't support TypeScript types natively — you'll see `// @ts-ignore` comments.

5. **Circular dependency detection:** Run `npx madge --circular ./src` inside the mermaid package to check for cycles.

6. **Diagram DB fresh instances:** Diagram DBs use `get db()` (getter) to return fresh instances per render, preventing state leakage between diagrams.

7. **Two parser systems coexist:** Legacy diagrams use Jison; newer ones use `@mermaid-js/parser` (Langium). New diagram types should prefer Langium.

8. **Security-critical path:** All rendered SVG passes through `dompurify` sanitization. Never bypass this when modifying rendering code.

9. **E2E port:** Cypress uses `MERMAID_PORT` env var (default 9000). Set via `.env` file loaded by `dotenv-cli`.

10. **Frozen lockfile in CI:** `pnpm install --frozen-lockfile` is enforced in CI. Always commit `pnpm-lock.yaml` changes.
