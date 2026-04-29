# Coding conventions

This page summarizes the coding standards for the
`collaboration-in-local-communities` monorepo.

The detailed, versioned source of truth is
[`CONVENTIONS.md`](https://github.com/kovacsmate3/collaboration-in-local-communities/blob/development/CONVENTIONS.md).
When the repo file and this wiki page disagree, update this page to match the
repo file.

## Scope

The conventions apply to the single-repository setup:

- `backend/`: ASP.NET Core 10, C#, EF Core, StyleCop, Roslyn analyzers.
- `frontend/`: Next.js 16, React 19, TypeScript, ESLint, Prettier, Tailwind.
- repo root: shared editor, line-ending, hook, and CI configuration.

## Required local setup

Run these commands from the repository root after cloning:

```powershell
npm install
dotnet tool restore
dotnet restore backend
npm --prefix frontend install
```

`npm install` registers the Husky pre-commit hook. The hook runs `lint-staged`
against staged files only.

## Shared rules

- Use LF line endings. Git normalization is configured in `.gitattributes`.
- Use the repo-root `.editorconfig` for whitespace, indentation, naming, and
  C# style rules.
- Keep the monorepo structure intact. Do not split backend and frontend into
  separate repositories.
- Prefer simple, explicit code. Avoid duplication, unnecessary abstractions,
  and cross-layer dependencies.
- Keep CI green before opening or merging a pull request.

## Backend rules

Backend conventions are enforced by:

- `.editorconfig`
- `backend/Directory.Build.props`
- `backend/stylecop.json`
- `dotnet format`
- StyleCop analyzers
- Roslyn analyzers

Key expectations:

- File-scoped namespaces.
- Explicit braces, including single-line `if` blocks.
- Nullable reference types enabled.
- Public/internal/protected types and members use `PascalCase`.
- Interfaces start with `I`.
- Private fields use `_camelCase`.
- Domain code stays independent from infrastructure concerns.
- Generated EF Core migrations are treated as generated code.

Useful commands:

```powershell
dotnet build backend.Tests/backend.Tests.csproj --configuration Release
dotnet test backend.Tests/backend.Tests.csproj --configuration Release
dotnet format backend/backend.csproj --verify-no-changes --no-restore
```

## Frontend rules

Frontend conventions are enforced by:

- `frontend/eslint.config.mjs`
- `frontend/.prettierrc`
- `frontend/tsconfig.json`
- `npm run lint`
- `npm run format:check`
- `npm run typecheck`

Key expectations:

- TypeScript stays strict.
- `any` is not allowed in application code.
- Type-only imports use `import type`.
- `console.log` is not allowed. `console.warn` and `console.error` are allowed.
- Empty JSX elements are self-closing.
- String JSX props do not use unnecessary braces.
- Tailwind classes are formatted through Prettier.
- Generated shadcn/ui components under `frontend/components/ui/**` are treated
  as vendored code.

Useful commands:

```powershell
npm --prefix frontend run lint
npm --prefix frontend run format:check
npm --prefix frontend run typecheck
npm --prefix frontend run build
```

## CI and hooks

Pull requests to `main` or `development` run:

- Backend CI: restore, build, test, and backend format verification.
- Frontend CI: install, lint, format check, typecheck, and production build.

The pre-commit hook is a fast local safety net. CI is the final authority.

## Updating conventions

Change conventions in `CONVENTIONS.md` first, then update this wiki page if the
summary needs to change.
