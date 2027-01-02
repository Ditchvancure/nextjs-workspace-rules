# Nextjs Shadcn Tailwind Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Ditchvancure%2Fnextjs-shadcn-tailwind-skills-0A66C2?logo=github)](https://skills.sh/Ditchvancure/nextjs-shadcn-tailwind-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Ditchvancure/nextjs-shadcn-tailwind-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Ditchvancure/nextjs-shadcn-tailwind-skills)

Production-ready AI coding agent skills for **Nextjs Shadcn Tailwind Skills** (`nextjs`, `react`, `typescript`, `javascript`, `shadcn`, `tailwind`, `vite`, `vercel`, `playwright`, `css`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@nextjs -y
node .agents/skills/nextjs/scripts/check-nextjs.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills -y
node .agents/skills/nextjs/scripts/check-nextjs.mjs --json
```

## Included Skills (10)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`nextjs`](./skills/nextjs/SKILL.md)** | Frontend Frameworks | [`check-nextjs.mjs`](./skills/nextjs/scripts/check-nextjs.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@nextjs -y` | Production Next.js App Router engineering covering awaited `params`/`searchParams`, parallel server data fetching, ... |
| 2 | **[`react`](./skills/react/SKILL.md)** | Frontend Frameworks | [`check-react.mjs`](./skills/react/scripts/check-react.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@react -y` | Production React 19 component engineering using concurrent transitions, deferred filter values, discriminated reduc... |
| 3 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@typescript -y` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |
| 4 | **[`javascript`](./skills/javascript/SKILL.md)** | Core Web Languages | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@javascript -y` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 5 | **[`shadcn`](./skills/shadcn/SKILL.md)** | Design Systems & Accessible UI | [`check-shadcn.mjs`](./skills/shadcn/scripts/check-shadcn.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@shadcn -y` | Production shadcn/ui design-system kit composing Radix UI accessibility primitives, typed `cva` variant matrices, c... |
| 6 | **[`tailwind`](./skills/tailwind/SKILL.md)** | Core Web Languages | [`check-tailwind.mjs`](./skills/tailwind/scripts/check-tailwind.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@tailwind -y` | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@contai... |
| 7 | **[`vite`](./skills/vite/SKILL.md)** | Core Web Languages | [`check-vite.mjs`](./skills/vite/scripts/check-vite.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@vite -y` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 8 | **[`vercel`](./skills/vercel/SKILL.md)** | Frontend Hosting & Platforms | [`check-vercel.mjs`](./skills/vercel/scripts/check-vercel.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@vercel -y` | Production Vercel deployment architecture covering `@vercel/functions` background `waitUntil` tasks, explicit `Verc... |
| 9 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@playwright -y` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 10 | **[`css`](./skills/css/SKILL.md)** | Core Web Languages | [`check-css.mjs`](./skills/css/scripts/check-css.mjs) | `npx -y skills add Ditchvancure/nextjs-shadcn-tailwind-skills@css -y` | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@contai... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/nextjs/scripts/check-nextjs.mjs --json
node skills/nextjs/scripts/check-nextjs.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
