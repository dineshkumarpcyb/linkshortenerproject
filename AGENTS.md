# Agent Instructions for Link Shortener Project

This file provides comprehensive coding standards and project conventions for language models and developers working in this repository. All guidelines are designed to ensure consistency, maintainability, and alignment with the current technology stack.

---

## ⚠️ CRITICAL: Read Documentation Before Coding

**DO NOT generate ANY code without first reading the relevant documentation files in the `/docs` directory.**

Every feature, component, or modification must be preceded by consulting the appropriate `.md` files. This ensures adherence to project standards and prevents inconsistencies. There are no exceptions to this requirement.

## Quick Reference

- **Stack**: Next.js 16.2.6 (App Router) · React 19.2.4 · TypeScript 5 · Tailwind CSS v4
- **Auth**: Clerk · **Database**: Drizzle ORM
- **Path Alias**: `@/*` configured in `tsconfig.json`
- **Code Style**: TypeScript strict mode, semantic HTML, accessibility-first
- **No External Tests**: Testing framework not currently configured

---

## Documentation Index

**Mandatory reading before generating any code.** These files define all patterns, standards, and conventions for this project:

- **[Authentication](docs/authentication.md)** – Clerk-only auth, protected routes, modals for sign in/up
- **[Component Library](docs/component-library.md)** – shadcn/ui only, no custom components



## For Developers and LLMs

### ✓ Required Steps Before ANY Code Generation

**You MUST complete these steps in order:**

1. **Read [Authentication](docs/authentication.md)** if working with auth, user sessions, or protected routes.
2. **Read [Component Library](docs/component-library.md)** if building UI components.
3. **Review existing patterns** in the codebase that match your use case.

Only after reading all relevant documentation should you proceed with implementation.

**When adding new features:**
- Keep changes minimal and aligned with existing patterns.
- Do not introduce new dependencies without explicit approval.
- Run ESLint and TypeScript compiler to verify code quality.
- Test accessibility with keyboard navigation and screen readers if UI changes are made.

---

## Key Principles

1. **Server-First**: Use server components by default; adopt `use client` only when necessary.
2. **Type Safety**: Strict TypeScript, no `any`, leverage utility types.
3. **Accessibility**: Semantic HTML, keyboard support, ARIA attributes.
4. **Consistency**: Follow existing patterns; avoid ad-hoc solutions.
5. **Maintainability**: Clear naming, minimal comments for obvious code, document non-obvious logic.

---

## Quick Troubleshooting

| Issue | Reference |
|-------|-----------|
| "How do I access user auth?" | [Authentication](docs/authentication.md) |
| "What UI component should I use?" | [Component Library](docs/component-library.md) |

---

## Last Updated
May 2026 · Link Shortener Project
