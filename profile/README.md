<div align="center">
  <p>
    <a href="https://create-awesome-node-app.vercel.app/">
      <img
        src="../assets/cna-banner.png"
        alt="Create Node App — Composable Node &amp; TypeScript Scaffolding"
        width="100%"
      />
    </a>
  </p>

  <p>
    <img
      src="../assets/cna-logo-512.png"
      width="112"
      height="112"
      alt="Create Node App composable hexagon emblem"
    />
  </p>

  <h1>Create Awesome Node App</h1>

  <p>
    <strong>One command. Any stack.</strong>
  </p>

  <p>
    Composable Node.js &amp; TypeScript scaffolding — choose a curated template, snap on modular addons, and ship production-ready Web, API, Monorepo, SaaS AI, and Native Desktop applications with built-in <code>AGENTS.md</code> conventions.
  </p>

  <p>
    <a href="https://github.com/Create-Node-App/create-node-app/actions/workflows/mega-linter.yml">
      <img src="https://github.com/Create-Node-App/create-node-app/actions/workflows/mega-linter.yml/badge.svg?branch=main" alt="CLI MegaLinter" />
    </a>
    <a href="https://github.com/Create-Node-App/cna-templates/actions/workflows/ci-integrity.yml">
      <img src="https://github.com/Create-Node-App/cna-templates/actions/workflows/ci-integrity.yml/badge.svg?branch=main" alt="Templates L0 Integrity" />
    </a>
    <a href="https://github.com/Create-Node-App/website/actions/workflows/tests.yml">
      <img src="https://github.com/Create-Node-App/website/actions/workflows/tests.yml/badge.svg?branch=main" alt="Website Tests" />
    </a>
    <a href="https://github.com/Create-Node-App/.github/actions/workflows/ci.yml">
      <img src="https://github.com/Create-Node-App/.github/actions/workflows/ci.yml/badge.svg?branch=main" alt=".github Standards CI" />
    </a>
  </p>

  <p>
    <a href="https://www.npmjs.com/package/create-awesome-node-app">
      <img src="https://img.shields.io/npm/v/create-awesome-node-app.svg?style=flat&color=d97706&logo=npm" alt="npm version" />
    </a>
    <a href="https://www.npmjs.com/package/create-awesome-node-app">
      <img src="https://img.shields.io/npm/dm/create-awesome-node-app.svg?style=flat&color=0d9488" alt="npm downloads" />
    </a>
    <a href="https://create-awesome-node-app.vercel.app/">
      <img src="https://img.shields.io/badge/catalog-create--awesome--node--app.vercel.app-0d9488?style=flat&logo=vercel&logoColor=white" alt="Catalog Website" />
    </a>
    <a href="https://discord.gg/bR5VyATgka">
      <img src="https://img.shields.io/discord/1527933660764831825?style=flat&label=Discord&logo=discord&logoColor=white" alt="Discord" />
    </a>
    <a href="https://github.com/vitejs/awesome-vite#get-started">
      <img src="https://awesome.re/mentioned-badge.svg" alt="Mentioned in Awesome Vite" />
    </a>
  </p>

  <p>
    <a href="https://create-awesome-node-app.vercel.app/">Website</a> ·
    <a href="https://create-awesome-node-app.vercel.app/templates">Templates</a> ·
    <a href="https://create-awesome-node-app.vercel.app/extensions">Extensions</a> ·
    <a href="https://create-awesome-node-app.vercel.app/docs">Docs</a> ·
    <a href="https://www.npmjs.com/package/create-awesome-node-app">npm</a> ·
    <a href="https://discord.gg/bR5VyATgka">Discord</a>
  </p>
</div>

---

## Quickstart

Scaffold interactively or pass `--template` and `--addons` headlessly for CI and automation:

```bash
# Interactive wizard
npm create awesome-node-app@latest my-app

# Headless composition (React + Vite + Tailwind + Zustand + GitHub CI)
npx create-awesome-node-app my-app \
  --template react-vite-boilerplate \
  --addons react-tailwindcss react-zustand all-github-setup \
  --no-interactive

# Native Desktop app powered by Vulpi (React + Vite + WebView + typed IPC)
npx create-awesome-node-app my-desktop-app \
  --template vulpi-starter \
  --no-interactive
```

Install globally via **Homebrew** or **AUR**:

```bash
brew install Create-Node-App/tap/create-awesome-node-app   # macOS / Linux
paru -S create-awesome-node-app                           # Arch Linux
```

---

## Composable Architecture

```text
  ┌─────────────────────────┐      ┌──────────────────────────┐      ┌──────────────────────────────┐
  │  create-awesome-node-app│  ──▶ │      Base Template       │  ──▶ │     Generated Workspace      │
  │  CLI & Core Engine      │      │  React · Next.js · Nest  │      │  TypeScript · ESLint · Tests │
  └─────────────────────────┘      │  Remix · Astro · Hono    │      │  CI/CD · DevContainer        │
                                   │  Turborepo · Vulpi       │      │  AGENTS.md AI Contract       │
                                   └────────────┬─────────────┘      └──────────────────────────────┘
                                                │
                                   ┌────────────▼─────────────┐
                                   │   Modular Extensions     │
                                   │  Tailwind · shadcn/ui    │
                                   │  StyleX · Zustand · Auth │
                                   │  Drizzle · Vulpi Desktop │
                                   └──────────────────────────┘
```

- **Catalog-driven**: Templates and extensions live in [`cna-templates`](https://github.com/Create-Node-App/cna-templates) with compatibility rules and CI trust layers (L0 Integrity, L1 Templates, L2 Extensions, L3 Profiles).
- **Composable**: Mix styling (`tailwindcss`, `shadcn/ui`, `StyleX`, `MUI`), state (`Zustand`, `Jotai`, `TanStack Query`), data/auth (`Drizzle`, `Prisma`, `Auth.js`), tooling (`Vitest`, `Docker`, `DevContainer`, `GitHub Actions`), and native desktop (`vulpi-desktop`).
- **AI-ready**: Generated projects ship with an explicit `AGENTS.md` contract so coding assistants follow your stack's conventions from commit one.

---

## Spotlight: Flagships & Desktop

### Next.js SaaS AI Starter

Multi-tenant SaaS with AI built in — reach for it when you need Auth, Drizzle ORM, `pgvector`, PBAC, i18n, Storybook, and an admin panel on day one.

**[Repository](https://github.com/Create-Node-App/nextjs-saas-ai-template)** · **[Catalog Page](https://create-awesome-node-app.vercel.app/templates/nextjs-saas-ai-starter)**

```bash
npx create-awesome-node-app my-saas --template nextjs-saas-ai-starter
```

| Layer | Stack |
|---|---|
| Framework | Next.js (App Router, RSC, Turbopack) |
| Styling | Tailwind CSS v4 + shadcn/ui |
| Database | PostgreSQL + `pgvector` + Drizzle ORM |
| Auth & Access | Auth.js v5 + Auth0 (SSO) + PBAC |
| AI & i18n | OpenAI / Anthropic via Vercel AI SDK + `next-intl` (EN/ES) |
| Quality & DevEnv | Jest + React Testing Library + Storybook + DevContainer |

### Desktop Applications (Vulpi)

Build lightweight, native cross-platform desktop apps powered by [Vulpi](https://github.com/vulpi-apps) (native OS webviews, typed IPC, deny-by-default capabilities, and native bundling) using familiar web stacks:

- **Dedicated starters**: `vulpi-starter` (`vulpi-vite-starter` — React + Vite + TS), plus Vanilla TS, Vue 3, Svelte 5, SolidJS, and Next.js static export desktop starters
- **Composable addon**: `vulpi-desktop` extension attaches a native Vulpi desktop shell to existing React or Astro projects

---

## Repositories

| Repository | Purpose | Links |
|---|---|---|
| [`create-node-app`](https://github.com/Create-Node-App/create-node-app) | CLI & scaffolding engine monorepo (`create-awesome-node-app`) | [npm](https://www.npmjs.com/package/create-awesome-node-app) · [BRAND.md](https://github.com/Create-Node-App/create-node-app/blob/main/docs/BRAND.md) |
| [`cna-templates`](https://github.com/Create-Node-App/cna-templates) | Official templates, addons, compatibility registry, and L0–L3 CI | [Authoring Docs](https://github.com/Create-Node-App/cna-templates/blob/main/docs/AUTHORING.md) |
| [`website`](https://github.com/Create-Node-App/website) | Interactive template/extension catalog & docs (Next.js) | [Live Site](https://create-awesome-node-app.vercel.app/) |
| [`nextjs-saas-ai-template`](https://github.com/Create-Node-App/nextjs-saas-ai-template) | Flagship multi-tenant SaaS + AI starter repository | [Template Details](https://create-awesome-node-app.vercel.app/templates/nextjs-saas-ai-starter) |
| [`homebrew-tap`](https://github.com/Create-Node-App/homebrew-tap) | Homebrew formula for macOS and Linux | `brew install Create-Node-App/tap/create-awesome-node-app` |
| [`aur-package`](https://github.com/Create-Node-App/aur-package) | Arch Linux User Repository (`PKGBUILD` + `.SRCINFO`) | `create-awesome-node-app` |
| [`.github`](https://github.com/Create-Node-App/.github) | Org profile, brand assets, security policy, and reusable CI | [Brand Assets](https://github.com/Create-Node-App/.github/tree/main/assets) |

---

## Template Categories

| Category | Starters | Explore |
|---|---|---|
| **Frontend Applications** | React + Vite, Astro | [Browse Frontend](https://create-awesome-node-app.vercel.app/templates?category=frontend-applications) |
| **Full Stack Applications** | Next.js Starter, **Next.js SaaS AI Starter**, Remix / React Router | [Browse Full Stack](https://create-awesome-node-app.vercel.app/templates?category=fullstack-applications) |
| **Backend Applications** | NestJS, Hono | [Browse Backend](https://create-awesome-node-app.vercel.app/templates?category=backend-applications) |
| **Desktop Applications** | Vulpi + React/Vite, Vanilla TS, Vue 3, Svelte 5, SolidJS, Next.js Static | [Browse Desktop](https://create-awesome-node-app.vercel.app/templates?category=desktop-applications) |
| **Monorepo Boilerplate** | Turborepo | [Browse Monorepos](https://create-awesome-node-app.vercel.app/templates?category=monorepo-boilerplate) |
| **Web Extension** | React + Vite WebExtension (Chrome, Firefox, Edge) | [Browse Web Extensions](https://create-awesome-node-app.vercel.app/templates?category=web-extension) |
| **User Acceptance Testing** | WebdriverIO | [Browse Testing](https://create-awesome-node-app.vercel.app/templates?category=user-acceptance-testing) |

→ [Browse all templates](https://create-awesome-node-app.vercel.app/templates) · [Browse all extensions](https://create-awesome-node-app.vercel.app/extensions)

---

## Create Awesome Ecosystem

| Organization | Language / Stack | Status |
|---|---|---|
| [Create-Node-App](https://github.com/Create-Node-App) | Node.js &amp; TypeScript | ✅ Production |
| [Create-Python-App](https://github.com/Create-Python-App) | Python | ✅ Production |
| [Create-Vlang-App](https://github.com/Create-Vlang-App) | V language | ✅ Shipped (`0.1.0`) |
| [Create-Rust-App](https://github.com/Create-Rust-App) | Rust | ✅ Shipped (`0.4.0`) |

---

## Contributors &amp; Community

### `create-node-app` (CLI)

<a href="https://github.com/Create-Node-App/create-node-app/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Create-Node-App/create-node-app" alt="Contributors for create-node-app" />
</a>

### `cna-templates` (Templates &amp; Extensions)

<a href="https://github.com/Create-Node-App/cna-templates/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Create-Node-App/cna-templates" alt="Contributors for cna-templates" />
</a>

Made with [contrib.rocks](https://contrib.rocks). Join us on [Discord](https://discord.gg/bR5VyATgka) or read our [Contributing Guide](https://github.com/Create-Node-App/create-node-app/blob/main/CONTRIBUTING.md).

## Sponsored by

<a href="https://github.com/nanlabs" target="_blank">
  <img alt="Sponsored by NaNLABS" width="110px" src="https://github.com/Create-Node-App/.github/assets/17727170/c84ffa2e-effb-41e3-9938-be8fae1fd9d2" />
</a>
