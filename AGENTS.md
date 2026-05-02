---
description: Vite 8 + React 19 project conventions
globs: **/*.{ts,tsx,css,html}
---

# Vite 8 + React 19 Project

## Toolchain

- Package manager: Bun (`bun install`, `bun run <script>`)
- Build: Vite 8 with `@vitejs/plugin-react`
- Lint: Oxlint (type-aware) — NOT ESLint
- Format: Oxfmt — NOT Prettier
- Language: TypeScript 6, target ES2023, erasable syntax only

## Code Style (enforced by Oxfmt)

- No semicolons
- Single quotes
- Print width: 120
- Imports auto-sorted
- Bracket same line (JSX)

## Lint Rules (enforced by Oxlint)

- Plugins: typescript, unicorn, oxc
- Category `correctness` = error
- Type-aware + type-check enabled
- No unused locals / parameters (via tsconfig)

## Development Workflow

1. `bun install` — install dependencies
2. `bun run dev` — start Vite dev server
3. `bun run check` — lint + format (run before commit)
4. `bun run build` — production build (includes lint + format)

## Important Notes

- Do NOT add ESLint or Prettier configs — this project uses Oxlint + Oxfmt exclusively
- Pre-commit hook (Husky + lint-staged) auto-runs `oxlint --fix` and `oxfmt` on staged files
- Use `bun run up:deps` (taze) to check for dependency updates
