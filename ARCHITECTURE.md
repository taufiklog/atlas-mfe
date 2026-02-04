# ATLAS — Micro Frontend Platform

### Architecture Decision Document

---

## 1. Executive Summary

ATLAS is a micro frontend platform where teams build, deploy, and operate frontend modules independently — plugging them in like LEGO bricks. The shell provides auth, layout, routing, and permissions. Each team owns its own domain, release cycle, and pipeline.

**Core principle: zero hardcoded configuration.** Adding a module requires no shell changes, no host redeploy, and no cross-team coordination. Everything is runtime-driven via a registry and a backend permission contract.

---

## 2. Architecture Overview

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'edgeLabelBackground':'#0C1117', 'lineColor':'#94a3b8', 'textColor':'#ffffff', 'primaryColor':'#ffffff', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#60a5fa', 'secondaryColor':'#a7f3d0', 'secondaryTextColor':'#1e293b', 'secondaryBorderColor':'#34d399', 'tertiaryColor':'#fde68a', 'tertiaryTextColor':'#1e293b', 'tertiaryBorderColor':'#fbbf24', 'clusterBkg':'transparent', 'clusterBorder':'#94a3b8', 'titleColor':'#ffffff', 'fontSize':'14px'}}}%%
graph TB
  subgraph SHELL["APP SHELL · Host"]
    direction LR
    A1["Authentication"]:::blue ~~~ A2["Layout & Sidebar"]:::blue ~~~ A3["Dynamic Router"]:::blue ~~~ A4["Permission Provider"]:::blue ~~~ A5["Event Bus"]:::blue
  end

  subgraph REMOTES["REMOTE APPS · Modules"]
    direction LR
    R1["Remote A<br>User Mgmt"]:::green ~~~ R2["Remote B<br>Tender Mgmt"]:::teal ~~~ R3["Remote …<br>Any Future"]:::purple
  end

  subgraph SHARED["SHARED PACKAGES · MF Singletons"]
    direction LR
    S1["UI Kit"]:::amber ~~~ S2["Auth SDK"]:::amber ~~~ S3["API Client"]:::amber ~~~ S4["Event Bus"]:::amber ~~~ S5["Types"]:::amber ~~~ S6["Tailwind Config"]:::amber
  end

  BACKEND["API Gateway → Backend Services → Database"]:::slate

  SHELL -->|"loads at runtime via Registry API"| REMOTES
  REMOTES -->|"consumes"| SHARED
  SHARED -->|"API calls"| BACKEND

  classDef blue fill:#bfdbfe,stroke:#60a5fa,stroke-width:2px,color:#1e293b
  classDef green fill:#a7f3d0,stroke:#34d399,stroke-width:2px,color:#1e293b
  classDef teal fill:#99f6e4,stroke:#2dd4bf,stroke-width:2px,color:#1e293b
  classDef purple fill:#e9d5ff,stroke:#c084fc,stroke-width:2px,color:#1e293b
  classDef amber fill:#fde68a,stroke:#fbbf24,stroke-width:2px,color:#1e293b
  classDef slate fill:#e2e8f0,stroke:#94a3b8,stroke-width:2px,color:#1e293b
```

**Shell** — Infrastructure only: auth, layout, router, event bus, permissions. Zero business logic. All routes and menu items loaded at runtime from the Registry API.

**Remote Apps** — Self-contained domain modules. Built, tested, deployed independently. Each exposes one root component + one route config.

**Shared Packages** — Cross-cutting infra shared as MF singletons (same runtime instance, no duplication):

| Package | Responsibility |
|---|---|
| **UI Kit** | Design system components |
| **Auth SDK** | Permission checks, protected routes, field-level hooks |
| **API Client** | HTTP layer with auth headers, token refresh, retry |
| **Event Bus** | Typed pub/sub for cross-module communication |
| **Types** | Shared TypeScript interfaces |
| **Tailwind Config** | Unified design tokens as CSS variables |

---

## 3. Technology Decisions

| Layer | Decision | Why |
|---|---|---|
| **Bundler** | Rsbuild (Rspack) | Rust-based, 5–10× faster than Webpack. First-class MF 2.0 support. |
| **Module Federation** | MF 2.0 | Runtime API, manifest-based discovery, auto-generated types, Chrome DevTools. |
| **Framework** | React 19 | Actions API, React Compiler, Suspense. Largest ecosystem. |
| **Styling** | Tailwind CSS 4 | CSS-first config, Oxide engine (Rust), zero-config content detection. |
| **Server State** | TanStack Query 5 | Shared query cache singleton. Auto request deduplication. |
| **Client State** | Zustand 5 | 2KB, no providers. Per-remote stores + shared auth store. |
| **Permissions** | CASL 6 | RBAC + ABAC + field-level in 6KB. Backend-agnostic JSON rules. |
| **HTTP Client** | Ky | Fetch-based, ~4KB. Built-in retry + hooks. |
| **Forms** | React Hook Form + Zod | Uncontrolled, schema-based validation. |
| **Tables** | TanStack Table 8 | Headless, full render control. |
| **Monorepo** | Turborepo | Incremental builds, remote caching, task parallelization. |
| **Testing** | Vitest + Playwright | Unit/component + cross-remote E2E. |
| **Hosting** | AWS S3 + CloudFront | Per-remote deploy paths, content-hashed cache, edge CDN. |

---

## 4. Dynamic Plugin Architecture

The shell has zero hardcoded remotes. All module discovery is runtime-driven via the Registry API.

**Flow:** Shell fetches registry → registers each module with MF runtime → creates lazy route + sidebar entry → filters by user permissions → disabled modules never load.

### Registry Contract

| Field | Type | Purpose |
|---|---|---|
| **name** | string | MF identifier (e.g., "user_management") |
| **entry** | URL | Module manifest URL on CDN |
| **routePrefix** | string | Owned URL path (e.g., "/user-management") |
| **menu** | object | Sidebar label, icon, sort order |
| **permissions** | array | Required action + subject pairs |
| **enabled** | boolean | Kill switch — no redeploy needed |

### Adding a New Module

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'edgeLabelBackground':'#0C1117', 'lineColor':'#94a3b8', 'textColor':'#ffffff', 'primaryColor':'#ffffff', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#60a5fa', 'secondaryColor':'#a7f3d0', 'secondaryTextColor':'#1e293b', 'secondaryBorderColor':'#34d399', 'tertiaryColor':'#fde68a', 'tertiaryTextColor':'#1e293b', 'tertiaryBorderColor':'#fbbf24', 'clusterBkg':'transparent', 'clusterBorder':'#94a3b8', 'titleColor':'#ffffff', 'fontSize':'14px'}}}%%
graph LR
  A["① Scaffold"]:::green
  B["② Build"]:::teal
  C["③ Register"]:::blue
  D["④ Deploy"]:::green

  A --> B --> C --> D

  classDef blue fill:#bfdbfe,stroke:#60a5fa,stroke-width:2px,color:#1e293b
  classDef green fill:#a7f3d0,stroke:#34d399,stroke-width:2px,color:#1e293b
  classDef teal fill:#99f6e4,stroke:#2dd4bf,stroke-width:2px,color:#1e293b
```

Shell discovers the new module on next page load. Zero shell changes. Zero coordination.

---

## 5. Permissions Model

CASL (6KB) enforces permissions at three levels. Backend returns JSON rules via **GET /api/users/me**. Actions and subjects are plain strings — new entities need zero frontend changes.

### Three Levels

| Level | Controls | Mechanism |
|---|---|---|
| **Route** | Module access | Shell checks registry permissions before loading |
| **Component** | Button/action visibility | Declarative permission wrapper — show/hide/disable |
| **Field** | Form field access | Per-attribute read/update checks — hidden/readonly/editable |

### Permission Flow

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'edgeLabelBackground':'#0C1117', 'lineColor':'#94a3b8', 'textColor':'#ffffff', 'primaryColor':'#ffffff', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#60a5fa', 'secondaryColor':'#a7f3d0', 'secondaryTextColor':'#1e293b', 'secondaryBorderColor':'#34d399', 'tertiaryColor':'#fde68a', 'tertiaryTextColor':'#1e293b', 'tertiaryBorderColor':'#fbbf24', 'clusterBkg':'transparent', 'clusterBorder':'#94a3b8', 'titleColor':'#ffffff', 'fontSize':'14px'}}}%%
graph LR
  A["Login<br>JWT issued"]:::blue
  B["Fetch rules<br>/api/users/me"]:::blue
  C["Build CASL<br>Ability"]:::green
  D["Filter routes<br>& sidebar"]:::green
  E["Enforce in UI<br>show · hide · disable"]:::amber

  A --> B --> C --> D --> E

  classDef blue fill:#bfdbfe,stroke:#60a5fa,stroke-width:2px,color:#1e293b
  classDef green fill:#a7f3d0,stroke:#34d399,stroke-width:2px,color:#1e293b
  classDef amber fill:#fde68a,stroke:#fbbf24,stroke-width:2px,color:#1e293b
```

**Backend is source of truth.** Frontend only enforces for UX. Backend re-validates every API call. Deny by default.

---

## 6. Cross-Module Communication

No direct imports between remotes. All communication goes through a shared **Event Bus** (typed pub/sub). Core events for platform concerns + open string keys for domain events.

**Example:** Vendor Management emits "vendor:approved" → Tender Management subscribes and refreshes eligible vendors. Neither knows each other's internals.

### State Management

- **Server state** → TanStack Query singleton (shared cache, auto deduplication)
- **Client state** → Zustand per-remote stores + shared auth store
- **Rule:** API data never lives in client stores

---

## 7. Error Isolation

Each remote is wrapped in an error boundary. A crash shows an error card with retry — shell and other remotes stay fully functional.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'edgeLabelBackground':'#0C1117', 'lineColor':'#94a3b8', 'textColor':'#ffffff', 'primaryColor':'#ffffff', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#60a5fa', 'secondaryColor':'#a7f3d0', 'secondaryTextColor':'#1e293b', 'secondaryBorderColor':'#34d399', 'tertiaryColor':'#fde68a', 'tertiaryTextColor':'#1e293b', 'tertiaryBorderColor':'#fbbf24', 'clusterBkg':'transparent', 'clusterBorder':'#94a3b8', 'titleColor':'#ffffff', 'fontSize':'14px'}}}%%
graph TB
  SHELL["Shell Layout"]:::blue

  SHELL --> EB1["Error Boundary"]:::slate
  SHELL --> EB2["Error Boundary"]:::slate
  SHELL --> EB3["Error Boundary"]:::slate

  EB1 --> RA["Remote A ✓"]:::green
  EB2 --> RB["Remote B ✕"]:::red
  EB3 --> RC["Remote C ✓"]:::green

  classDef blue fill:#bfdbfe,stroke:#60a5fa,stroke-width:2px,color:#1e293b
  classDef green fill:#a7f3d0,stroke:#34d399,stroke-width:2px,color:#1e293b
  classDef red fill:#fecaca,stroke:#f87171,stroke-width:2px,color:#1e293b
  classDef slate fill:#e2e8f0,stroke:#94a3b8,stroke-width:2px,color:#1e293b
```

---

## 8. Infrastructure & Deployment

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'edgeLabelBackground':'#0C1117', 'lineColor':'#94a3b8', 'textColor':'#ffffff', 'primaryColor':'#ffffff', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#60a5fa', 'secondaryColor':'#a7f3d0', 'secondaryTextColor':'#1e293b', 'secondaryBorderColor':'#34d399', 'tertiaryColor':'#fde68a', 'tertiaryTextColor':'#1e293b', 'tertiaryBorderColor':'#fbbf24', 'clusterBkg':'transparent', 'clusterBorder':'#94a3b8', 'titleColor':'#ffffff', 'fontSize':'14px'}}}%%
graph TB
  BROWSER["Browser"]:::slate

  BROWSER -->|"static assets"| CDN["CloudFront CDN"]:::amber

  CDN -->|"origin"| S3["S3 Bucket<br>/shell/<br>/remotes/user-mgmt/<br>/remotes/tender-mgmt/<br>/remotes/new/"]:::green

  classDef blue fill:#bfdbfe,stroke:#60a5fa,stroke-width:2px,color:#1e293b
  classDef green fill:#a7f3d0,stroke:#34d399,stroke-width:2px,color:#1e293b
  classDef amber fill:#fde68a,stroke:#fbbf24,stroke-width:2px,color:#1e293b
  classDef slate fill:#e2e8f0,stroke:#94a3b8,stroke-width:2px,color:#1e293b
```

### Cache Strategy

| Asset | Strategy | Why |
|---|---|---|
| `index.html` | No cache | Shell entry point — must always load latest version |
| JS/CSS chunks | Long TTL (content-hashed) | Immutable filenames — never invalidated, safe to cache forever |
| MF manifest | No cache | Must always fetch latest to pick up new deploys |
| API responses | No cache | Dynamic data, always fresh |

### Deployment Pipeline (Per Remote)

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'edgeLabelBackground':'#0C1117', 'lineColor':'#94a3b8', 'textColor':'#ffffff', 'primaryColor':'#ffffff', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#60a5fa', 'secondaryColor':'#a7f3d0', 'secondaryTextColor':'#1e293b', 'secondaryBorderColor':'#34d399', 'tertiaryColor':'#fde68a', 'tertiaryTextColor':'#1e293b', 'tertiaryBorderColor':'#fbbf24', 'clusterBkg':'transparent', 'clusterBorder':'#94a3b8', 'titleColor':'#ffffff', 'fontSize':'14px'}}}%%
graph LR
  A["PR Merge"]:::slate
  B["Rsbuild<br>Compile + hash"]:::blue
  C["Vitest + Playwright<br>Test"]:::amber
  D["S3 Upload<br>/remotes/name/"]:::green
  E["Invalidate<br>manifest only"]:::green
  F["Register in<br>Registry API"]:::blue

  A --> B --> C --> D --> E --> F

  classDef blue fill:#bfdbfe,stroke:#60a5fa,stroke-width:2px,color:#1e293b
  classDef green fill:#a7f3d0,stroke:#34d399,stroke-width:2px,color:#1e293b
  classDef amber fill:#fde68a,stroke:#fbbf24,stroke-width:2px,color:#1e293b
  classDef slate fill:#e2e8f0,stroke:#94a3b8,stroke-width:2px,color:#1e293b
```

No shell redeploy needed. Teams ship independently, multiple times per day. Per-module rollbacks.

---

## 9. Monorepo Structure

```
atlas/
├── apps/
│   ├── shell/                    # Host — auth, layout, router, providers
│   ├── user-management/          # Remote — example domain module
│   └── {any-new-remote}/         # Same structure, new domain
├── packages/
│   ├── ui-kit/                   # Design system components
│   ├── auth-sdk/                 # CASL ability, <Can>, hooks
│   ├── api-client/               # Ky instance, auth headers, retry
│   ├── types/                    # Shared TypeScript interfaces
│   ├── event-bus/                # Typed pub/sub
│   └── tailwind-config/          # Shared design tokens
├── tools/
│   └── create-remote/            # Scaffold CLI for new modules
└── turbo.json                    # Task graph, caching config
```

| Directory | Owner | Purpose |
|---|---|---|
| `apps/shell/` | Platform team | Auth, layout, router. Zero business logic. |
| `apps/{remote}/` | Domain team | Independent module. Own build + deploy. |
| `packages/` | Platform team | Shared infra as MF singletons. |
| `tools/create-remote/` | Platform team | CLI scaffold for new remotes. |

---

## 10. Platform Conventions

| Area | Rule |
|---|---|
| **Module Interface** | One root component + one route config per remote. |
| **Registration** | Registry API only. No shell code changes. |
| **Routing** | Shell owns root. Each remote owns its prefix. No overlaps. |
| **State** | API data → query cache. UI state → Zustand. Never mix. |
| **Cross-Module** | Event bus only. No direct imports. |
| **Styling** | Shared tokens + UI Kit. No CSS-in-JS. |
| **Permissions** | Route → component → field. All backend-driven. |
| **Errors** | Error boundary per remote. Crash isolation. |
| **Testing** | Unit + component + E2E per module. |
| **Deployment** | Per-remote CI/CD to own S3 path. |
