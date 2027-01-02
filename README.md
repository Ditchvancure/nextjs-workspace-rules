# Nextjs Workspace Rules

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Ditchvancure%2Fnextjs-workspace-rules-0A66C2?logo=github)](https://skills.sh/Ditchvancure/nextjs-workspace-rules)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Ditchvancure/nextjs-workspace-rules)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Ditchvancure/nextjs-workspace-rules)

Production-ready AI coding agent skills for **Nextjs Workspace Rules** (`nextjs`, `react`, `typescript`, `trpc-nextjs`, `vercel`, `shadcn-kit`, `javascript`, `playwright`, `css`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add Ditchvancure/nextjs-workspace-rules@nextjs -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add Ditchvancure/nextjs-workspace-rules -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json
npx -y skills add Ditchvancure/nextjs-workspace-rules --skill nextjs --skill react -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json
```

## Included Skills (9)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`nextjs`](./skills/nextjs/SKILL.md)** | Frontend Frameworks | [`check-nextjs.mjs`](./skills/nextjs/scripts/check-nextjs.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@nextjs -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json` | Production Next.js App Router engineering covering awaited `params`/`searchParams`, parallel server data fetching, ... |
| 2 | **[`react`](./skills/react/SKILL.md)** | Frontend Frameworks | [`check-react.mjs`](./skills/react/scripts/check-react.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@react -y && node .agents/skills/react/scripts/check-react.mjs --json` | Production React 19 component engineering using concurrent transitions, deferred filter values, discriminated reduc... |
| 3 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@typescript -y && node .agents/skills/typescript/scripts/check-typescript.mjs --json` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |
| 4 | **[`trpc-nextjs`](./skills/trpc-nextjs/SKILL.md)** | Fullstack Typescript Web | [`check-trpc-nextjs.mjs`](./skills/trpc-nextjs/scripts/check-trpc-nextjs.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@trpc-nextjs -y && node .agents/skills/trpc-nextjs/scripts/check-trpc-nextjs.mjs --json` | Production end-to-end type-safe API architecture with tRPC v11 and Next.js App Router covering per-request context ... |
| 5 | **[`vercel`](./skills/vercel/SKILL.md)** | Frontend Hosting & Platforms | [`check-vercel.mjs`](./skills/vercel/scripts/check-vercel.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@vercel -y && node .agents/skills/vercel/scripts/check-vercel.mjs --json` | Production Vercel deployment architecture covering `@vercel/functions` background `waitUntil` tasks, explicit `Verc... |
| 6 | **[`shadcn-kit`](./skills/shadcn-kit/SKILL.md)** | Design Systems & Accessible UI | [`check-shadcn-kit.mjs`](./skills/shadcn-kit/scripts/check-shadcn-kit.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@shadcn-kit -y && node .agents/skills/shadcn-kit/scripts/check-shadcn-kit.mjs --json` | Production shadcn/ui design-system kit composing Radix UI accessibility primitives, typed `cva` variant matrices, c... |
| 7 | **[`javascript`](./skills/javascript/SKILL.md)** | Core Web Languages | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@javascript -y && node .agents/skills/javascript/scripts/check-javascript.mjs --json` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 8 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@playwright -y && node .agents/skills/playwright/scripts/check-playwright.mjs --json` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 9 | **[`css`](./skills/css/SKILL.md)** | Core Web Languages | [`check-css.mjs`](./skills/css/scripts/check-css.mjs) | `npx -y skills add Ditchvancure/nextjs-workspace-rules@css -y && node .agents/skills/css/scripts/check-css.mjs --json` | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@contai... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/nextjs/scripts/check-nextjs.mjs --json
node skills/nextjs/scripts/check-nextjs.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
