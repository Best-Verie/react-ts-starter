# 0001: Tooling and project structure

Date: 2026-11-24
Status: Accepted

## Context

This repo is a reusable frontend reference. It has to be easy to run, easy to explain, and able to
grow by feature without being reorganized.

## Decision

- **Vite** for the dev server and build: fast, minimal config.
- **TypeScript strict** with `noUncheckedIndexedAccess`, so indexed access has to handle missing
  values.
- **Zod** validates environment variables at startup. The same library is used for forms.
- **Feature-based folders** (`features/`, `shared/`) instead of type-based ones (`components/`,
  `hooks/`), so code for one domain lives together.
- **Prettier** formats and **ESLint** finds bugs. `eslint-config-prettier` keeps them from
  conflicting.

## Consequences

- Setup fails early and loudly when config is wrong.
- A new domain is a new folder under `features/`.
- Stricter TypeScript means more explicit checks in code.
