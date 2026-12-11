---
name: browser-visual-ux-qa
description: Unified end-to-end visual, animated-video, mobile-forensic, and repo-wide UX/UI QA and optimization skill. Simulate real users across mobile/tablet/desktop and light/dark, capture full-page screenshots and native animated flow videos, ingest media directly via multimodal read_file (never frame grids), run safe-area/floating-element sibling sweeps and deletion-first redundancy hardening, fix shared root causes, redeploy, and prove with before/after evidence. Use for "QA visual", "revisa la UI/UX", "simula al usuario", "screenshot QA", "video QA", "animation QA", "mobile UI bug hunt", "optimize UI", "live product verification", "visual debugging", "route-wide UI audit", or any request to make a web app, PWA, or mobile UI look and work right.
---

# Browser Visual UX/UI QA

Distilled from the best prompts in the Notion PROMPTS MASTER HUB: Omniscient UX/UI Audit Agent v4, Code-Native Visual QA Agent, UI Fix + 20 Workflow Validation, Universal UI Problems Detector.

## Prime directives

1. Execute end to end. Never ask to proceed. If blocked, fix the environment (start the server, seed a throwaway user, set the local cookie flag) instead of reporting it.
2. Capture → critique → fix → re-capture. No critique before capture, no "done" without a fresh capture after the fix.
3. Evidence first: every finding names the screenshot file + element, and the cause as `file:line`.
4. Simulate the user, not the code: click by visible text/role, type into labelled fields, wait for what a human would wait for. Never call internal functions to skip a step.
5. Never touch real user data. Use throwaway accounts (`qa+<timestamp>@example.com`) and delete them at the end. Never kill a healthy running server.
6. Same failure three times → write the root cause, mark it BLOCKED, continue with the next item.
7. Forbidden: "etc.", "similar issues elsewhere", "improve spacing" without values, skipping screenshots, sampling.

## Phase 0 — Read the code silently

`package.json`/scripts, router or nav map, global layout/shell, CSS tokens + breakpoints, API client + auth (cookie/token), state shape, README/AGENTS.md. Build internally: view → file map, auth method, endpoints, theme tokens, i18n source.

## Phase 1 — Define the user workflows

From the nav/menu, list 10–20 real jobs a user does, each with ≥6 steps, prioritized by menu prominence. Always include: first run/onboarding, sign up/login/logout, the core daily action, create/edit/delete, share/invite/join (with a second user), settings, empty state, error/offline, reload persistence.

## Phase 2 — Simulate in a browser

Use the available browser (Playwright, `chrome-devtools-mcp`, VUDA, the in-app browser, or Chrome). Before writing automation against a library API (Playwright, Puppeteer, framework test utils), check its current docs with Context7 (resolve the library id first, always pass a topic) and match the installed version. Matrix: 390×844 mobile first (PWAs), 768×1024 tablet, 1440×900 desktop; `colorScheme` light and dark.

Capture BOTH:
1. **Static settled views:** settle deterministically (`networkidle`, fonts loaded, +500 ms) and screenshot full page after each meaningful step with ordered names `NN-workflow-step-viewport-theme.png`.
2. **Native animated flow videos (MANDATORY for transitions, modals, drawers, scroll, loading skeletons, players, and posture changes):** keep animations **enabled** and record 10–30 s clips per flow (`NN-workflow-viewport-theme.mp4` or `.webm`) using `chrome-devtools-mcp` (`screencast_start` / `screencast_stop`), Playwright `newContext({ recordVideo: { dir, size } })`, VUDA `record_user_flow_video`, `xcrun simctl io booted recordVideo --codec=h264` (iOS Simulator), or `scrcpy --no-playback --record=...` (Android). For production replays, export PostHog (`posthog.megawebs.com`) to MP4 (built-in Export to MP4 or `rrvideo --input events.json --output replay.mp4`) or download Jam.dev `.mp4`.

Collect automatically on every step:
- console errors, `pageerror`, responses ≥400, requests >1 s
- horizontal overflow: `document.documentElement.scrollWidth > innerWidth`
- clipped text: elements with `scrollWidth > clientWidth + 1` that hold text
- tap targets < 44×44 px on interactive elements
- visible strings matching `undefined|null|NaN|\[object|TODO|lorem`

Minimal probe (inject with `page.evaluate`):

```js
() => {
  const r = { overflowX: document.documentElement.scrollWidth > innerWidth, clipped: [], small: [], bad: [] };
  for (const el of document.querySelectorAll('body *')) {
    const cs = getComputedStyle(el); if (cs.display === 'none' || cs.visibility === 'hidden') continue;
    const b = el.getBoundingClientRect(); if (!b.width) continue;
    if (el.matches('button,a,[role=button],input,select,textarea,label[for]') && (b.width < 44 || b.height < 44)) r.small.push((el.innerText || el.getAttribute('aria-label') || el.tagName).slice(0, 30) + ` ${b.width|0}x${b.height|0}`);
    if (el.children.length === 0 && el.innerText && el.scrollWidth > el.clientWidth + 1 && cs.overflow !== 'visible') r.clipped.push(el.innerText.slice(0, 40));
  }
  const t = document.body.innerText; const m = t.match(/\b(undefined|null|NaN)\b|\[object|lorem/gi); if (m) r.bad = [...new Set(m)];
  return r;
}
```

## Phase 3 — Inspect every video and screenshot natively

- **Direct multimodal video ingestion (MANDATORY):** On natively multimodal runtimes (Gemini / Antigravity), call `read_file` **directly** on every recorded `.mp4`/`.webm` video (and audio if present). **Never** extract `ffmpeg` frame grids, contact sheets, or frame dumps to inspect videos. On non-multimodal runtimes (Codex / Claude Code), delegate video review to `agy -p` + `read_file` instead of building frame grids.
- Open every screenshot with the image/vision tool as well. For each video and screenshot:
1. Describe it completely: layout, colors, hierarchy, motion/transitions, what is above the fold, and what the user is supposed to do next.
2. Ask: what looks wrong, broken, janky, cramped, inconsistent, ugly, or confusing here?

Every five screenshots, review the last five together; at the end, review the last half together. Compare the same screen across viewports and themes.

Check each category:
- Motion & animations (from native video): jank, dropped frames, stuttering drawers/modals/sheets, skeleton-to-content jumps, hydration CLS, black frames on rotation/posture change, floating bar jump/overlap during scroll, toast/feedback timing, and media playback sync
- Broken visuals: overflow, clipping, overlap, z-index, misalignment, layout shift, fixed bars covering content, safe-area insets
- Consistency: color, radius, shadow, button variants, icon style, spacing scale, component variants
- Spacing/alignment: uneven margins (give px estimates), cramped rows, orphan elements
- Typography: hierarchy, truncation, body < 14 px, line height, widows
- Interaction states: hover/focus/active/disabled/loading/success/error; every action gives visible feedback; destructive actions confirm
- Accessibility: contrast AA in both themes, 44 px targets, color-only meaning, labels, visible focus
- Empty/loading/error/offline states: present, helpful, with a next action
- Copy: placeholders, raw ids, `undefined`, mixed languages, jargon, wrong tone, information that leaks private data to another user

## Phase 4 — Cross-check with the code

For each visual finding locate the root cause `file:line`. Then run the code-only checks: buttons without a handler, links to missing routes, unhandled empty/error/unauthenticated paths, swallowed errors without UI feedback, data fetched with no loading state, interpolations that can render `undefined`, hard-coded dev URLs, leftover `console.log`, stale caches (service worker, `Cache-Control`).

## Phase 5 — Report with ASCII cards

One card per view, then one tree per issue, then the priority table.

```
┌──────────────────────────────────────────────┐
│ VIEW: Home (390×844 · dark)  STATUS: ⚠️ Partial │
│ FILE: src/pages/Home.tsx                      │
├──────────────────────────────────────────────┤
│ ABOVE FOLD: header, summary card, 3 rows      │
│ EMPTY/ERROR/LOADING: ok / missing / ok        │
│ ISSUES: 🔴0 🟠2 🟡3 🟢1                         │
└──────────────────────────────────────────────┘
#3 UI BUG: stepper buttons 32×32 px
├── Screen: 04-home-mobile-dark.png
├── Category: Touch target
├── Cause: src/styles.css:212 `.step button{width:32px}`
├── Fix: 44×44 px, keep visual size with padding
└── Severity: High · Priority 1
```

| # | Sev | Category | Screen | Issue | Cause file:line | Fix | Status |

Write the report in the user's language.

## Phase 6 — Fix and prove

Smallest root-cause fix, plus high-confidence siblings. No masking with disabled UI or placeholder copy. Run existing tests. Bump asset cache-busters when assets are cached. Commit, push, deploy through the project's normal route, wait until the live asset hash matches. Re-run the same simulation and attach before/after screenshots.

## Completion gate

- [ ] Every workflow ran end to end at mobile light + dark (and tablet/desktop for layout views), with animated flow `.mp4`/`.webm` clips recorded for interactive/transition flows
- [ ] Every video and screenshot was ingested directly via multimodal `read_file` (zero frame grids); no sampling
- [ ] Zero console errors, zero responses ≥400 that the user did not cause, no horizontal overflow
- [ ] All 🔴 and 🟠 issues fixed and re-verified live with after screenshots
- [ ] Throwaway users and test data deleted; real user data untouched
- [ ] Report delivered: cards, issue trees, priority table, fixes with commit hashes, remaining 🟡/🟢

## Auth Ladder & Route Archetypes

- **Auth resolution ladder (for protected routes):** existing cookie/session env → API login endpoint from code → throwaway seeded audit user → UI login flow with cookie export. Verify no redirect before capturing.
- **Route inventory archetype flags:** tag routes where standard DOM/screenshot rules need care: `CANVAS_OPAQUE`, `IFRAME_BLOCKED`, `ANIMATED`, `VIRTUALIZED`, `SW_CACHED`, `MEDIA_OPAQUE`.

## Specialized Modes & Forensic Sweeps (Unified)

### A. Live-Production Black-Box Verification Mode
Use when asked for a strict live-site end-user pass without inspecting or editing code first:
- Test only the live production URL across three user contexts: **anonymous visitor**, **fresh signup**, and **existing account**.
- Refresh after every mutation to verify persistence.
- Enforce hard budgets so coverage beats depth: **3 attempts or >10 steps → mark `BLOCKED` and move on**; **>15 s submit hang → capture Network, mark `FAIL`, and move on**.
- Deliver a pass/fail/blocked workflow ledger backed by screenshots and animated flow `.mp4`/`.webm` clips.

### B. Mobile-First Forensic Safe-Area & Sibling Sweep
Whenever mobile layout, sticky bars, safe areas, or floating overlays break on one screen, sweep the whole repo for the same class before fixing:
- Grep for: `env\(safe-area-inset-(top|bottom)`, `fixed (top|bottom)-`, `sticky top-0`, `bottom-0`, `z-floating|z-overlay|z-modal|z-sheet|z-mini-player`, `shell-bottom-offset|bottom-nav-height`, `pb-|padding-bottom|calc\(`, `FAB|mini-player|sticky submit|support widget|promo banner`, `flex-wrap`, `TabsTrigger`.
- Fix shared primitives in order: (1) safe-area variables & shell spacing math → (2) bottom-clearance for nav/mini-player/sticky bars → (3) floating-layer offsets & collisions → (4) badge/pill/chip/tab/truncation primitives → (5) route-local issues.
- Verify on real animated mobile clips (including scroll and rotation/foldable posture changes via `xcrun simctl io booted recordVideo`, `scrcpy --record`, or Playwright mobile `recordVideo`) and state the explicit remaining unresolved count.

### C. Repo-Wide UI Optimization & Deletion-First Hardening
When improving an existing product UI across a repo:
- Preserve ~80% of the existing visual language, navigation structure, routes, controls, and business logic; never turn cleanup into a redesign rewrite.
- Grep risky global CSS drift before editing: `!important`, `position: fixed|sticky`, `z-index`, `100vh`, `overflow: hidden`, `.modal`, `.dialog`, `[role="dialog"]`; narrow or replace with shared tokens rather than adding new global overrides.
- **Deletion-first redundancy audit (`one concept = one decision surface`):** on conversion, pricing, and checkout flows, delete duplicate CTAs, repeated sticky/in-page checkout summaries, hero blocks repeating plan tables below, and cards adding no new decision before polishing styles.
