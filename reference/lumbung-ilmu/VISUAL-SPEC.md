# Visual Specification — Lumbung Ilmu

## UI Approach

Lumbung Ilmu does not have a custom web UI. The primary query interface is **qdrant-web-ui**, a standalone React application provided by Qdrant.

- **qdrant-web-ui:** Run `npm start` in that repo to browse the Qdrant collection, perform vector search with filters, and view stored payloads (including wiki page links). It uses Material Design and connects to `http://localhost:6333`.

## Custom UI (Future Phase)

If a custom UI is built later (Phase 5+), it will use:

- **Framework:** Next.js 14 (or similar)
- **Component library:** Shadcn/ui
- **Design tokens:** To be defined based on the project's Nature theme (from PKM's design system) or another consistent theme.
- **Color scheme:** To be determined; likely a neutral, high-contrast palette suitable for knowledge work.
- **Typography:** System fonts or a clean sans-serif for readability.

## Current State

No custom frontend exists yet. All interaction is via CLI (`pkm` commands) and qdrant-web-ui.
