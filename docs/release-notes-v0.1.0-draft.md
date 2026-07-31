<!-- DRAFT — not published. Pending Alex's OK.
     To publish (from C:/Users/areku/Desktop/gueridon):
       gh release create v0.1.0 --title "Gueridon v0.1.0" --notes-file docs/release-notes-v0.1.0-draft.md
     Then delete this file (or keep it; the release becomes the canonical copy). -->

# Gueridon v0.1.0 — first public release

The science of the menu, served properly: a long-form EN/ES explainer of menu
engineering (28 verified sources) with a working analyzer built in.

**Live:** https://gueridon.vercel.app

## What's in

- **Deterministic engine** (`lib/engine`) — Kasavana–Smith matrix with demand-weighted
  margin, Omnes price-structure rules, left-digit/round-number pricing with
  machine-readable reason codes, EU-1169/2011 + Catalan drink-promo + tap-water
  compliance checks, constant-elasticity what-if simulation, weighted 0–100 menu score.
  Pure TypeScript, unit-tested.
- **Agentic shell** (`lib/pipeline`) — Claude reads menu photos/PDFs, refines estimates
  within zod-validated bounds, audits copy, writes the report prose. Every stage streams
  over SSE and has a deterministic fallback, so the whole product runs with zero API calls.
- **Three modes** — demo (precomputed from a real pub's printed menus, with the owner's
  permission), deterministic (paste text, no key), live (server key or BYO key,
  never stored).
- **Uploads** — menu and competitor photos/PDFs end to end (live mode).
- **Editorial** — the matrix, price architecture, scanning research, copy, room
  psychology and the fine print, with the caveats kept in (golden triangle presented
  with the evidence against it).

## Quality

- 38 unit tests (engine + pipeline, fixture mode) + 4 Playwright E2E — green in CI.
- Lighthouse mobile on production: 89 perf · 100 a11y · 100 best-practices · 100 SEO.

## Known limits

- Without real sales/cost data the matrix runs in estimated mode on documented priors —
  directional, labelled, never presented as your books.
- Per-visitor rate limit is a signed cookie; the hard backstop is the API spend cap.
- "Keep my menu's look" redesign branding is stubbed pending live mode.

Built with Claude Code under Alex's direction, as part of the
[Gradian](https://gradiangrowth.com) ecosystem. Source-available — see LICENSE.
