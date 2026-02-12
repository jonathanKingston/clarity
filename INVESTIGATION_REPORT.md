# Project Investigation Report: Microsoft Clarity

**Repository:** `microsoft/clarity`
**Version:** 0.8.54
**License:** MIT
**First commit:** 2020-04-30
**Total TypeScript LOC:** ~14,025
**Active development:** 447 commits since Jan 2024 (228 in 2024, 217+ in 2025 YTD)

---

## 1. Executive Summary

Microsoft Clarity is an open-source behavioral analytics library written in TypeScript. It instruments web pages to capture user interactions (clicks, scrolls, pointer movements, form inputs), DOM mutations, and performance metrics, then encodes and uploads telemetry data for server-side decoding and session replay visualization. This is the same codebase that powers Microsoft's hosted [Clarity](https://clarity.microsoft.com) product.

The project is organized as a Yarn workspaces monorepo managed by Lerna, containing four packages with a strict dependency chain: `clarity-js` -> `clarity-decode` -> `clarity-visualize` -> `clarity-devtools`.

Two stated design priorities: **privacy first** and **performance**.

---

## 2. Monorepo Architecture

### 2.1 Package Overview

| Package | Purpose | Published | Dependencies |
|---------|---------|-----------|--------------|
| **clarity-js** | Client-side instrumentation library injected into web pages | npm | None (standalone) |
| **clarity-decode** | Server-side decoder; reconstitutes raw token streams back into structured events | npm | clarity-js |
| **clarity-visualize** | Renders decoded data into pixel-perfect session replays in an iframe | npm | clarity-decode |
| **clarity-devtools** | Chrome DevTools extension for live session capture | Private | clarity-js, clarity-decode, clarity-visualize |

### 2.2 Dependency Chain

```
clarity-js (instrumentation)
    └── clarity-decode (decoding)
            └── clarity-visualize (replay rendering)
                    └── clarity-devtools (browser extension)
```

Changes to upstream packages require rebuilding dependents. The root `yarn build` drives Lerna to build all packages in topological order.

### 2.3 Build Toolchain

- **Bundler:** Rollup 3.x with TypeScript plugin
- **Language:** TypeScript 4.3.5, targeting ES5 with ES2017 lib
- **Module formats:** CJS, ESM, IIFE (minified via `@rollup/plugin-terser`)
- **Linter:** TSLint (deprecated; not migrated to ESLint)
- **Package manager:** Yarn 1.x with workspaces
- **Monorepo orchestration:** Lerna 8.x

### 2.4 Build Variants (clarity-js)

The `clarity-js` Rollup config produces **8 separate bundles** via alias-based tree-shaking:

| Bundle | Entry | Description |
|--------|-------|-------------|
| `clarity.js` / `clarity.module.js` | `src/index.ts` | Full CJS/ESM library |
| `clarity.min.js` | `src/global.ts` | Minified IIFE for script tags |
| `clarity.extended.js` | `src/global.ts` | Extended IIFE (full features) |
| `clarity.insight.js` | `src/global.ts` | Lightweight: strips layout tracking, interaction subsets, and performance modules via alias replacement |
| `clarity.performance.js` | `src/global.ts` | Performance-only: strips interaction, layout, diagnostics |
| `clarity.livechat.js` | `src/dynamic/agent/index.ts` | LiveChat agent integration |
| `clarity.tidio.js` | `src/dynamic/agent/index.ts` | Tidio agent integration |
| `clarity.crisp.js` | `src/dynamic/agent/index.ts` | Crisp agent integration |

The alias pattern (`@rollup/plugin-alias`) replaces module paths with blank/stub modules to produce smaller specialized bundles. This is an effective compile-time tree-shaking strategy.

---

## 3. clarity-js: Core Instrumentation (Deep Dive)

### 3.1 Module System

The library is organized into six functional domains, each following a consistent `start()/stop()` Module interface:

```
src/
├── core/          # Lifecycle, config, timing, task scheduling, event binding
├── data/          # Metadata, cookies, uploads, consent, encoding, compression
├── layout/        # DOM tracking, mutations, selectors, regions, shadow DOM
├── interaction/   # Click, scroll, pointer, input, clipboard, visibility
├── performance/   # PerformanceObserver, navigation timing, Web Vitals
├── diagnostic/    # Fraud detection, script errors, internal logging
├── insight/       # Lightweight snapshot mode (stub replacements for alias builds)
├── dynamic/       # Runtime module loading (chat agent integrations)
└── queue.ts       # Pre-initialization command queue (window.clarity())
```

### 3.2 Initialization & Lifecycle

1. **Queue phase** (`queue.ts` / `global.ts`): Before `clarity-js` is fully loaded, `window.clarity()` queues calls. The IIFE entry immediately calls `queue.process()`.

2. **Start** (`clarity.ts`): `core.check()` validates browser capabilities (MutationObserver, Promise, WeakMap, `Date.now`, `performance.now`) and checks `navigator.globalPrivacyControl`. If GPC is set, Clarity refuses to start. Then:
   - `core.config(userConfig)` applies overrides
   - `core.start()` initializes time, tasks, events, history
   - `data.start()` sets up metadata, cookies, user/session identity
   - Each module (`diagnostic`, `layout`, `interaction`, `performance`, `dynamic`) starts via `measure()` wrapper

3. **Pause/Resume**: External API for SPA frameworks to temporarily halt instrumentation during heavy DOM operations.

4. **Suspend/Restart**: Auto-suspends after inactivity timeout; rebinds to `mousemove`, `touchstart`, `resize`, `scroll`, `pageshow` to restart on next interaction.

5. **Stop**: Modules stop in reverse order; final upload dispatched via beacon.

### 3.3 DOM Tracking (`layout/`)

This is the most complex module (~2,200 LOC across 15 files):

- **DOM virtualization** (`dom.ts`): Maintains a parallel virtual DOM tree using `Map<number, Node>` and `WeakMap<Node, number>`. Every DOM node gets an integer ID. Tracks parent, children, previous sibling relationships, privacy metadata, region membership, and fraud IDs.

- **MutationObserver** (`mutation.ts`): Creates separate observers per document root and shadow DOM root. Mutations are queued with timestamps and processed asynchronously via the task scheduler. Features:
  - **Mutation throttling**: Tracks mutation signatures (selector + attribute + node names). After a configurable threshold, repeated mutations are throttled to prevent runaway DOM churn from overwhelming telemetry.
  - **History management**: Cleans up mutation history entries older than a time threshold or when count exceeds limits.
  - **CSS API proxying**: Overrides `CSSStyleSheet.prototype.insertRule/deleteRule` and `CSSMediaRule` equivalents to detect CSS-in-JS changes (styled-components pattern). Also hooks `Element.prototype.attachShadow`.

- **Privacy engine** (`dom.ts:privacy()`): Multi-level privacy classification per node:
  - `Privacy.None`: Full capture
  - `Privacy.Sensitive`: Default mode; redacts digits/emails in text but preserves structure
  - `Privacy.Text`: Masks all text with `•` placeholder
  - `Privacy.TextImage`: Masks text and strips image sources
  - `Privacy.Exclude`: Drops all content
  - `Privacy.Snapshot`: Replaces letters/digits with placeholder characters

  Privacy inheritance flows from parent to child. Explicit `data-clarity-mask` / `data-clarity-unmask` attributes override inheritance.

- **Selector generation** (`selector.ts`): Generates two selector variants (Alpha/Beta) per node, producing stable CSS-path-like identifiers for element targeting across session replay.

- **Custom elements** (`custom.ts`): Hooks `customElements.define()` to track web component registrations.

### 3.4 Data Pipeline (`data/`)

- **Cookie management** (`cookie.ts`): Manages `_clck` (user identity), `_clsk` (session), `_cltk` (tab) cookies. Implements root domain detection by walking hostname segments. Handles URL encoding/decoding for cross-browser compatibility.

- **Consent system** (`consent.ts`, `metadata.ts`): Supports multiple consent sources:
  - `ConsentSource.Implicit` (default)
  - `ConsentSource.GCM` (Google Consent Mode v2 via `window.google_tag_data.ics`)
  - `ConsentSource.APIv1` / `APIv2` (explicit API calls)
  - CMP integrations (Cookiebot, UserCentrics, CookieYes, etc.)

  Consent revocation triggers session restart with `config.track = false`, clearing cookies.

- **Upload** (`upload.ts`): Dual-transport strategy:
  1. **XHR** for normal payloads (with gzip compression via CompressionStream API)
  2. **`navigator.sendBeacon`** for final payload on page unload
  
  Retry logic: 1 retry on non-4XX failures. Switches to fallback URL on status 0 (CSP violations, Safari navigation cancellation). Progressive upload delay: starts at 100ms, increases with sequence number, caps at 30s.

- **Payload structure**: JSON with envelope (session metadata), analytics events, and playback events (DOM mutations, discovery). Playback bytes capped at 10MB per page. First payload capped at 1MB.

- **Compression** (`compress.ts`): Uses the Web Compression Streams API to gzip payloads client-side. Falls back to uncompressed string if unavailable.

- **Content scrubbing** (`scrub.ts`): Multi-strategy text sanitization:
  - `redact()`: Preserves word structure, replaces digits/emails with placeholder characters using Unicode property escapes (`\p{N}`, `\p{L}`)
  - `mask()`: Replaces all non-whitespace with `•`
  - `mangleToken()`: Fixed-length block masking for form inputs
  - `mangleText()`: Replaces text with base-36 length encoding

### 3.5 Interaction Tracking (`interaction/`)

- **Click** (`click.ts`): Captures coordinates (page-relative, adjusted for iframes), element box model, button type, trust flag (`isTrusted`), nearest anchor link, browsing context (`_blank`, `_self`, etc.), truncated text content, and element metadata (tag, class, id).
- **Input/Change**: Tracks form field changes with fraud checksum computation.
- **Pointer events**: Mouse/touch move, down, up with coordinate data.
- **Scroll/Resize**: Viewport dimension changes.
- **Clipboard**: Copy/cut/paste events.
- **Visibility**: Page visibility state changes.
- **Timeline**: Aggregated activity timeline.

### 3.6 Performance Tracking (`performance/`)

Leverages PerformanceObserver for:
- Navigation timing
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)
- First Input Delay (FID)
- Interaction to Next Paint (INP)
- Long Task detection (threshold: 30ms)
- Resource timing

### 3.7 Diagnostic Module (`diagnostic/`)

- **Fraud detection** (`fraud.ts`): Computes checksums of form field values using the custom hash function. Tracks `navigator.webdriver` for automation detection and iframe status.
- **Script error capture**: Global error handler with deduplication (max 5 per page).
- **Internal logging**: Error classification by code and severity.

### 3.8 Task Scheduler (`core/task.ts`)

Async cooperative task scheduler using `requestIdleCallback` (with `setTimeout` fallback). Tasks can be suspended and resumed. Priority system (Normal/High). Tracks execution cost metrics. Pause/resume support for SPA navigation optimization.

### 3.9 Dynamic Module Loading (`core/dynamic.ts`)

Server can instruct the client to load additional modules at runtime via upload response commands (`MODULE <url> <id>`). Creates `<script>` elements dynamically. Currently used for chat agent integrations (LiveChat, Tidio, Crisp).

### 3.10 Angular Zone.js Compatibility (`core/api.ts`)

Detects Zone.js (Angular) and uses `Zone.__symbol__()` to access native browser APIs outside of Zone's monkey-patching. Prevents inconsistent state in Angular SPAs.

---

## 4. clarity-decode: Server-Side Decoder

Single-responsibility package. Takes JSON-encoded payloads from `clarity-js` and decodes them into structured TypeScript interfaces. Key features:

- **Version compatibility check**: Requires exact major version match and minor version within +/- 1.
- **Event routing**: Switch statement maps 50+ event type codes to typed decoder functions across data, diagnostic, interaction, layout, and performance modules.
- **Backward compatibility**: Deprecated events (`Box`, `Connection`, `ImageError`) are silently no-op'd.

---

## 5. clarity-visualize: Session Replay

Instantiates a `Visualizer` class that:
- `setup()`: Configures a target iframe window for replay rendering
- `merge()`: Combines multiple decoded payloads into a unified timeline
- `dom()`: Applies DOM mutations to the replay iframe
- `render()`: Renders events at replay speed
- `clickmap()` / `scrollmap()`: Generates interaction heatmaps
- Handles localized masked-content placeholder images (SVGs in 13 languages)

---

## 6. clarity-devtools: Browser Extension

Chrome Manifest V3 extension with:
- **Content script** (`content.ts`): Injected into all HTTP/HTTPS pages
- **Background service worker** (`background.ts`): Message routing between content scripts and DevTools panel
- **DevTools panel** (`panel.ts`): Real-time session capture and replay with encoded/decoded/merged export modes
- **Popup** (`popup.ts`): Extension popup UI
- Port-based messaging with reconnection logic (max 5 retries, 200ms backoff)

---

## 7. Privacy & Security Analysis

### 7.1 Privacy Controls

| Mechanism | Implementation |
|-----------|---------------|
| **Global Privacy Control (GPC)** | `navigator.globalPrivacyControl` checked at startup; blocks initialization entirely |
| **Content masking** | Multi-level privacy engine (None/Sensitive/Text/TextImage/Exclude/Snapshot) |
| **Input masking** | All form inputs masked by default; input type whitelisting for checkboxes/radios |
| **HTML attribute masking** | `data-clarity-mask` / `data-clarity-unmask` for explicit per-element control |
| **CSS selector masking** | `config.mask[]` and `config.unmask[]` accept CSS selectors |
| **URL parameter dropping** | `config.drop[]` replaces query parameter values with `*na*` |
| **Cookie consent** | Multi-source consent integration (GCM v2, TCF, explicit API, CMP integrations) |
| **Blob URL handling** | Blob image sources replaced with `blob:` placeholder |
| **Electron URL handling** | `file:///` URLs replaced with `https://Electron` |

### 7.2 Security Observations

1. **No CSP nonce/hash support**: The library injects scripts via `document.head.appendChild(script)` in dynamic module loading, which will conflict with strict CSP policies.

2. **Prototype pollution surface**: The mutation module overrides `CSSStyleSheet.prototype.insertRule`, `CSSStyleSheet.prototype.deleteRule`, `CSSMediaRule` equivalents, `Element.prototype.attachShadow`, and `customElements.define`. These are stored in `window.clarityOverrides` and the originals are preserved, but this is a known anti-pattern for web compatibility.

3. **XHR with credentials**: Upload uses `xhr.withCredentials = true`, meaning session cookies are sent with telemetry uploads. This is intentional for server-side session correlation but has CORS implications.

4. **`eval`-adjacent pattern**: In `custom.ts`, the recent commit (head) introduced custom element detection. The commit message mentions "error handling and eval for class creation" - worth verifying no actual `eval` paths exist in production.

5. **Dynamic script injection** (`core/dynamic.ts`): Server responses can instruct the client to load arbitrary JavaScript via `MODULE <url>`. The URL comes from the upload endpoint's response body. If the upload endpoint is compromised or MITM'd, this becomes a script injection vector.

6. **Cookie scope**: Root domain detection walks the hostname and attempts to set cookies at each level, which is a broad scope approach. The `config.includeSubdomains` flag controls subdomain cookie sharing.

---

## 8. Testing Infrastructure

### 8.1 Test Framework

- **Playwright** (v1.57.0) for E2E and integration tests
- Configuration dynamically discovers test directories per package
- Browser: Chromium only

### 8.2 Test Coverage

| Test File | Package | Coverage |
|-----------|---------|----------|
| `test/masking.test.ts` | E2E | Privacy masking: default, strict, relaxed, mask-override modes |
| `test/bfcache.test.ts` | E2E | BFCache restoration triggers Clarity restart with diagnostic event |
| `packages/clarity-js/test/hash.test.ts` | clarity-js | Hash function unit tests |
| `packages/clarity-js/test/time.test.ts` | clarity-js | Time utility tests |
| `packages/clarity-js/test/consentv2.test.ts` | clarity-js | Consent v2 API tests |
| `packages/clarity-decode/test/decode.test.ts` | clarity-decode | Decoder integration tests |

**Coverage is minimal** relative to codebase size. The masking tests are the most comprehensive, exercising the full encode->decode pipeline. Most of the layout, interaction, performance, and diagnostic modules have no direct test coverage.

### 8.3 Test Approach

E2E tests use a pattern of:
1. Loading a test HTML file into Playwright
2. Injecting the built `clarity.min.js` via `setContent()`
3. Performing user actions (click, type, hover)
4. Waiting for payloads to accumulate
5. Decoding payloads with `clarity-decode` and asserting structure

---

## 9. CI/CD Pipeline

### 9.1 PR Checks (`.github/workflows/pr-check.yml`)

- **Trigger:** Pull requests to `master`
- **Steps:** checkout -> Node 22.17.0 -> `yarn install` -> `yarn build` -> Playwright chromium install -> `yarn test`
- **Permissions:** read-only contents

### 9.2 NPM Publish (`.github/workflows/npm-publish.yml`)

- **Trigger:** Push to `master` with changes to `packages/clarity-js/src/core/version.ts`
- **Currently disabled:** Build job has `if: false`
- **Would do:** Build -> test -> bundle size checks (<2% growth) -> publish clarity-js, clarity-decode, clarity-visualize to npm -> create git tag

### 9.3 Bundle Size Monitoring

`scripts/check-file-size.sh` compares current minified bundle size against a previous npm version. Fails if growth exceeds threshold (currently 2%). This is a critical guard given the project's bundle size priority.

### 9.4 Version Management

`scripts/bump-version.ts` orchestrates version bumps across:
- `packages/clarity-js/src/core/version.ts` (source of truth)
- All 4 `package.json` files
- `lerna.json`
- `packages/clarity-devtools/static/manifest.json`

Supports `--part=major|minor|patch` (default: patch).

---

## 10. Notable Technical Patterns

### 10.1 Command Queue Pattern
The `window.clarity()` function acts as a pre-initialization queue. Before the library loads, calls are buffered as `(window.clarity.q = []).push(arguments)`. On load, queued commands are replayed. Duplicate instance detection via `window.clarity.v`.

### 10.2 Cooperative Scheduling
The task system uses `requestIdleCallback` to avoid blocking the main thread. Tasks can be suspended mid-execution and resumed, enabling fine-grained control over instrumentation cost.

### 10.3 Hash Function
Custom DJB2-based hash (`core/hash.ts`) inspired by C# `GetHashCode`. Uses a pair of hash accumulators processing two characters per iteration. Configurable precision via modulo with power-of-2.

### 10.4 Alias-Based Bundle Splitting
Rather than conditional imports, the build system uses Rollup aliases to swap modules for blank stubs at compile time, producing specialized bundles without runtime branching overhead.

### 10.5 Mutation Throttling
Prevents DOM mutation storms (common with ad tech and animated UIs) from overwhelming the telemetry pipeline. Uses mutation signature tracking with configurable suspend thresholds and time-based history cleanup.

---

## 11. Potential Concerns & Technical Debt

| Area | Issue | Severity |
|------|-------|----------|
| **Linter** | TSLint is deprecated (EOL 2019). Should migrate to ESLint + typescript-eslint. | Medium |
| **TypeScript** | Pinned to 4.3.5 (2021). Current stable is 5.x with significant type safety improvements. | Medium |
| **Rollup** | Using Rollup 3.x; current stable is 4.x. | Low |
| **Test coverage** | Minimal test coverage for layout, interaction, performance, diagnostic modules. | High |
| **Circular dependencies** | Rollup config explicitly silences `CIRCULAR_DEPENDENCY` warnings across all builds. | Medium |
| **Prototype overrides** | Overriding `CSSStyleSheet.prototype`, `Element.prototype.attachShadow`, `customElements.define` could break third-party code. | Medium |
| **Dynamic module loading** | Server-controlled script injection via upload response is a supply-chain risk vector. | High |
| **NPM publish disabled** | The publish workflow's build job has `if: false`, suggesting manual or alternative publish process. | Low |
| **No git tags** | No release tags exist in the repository despite 54+ patch releases. | Low |
| **`window.clarityOverrides`** | Global namespace pollution; could collide with other scripts. | Low |

---

## 12. Codebase Metrics

| Metric | Value |
|--------|-------|
| Total TypeScript files | ~130+ |
| Total TypeScript LOC | ~14,025 |
| clarity-js source files | ~85 |
| clarity-decode source files | ~7 |
| clarity-visualize source files | ~9 |
| clarity-devtools source files | ~6 |
| Type definition files (`.d.ts`) | ~15 |
| Test files | 7 |
| Tracked events | 50+ event types |
| Metrics tracked | 39+ metric types |
| Dimensions tracked | 37+ dimension types |
| Consent sources | 15+ (including CMP integrations) |
| Build output bundles | 8 (clarity-js) + 3 (decode) + 3 (visualize) + devtools |
| Active contributors (2024+) | ~15 |
| Commits (2024-present) | 445+ |

---

## 13. Key Contributors (2024+)

| Contributor | Commits |
|-------------|---------|
| Sam Martin | 123 |
| nairmanu / Manu Nair | 99 |
| Muhammad AlAref | 31 |
| Zoe Yang | 28 |
| Inosa / ninosa | 32 |
| Abdelrahman Magdy | 37 |
| ender336 | 17 |
| Swaathee Radhakrishnan | 27 |

---

## 14. Summary

Microsoft Clarity is a well-structured, actively maintained behavioral analytics library with strong privacy controls and a performance-conscious architecture. The cooperative task scheduler, multi-level privacy engine, and alias-based bundle splitting are particularly well-engineered. The main areas for improvement are test coverage (currently minimal), toolchain modernization (TSLint -> ESLint, TypeScript 5.x), and the security implications of server-controlled dynamic module loading. The codebase is clean, consistently organized, and the monorepo structure with clear package boundaries makes it straightforward to navigate.
