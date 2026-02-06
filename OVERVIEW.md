# ATLAS MFE Platform — Developer Guide

## What Is This?

A micro frontend platform where teams build, deploy, and operate modules independently. Shell provides infrastructure (auth, layout, routing, permissions). Each team owns its domain module.

**Core rule:** Adding a module = zero shell changes, zero redeploy, zero coordination.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  SHELL (Host)                                               │
│  Auth · Layout · Router · Permissions · Event Bus           │
└─────────────────────┬───────────────────────────────────────┘
                      │ loads at runtime via Registry API
┌─────────────────────▼───────────────────────────────────────┐
│  REMOTES (Modules)                                          │
│  User Mgmt · Tender Mgmt · Vendor Mgmt · Any Future...      │
└─────────────────────┬───────────────────────────────────────┘
                      │ consumes
┌─────────────────────▼───────────────────────────────────────┐
│  SHARED PACKAGES (Singletons)                               │
│  UI Kit · Auth SDK · API Client · Event Bus · Types         │
└─────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Choice |
|---|---|
| Bundler | Rsbuild (Rspack) — Rust, 5–10× faster than Webpack |
| Module Federation | MF 2.0 — runtime discovery, manifest-based |
| Framework | React 19 |
| Styling | Tailwind CSS 4 |
| Server State | TanStack Query 5 (singleton cache) |
| Client State | Zustand 5 |
| Permissions | CASL 6 |
| HTTP | Ky |
| Forms | React Hook Form + Zod |
| Tables | TanStack Table 8 |
| Monorepo | Turborepo |
| Testing | Vitest + Playwright |
| Hosting | S3 + CloudFront |

---

## Folder Structure

```
atlas/
├── apps/
│   ├── shell/                 # Host app
│   └── {remote-name}/         # Each domain module
├── packages/
│   ├── ui-kit/                # Design system
│   ├── auth-sdk/              # CASL, <Can>, hooks
│   ├── api-client/            # Ky + auth headers
│   ├── event-bus/             # Typed pub/sub
│   ├── types/                 # Shared interfaces
│   └── tailwind-config/       # Design tokens
└── tools/
    └── create-remote/         # Scaffold CLI
```

---

## Creating a New Remote

```bash
# 1. Scaffold
pnpm create-remote my-module

# 2. Build
pnpm build --filter=my-module

# 3. Register in Registry API (or DB)
{
  "name": "my_module",
  "entry": "https://cdn.example.com/remotes/my-module/mf-manifest.json",
  "routePrefix": "/my-module",
  "menu": { "label": "My Module", "icon": "Box", "order": 5 },
  "permissions": [{ "action": "access", "subject": "module:my-module" }],
  "enabled": true
}

# 4. Deploy to S3
aws s3 sync dist/ s3://atlas-cdn/remotes/my-module/
```

Shell discovers it on next page load. Done.

---

## Permissions (CASL)

Backend returns rules via `GET /api/users/me`:

```json
{
  "permissions": [
    { "action": "access", "subject": "module:tender-management" },
    { "action": ["read", "create"], "subject": "Tender" },
    { "action": "approve", "subject": "Tender", "conditions": { "amount": { "$lte": 100000 } } },
    { "action": "delete", "subject": "Tender", "inverted": true }
  ]
}
```

**Three levels:**

| Level | How |
|---|---|
| Route | Shell checks before loading module |
| Component | `<Can I="approve" a="Tender">` wrapper |
| Field | `ability.can('update', 'Tender', 'budget')` |

**Rule:** Frontend = UX only. Backend re-validates every API call.

---

## Authentication

Shell owns auth. Remotes never touch tokens.

| Token | Storage | Lifetime |
|---|---|---|
| Access | Memory only | 15 min |
| Refresh | HttpOnly cookie | 7 days |

API client intercepts 401 → refresh → retry. Remotes are unaware.

---

## Cross-Module Communication

**Never import directly between remotes.** Use Event Bus:

```ts
// Vendor module emits
eventBus.emit('vendor:approved', { vendorId: '123' });

// Tender module subscribes
eventBus.on('vendor:approved', ({ vendorId }) => {
  queryClient.invalidateQueries(['eligible-vendors']);
});
```

---

## State Management

| Type | Tool | Rule |
|---|---|---|
| Server state | TanStack Query | All API data lives here |
| Client state | Zustand | UI-only state per remote |
| Shared state | Auth store (Zustand singleton) | User, permissions |

**Never** put API data in Zustand.

---

## Error Handling

Each remote wrapped in error boundary. Crash = error card with retry. Shell + other remotes stay functional.

---

## Deployment

Each remote deploys independently to its own S3 path:

```
s3://atlas-cdn/
├── shell/
├── remotes/
│   ├── user-management/
│   ├── tender-management/
│   └── my-new-module/
```

**Cache rules:**

| File | Cache |
|---|---|
| `index.html` | No cache |
| JS/CSS (hashed) | Long TTL |
| `mf-manifest.json` | No cache |

---

## Key Rules

1. **Shell = infrastructure only.** Zero business logic.
2. **Remotes = self-contained.** Own build, own deploy, own tests.
3. **Shared packages = singletons.** One instance at runtime.
4. **No direct imports between remotes.** Event bus only.
5. **API data → Query cache.** UI state → Zustand.
6. **Permissions = backend-driven.** Frontend enforces for UX.
7. **Registry = dynamic.** No hardcoded routes or menus.

---

## Quick Commands

```bash
# Dev
pnpm dev                        # All apps
pnpm dev --filter=shell         # Shell only
pnpm dev --filter=tender-mgmt   # Single remote

# Build
pnpm build
pnpm build --filter=tender-mgmt

# Test
pnpm test                       # Unit
pnpm test:e2e                   # Playwright

# Lint
pnpm lint
pnpm lint --fix

# New remote
pnpm create-remote <name>
```
