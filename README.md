# Next.js App Router, React & TypeScript Workspace Engineering Rules

Next.js App Router, React & TypeScript Workspace Engineering Rules — curated by Ditch Vancure (@Ditchvancure) covering nextjs, react, typescript, trpc-nextjs.

- **Repository**: `Ditchvancure/nextjs-workspace-rules`
- **Skills**: 9 domain-native Agent Skills
- **Stacks**: ECMAScript 2025 / Native ESM, `AbortSignal.any`, Async Generators & Structured Cloning (1), Modern CSS / `@layer` Cascade Control, `@container` Queries, OKLCH Tokens & Logical Properties (1), Next.js 15 App Router / Async `params`, Tag Revalidation, `<Suspense>` Streaming & Metadata (1), Playwright Test / Custom Fixtures, Accessible Locators, `page.route` & Trace Diagnostics (1), React 19 / TypeScript, Concurrent Transitions, Reducer State & Abortable Effects (1), TypeScript / Radix UI Primitives, class-variance-authority (cva) & tailwind-merge (1), TypeScript / tRPC v11 + Next.js App Router (`fetchRequestHandler`, Zod & SuperJSON) (1), TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions (1), Vercel Platform / `@vercel/functions`, Fluid Compute, CDN Cache Headers & HMAC Webhooks (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add Ditchvancure/nextjs-workspace-rules
```

List available skills or install specific skills selectively:

```bash
npx skills add Ditchvancure/nextjs-workspace-rules --list
npx skills add Ditchvancure/nextjs-workspace-rules --skill nextjs
npx skills add Ditchvancure/nextjs-workspace-rules --skill nextjs --skill react
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`nextjs`](./skills/nextjs/SKILL.md) | Next.js | Frontend Frameworks | Next.js 15 App Router / Async `params`, Tag Revalidation, `<Suspense>` Streaming & Metadata | [`check-nextjs.mjs`](./skills/nextjs/scripts/check-nextjs.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill nextjs` |
| 2 | [`react`](./skills/react/SKILL.md) | React | Frontend Frameworks | React 19 / TypeScript, Concurrent Transitions, Reducer State & Abortable Effects | [`check-react.mjs`](./skills/react/scripts/check-react.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill react` |
| 3 | [`typescript`](./skills/typescript/SKILL.md) | TypeScript | Core Web Languages | TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill typescript` |
| 4 | [`trpc-nextjs`](./skills/trpc-nextjs/SKILL.md) | tRPC Next.js | Fullstack Typescript Web | TypeScript / tRPC v11 + Next.js App Router (`fetchRequestHandler`, Zod & SuperJSON) | [`check-trpc-nextjs.mjs`](./skills/trpc-nextjs/scripts/check-trpc-nextjs.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill trpc-nextjs` |
| 5 | [`vercel`](./skills/vercel/SKILL.md) | Vercel | Frontend Hosting & Platforms | Vercel Platform / `@vercel/functions`, Fluid Compute, CDN Cache Headers & HMAC Webhooks | [`check-vercel.mjs`](./skills/vercel/scripts/check-vercel.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill vercel` |
| 6 | [`shadcn-kit`](./skills/shadcn-kit/SKILL.md) | shadcn Kit | Design Systems & Accessible UI | TypeScript / Radix UI Primitives, class-variance-authority (cva) & tailwind-merge | [`check-shadcn-kit.mjs`](./skills/shadcn-kit/scripts/check-shadcn-kit.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill shadcn-kit` |
| 7 | [`javascript`](./skills/javascript/SKILL.md) | JavaScript | Core Web Languages | ECMAScript 2025 / Native ESM, `AbortSignal.any`, Async Generators & Structured Cloning | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill javascript` |
| 8 | [`playwright`](./skills/playwright/SKILL.md) | Playwright | Browser E2E & Automation | Playwright Test / Custom Fixtures, Accessible Locators, `page.route` & Trace Diagnostics | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill playwright` |
| 9 | [`css`](./skills/css/SKILL.md) | CSS | Core Web Languages | Modern CSS / `@layer` Cascade Control, `@container` Queries, OKLCH Tokens & Logical Properties | [`check-css.mjs`](./skills/css/scripts/check-css.mjs) | `npx skills add Ditchvancure/nextjs-workspace-rules --skill css` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`nextjs`](./skills/nextjs/SKILL.md) | Production Next.js App Router engineering covering awaited `params`/`searchParams`, parallel server data fetching, tag-based cache revalidation, streaming `<Suspense>` boundaries, and dynamic SEO metadata. | [Architecture](./skills/nextjs/references/architecture-rules.md) · [Checklist](./skills/nextjs/references/verification-checklist.md) |
| [`react`](./skills/react/SKILL.md) | Production React 19 component engineering using concurrent transitions, deferred filter values, discriminated reducer state, abort-safe data effects, ref-as-prop composition, and accessible live regions. | [Architecture](./skills/react/references/architecture-rules.md) · [Checklist](./skills/react/references/verification-checklist.md) |
| [`typescript`](./skills/typescript/SKILL.md) | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`), branded domain IDs, discriminated `Result` types, and exhaustive switches. | [Architecture](./skills/typescript/references/architecture-rules.md) · [Checklist](./skills/typescript/references/verification-checklist.md) |
| [`trpc-nextjs`](./skills/trpc-nextjs/SKILL.md) | Production end-to-end type-safe API architecture with tRPC v11 and Next.js App Router covering per-request context factories, middleware auth/tenant guards, Zod schemas, and server hydration. | [Architecture](./skills/trpc-nextjs/references/architecture-rules.md) · [Checklist](./skills/trpc-nextjs/references/verification-checklist.md) |
| [`vercel`](./skills/vercel/SKILL.md) | Production Vercel deployment architecture covering `@vercel/functions` background `waitUntil` tasks, explicit `Vercel-CDN-Cache-Control` policies, regional function timeouts, and signed webhook handlers. | [Architecture](./skills/vercel/references/architecture-rules.md) · [Checklist](./skills/vercel/references/verification-checklist.md) |
| [`shadcn-kit`](./skills/shadcn-kit/SKILL.md) | Production shadcn/ui design-system kit composing Radix UI accessibility primitives, typed `cva` variant matrices, conflict-free `tailwind-merge` class merging, and semantic CSS custom-property tokens. | [Architecture](./skills/shadcn-kit/references/architecture-rules.md) · [Checklist](./skills/shadcn-kit/references/verification-checklist.md) |
| [`javascript`](./skills/javascript/SKILL.md) | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeouts, immutable `structuredClone` boundaries, and causal error chaining. | [Architecture](./skills/javascript/references/architecture-rules.md) · [Checklist](./skills/javascript/references/verification-checklist.md) |
| [`playwright`](./skills/playwright/SKILL.md) | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, deterministic `page.route` network mocking, web-first assertions, and zero-flake CI traces. | [Architecture](./skills/playwright/references/architecture-rules.md) · [Checklist](./skills/playwright/references/verification-checklist.md) |
| [`css`](./skills/css/SKILL.md) | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@container` responsive components, logical spacing properties, and reduced-motion accessibility guards. | [Architecture](./skills/css/references/architecture-rules.md) · [Checklist](./skills/css/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
nextjs-workspace-rules/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── nextjs/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-nextjs.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/nextjs/scripts/check-nextjs.mjs
node skills/nextjs/scripts/check-nextjs.mjs --json --cwd .
node skills/nextjs/scripts/check-nextjs.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Ditch Vancure. See [LICENSE](./LICENSE).
