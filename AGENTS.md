# AGENTS.md — Universal Web Project Rules

Rules for AI agents working in this starter and in projects created from it.

Toolchain: TypeScript, CSS Modules, PostCSS, Biome (lint only), dprint (all formatting), Stylelint, Vitest, husky + lint-staged, pnpm. The config files are the source of truth for formatting, lint, and compiler rules; this file covers what they cannot express.

## Commands

```bash
pnpm install          # dependencies and Git hooks
pnpm run verify       # check + build + test; CI runs this plus `pnpm audit`
pnpm run check        # format check + JS/TS lint + CSS lint + typecheck
pnpm run fmt          # format all files
pnpm run lint:fix     # apply safe Biome fixes
pnpm run test:watch   # tests in watch mode
```

## Operational Safety

- Treat existing uncommitted changes as user-owned and keep unrelated files untouched.
- Do not commit, push, merge, deploy, publish packages, or change production infrastructure without explicit authorization.
- Do not run destructive Git, database, filesystem, or cloud operations without resolving exact targets and obtaining explicit authorization.
- Database and persistent-data changes require a rollback plan, backups where applicable, and migration tests.
- Do not weaken tests, lint rules, branch protection, or security checks to make validation pass.
- After changes, run `pnpm run verify`; report any skipped or environment-blocked validation plainly.
- Keep `examples/minimal/` buildable and tested until a framework project replaces it with equivalent coverage.
- Keep secrets out of prompts, logs, fixtures, screenshots, telemetry, and committed environment files.

## New Project Setup

When bootstrapping a project from this template, follow `README.md` § "New Project Setup" once, in order. This template has no runtime dependencies by design; the framework is added there.

If `pnpm run check` fails after installing a framework, fix the errors instead of suppressing rules.

### Framework-Specific Overrides

Set these in `tsconfig.json`, which extends `tsconfig.base.json`:

| Framework | Override | `include` |
|---|---|---|
| Next.js | Use the TypeScript configuration Next.js generates | `["app", "src", "next-env.d.ts"]` |
| Astro | Extend `astro/tsconfigs/strict`; add `"jsx": "react-jsx"` for React islands | `["src"]` |
| Vite + React | Add `"jsx": "react-jsx"` | `["src"]` |
| Vite + Vue/Svelte | Use the framework's own configuration; add its Stylelint plugin if needed | `["src"]` |
| Remix | Keep `"moduleResolution": "bundler"`; add the Remix types to `types` | `["src"]` |

## Project Structure

```
src/
  components/   # UI components
  hooks/        # custom hooks
  utils/        # utility functions
  types/        # type definitions and enums
  configs/      # config and constants
  styles/       # global CSS, custom properties, resets
  assets/       # images, fonts, icons
public/         # static files served as-is
```

Routing follows the framework: `app/` for Next.js App Router, `src/pages/` with `src/layouts/` for Astro, `app/routes/` for Remix, and an explicit router from `src/main.tsx` for Vite + React.

## Coding Conventions

### TypeScript

- Avoid `any`; prefer `unknown` narrowed with type guards. Biome's `noExplicitAny` is off, so lint will not catch it.
- Handle `null` and `undefined` explicitly instead of using `!`.

### Naming

| Category | Naming | Extension |
|---|---|---|
| Component | `PascalCase` | `.tsx` |
| Hook | `camelCase` with a `use` prefix | `.ts` |
| Utility | `camelCase` | `.ts` |
| Type definitions | `PascalCase` | `.ts` |
| Config / constant | `PascalCase` or `camelCase` | `.ts` |
| Directory | `kebab-case`, nested for complex components (`search/user/`) | — |

- The exported name matches the filename: `SearchUserResultList.tsx` exports `SearchUserResultList`.
- Names are descriptive and complete: `SearchUserResultList`, `verifySearchUserForm`, `userData`, not `List`, `verify`, `data`.

### Import Order

Separate the groups with blank lines. No tool enforces this order.

1. Type imports
2. Framework (React, Vue, Svelte)
3. Third-party libraries
4. Internal modules through path aliases (`@/utils/helper`)
5. Relative imports, styles last

### CSS

- Native CSS with CSS Modules (`*.module.css`) for component scoping. No Sass or Less: use native nesting, custom properties, and `color-mix()`.
- Use custom properties for theming and shared values.
- Browser targets live in `browserslist` in `package.json`. Once every target supports a feature natively, remove it from `features` in `postcss.config.js`.

## Dependencies

- Use pnpm only, never npm or yarn; the version is pinned by `packageManager`.
- Versions are exact, with no `^` or `~` (`saveExact: true`).
- `pnpm-workspace.yaml` holds the security policy. `minimumReleaseAge: 1440` means a version published in the last 24 hours will not install; pick an older one instead of lowering the limit.
- Review updates through Renovate pull requests or an explicit `pnpm up --latest`.

## Testing

- Use Vitest. Jest is acceptable only where an existing Next.js project already uses it.
- Name tests `*.test.ts(x)` or `*.spec.ts(x)`, beside the source or in `__tests__/`.
- Vitest globals are off: import `describe`, `it`, and `expect` from `vitest`.
- The default environment is Node.js. Browser tests need the `jsdom` setup in README step 5.
- Test behavior, not implementation details.

## Git

- Branches: `feat/`, `fix/`, `refactor/`, `docs/`, `chore/` plus a short description.
- Commits and PR titles use [Conventional Commits](https://www.conventionalcommits.org/): `feat(auth): add OAuth2 login flow`.
- Keep each PR to one concern and say what changed and why.

## Environment Variables

- Every `.env*` file is gitignored except `.env.example`, which documents required names with non-secret examples. Local values go in `.env.local`.
- Client-exposed prefixes: `NEXT_PUBLIC_` (Next.js), `VITE_` (Vite), `PUBLIC_` (Astro). In Remix, expose values through a loader.
- Validate required variables at build or startup, for example with `zod` or `@t3-oss/env-core`.
