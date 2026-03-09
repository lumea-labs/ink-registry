---
name: typescript-best-practices
description: TypeScript coding standards for SaaS projects — strict types, error handling, and project conventions
---

# TypeScript Best Practices

## Type Safety
- Enable `strict: true` in tsconfig.json — no exceptions
- Never use `any` — use `unknown` and narrow with type guards
- Define explicit return types on exported functions
- Use discriminated unions over optional fields when modeling state

## Error Handling
- Use custom error classes extending `Error` with meaningful names
- Always catch errors at API boundaries — never let unhandled rejections escape
- Return typed error responses: `{ ok: false, error: string, code: string }`
- Log errors with context (request ID, user ID, operation name)

## Code Organization
- One exported class/function per file for major abstractions
- Co-locate tests next to source: `foo.ts` → `foo.test.ts`
- Use barrel exports (`index.ts`) sparingly — only at package boundaries
- Prefer named exports over default exports

## Async Patterns
- Use `async/await` — never raw Promises with `.then()` chains
- Always handle Promise rejections — use try/catch in async functions
- Use `Promise.all()` for independent concurrent operations
- Add timeouts to all external calls (fetch, DB queries, etc.)
