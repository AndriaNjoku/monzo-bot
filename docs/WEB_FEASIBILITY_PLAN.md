# Local-First Web + BYOK AI Feasibility Plan

Status: **Research and architecture plan only** (baseline: `0.5.0-alpha.1`, commit `1948733`). No web runtime, build pipeline, or hosted backend is implemented by this document. All examples use strictly synthetic fixtures modeled on `demoWorkspace()`.

---

## 1. Executive Summary & Feasibility Verdict

**Verdict: High technical feasibility** for a static, local-first web application (Vite + React 19 + TypeScript SPA/PWA) that reuses **~3,884 lines (~85–90%) of the existing non-UI TypeScript codebase** (`src/domain/`, `src/ai/`, and `src/services/`) plus **~2,076 lines of pure TypeScript unit tests**.

The existing React Native rewrite already isolated platform integrations behind a single 17-method bridge (`src/platform/native.ts`, 90 LOC). Only **three files** outside the UI (`src/ai/providers.ts`, `src/services/drive.ts`, `src/services/runtime.ts`) import that bridge, and two of them (`providers.ts` and `drive.ts`) already accept injected transport functions.

### Key Architectural & Privacy Boundaries

1. **No backend financial database:** The web version remains strictly client-side and local-first. Static assets can be served from any static host (or run on `localhost`), with zero analytics, zero third-party CDNs, and zero hosted transaction storage.
2. **Honest browser security trade-offs vs Android:** A browser cannot match Android's hardware-backed Keystore isolation or `FLAG_SECURE`. Same-origin XSS or a malicious browser extension can read in-memory state and invoke WebCrypto APIs. The web design mitigates this via strict Content-Security-Policy (CSP), minimal dependencies, memory-only default BYOK keys, and an optional passphrase-derived local vault, while documenting browser limits transparently alongside [docs/PRIVACY.md](PRIVACY.md).
3. **CSV + Workspace JSON first, Google Sheets optional later:** Manual Monzo CSV export and Android-compatible workspace JSON import/export require zero OAuth registration and work 100% offline. Read-only Google Sheets discovery/import via Google Identity Services (GIS) is feasible as a later optional phase.
4. **No live Monzo API or autonomous actions:** Consistent with [docs/ASSISTANT_DIRECTION.md](ASSISTANT_DIRECTION.md), this plan does not add personal Monzo Developer API credentials, Open Banking integration, automatic payments, or background AI.

---

## 2. Codebase Reuse vs Rebuild Inventory

Audit of the `0.5.0-alpha.1` TypeScript source tree (~10,610 LOC total including tests):

| Path | LOC | Platform Imports | Classification | Reuse / Action Notes |
| --- | ---: | --- | --- | --- |
| `src/domain/hash.ts` | 117 | None | **Reuse verbatim** | Pure sync SHA-256 (`utf8`, `sha256`, `canonical`) for deterministic replay/source/revision hashes. |
| `src/domain/index.ts` | 1,625 | None | **Reuse verbatim** | Integer-pence `BigInt` math (`add`, `parseMoney`, `money`), `validateWorkspace`, `uniqueTransactions`, `overview`, `searchHistory`, `budgetStatus`, `assessTransaction`, `reviewFlags`, `parseDraft`, `reviewProposal`, `assessAffordability`, `applyProposal`, `proposalHash`, `sourceToken`, `workspaceRevision`, `demoWorkspace`. Modern browsers natively support `BigInt` and Unicode property regexes (`\p{Extended_Pictographic}`). |
| `src/domain/bills.ts` | 207 | None | **Reuse verbatim** | `readBillSettings`, `setBillEnabled`, `billCandidates`, `confirmBill`. Pure deterministic evidence scan. |
| `src/ai/tools.ts` | 565 | Transitive only (`./providers`) | **Reuse after DI split** | All 7 read-only tools (`TOOLS`), `toolSession`, opaque `ev_<nonce>_<idx>` refs, `refsIn`, `pointerWithRefs`. Becomes 100% platform-neutral once `providers.ts` drops its direct `native.ts` import. |
| `src/ai/index.ts` | 446 | Transitive only (`./providers`) | **Reuse after DI split** | `ask`, `preparePlan`, `grounded`, `prose` placeholder verification, 3-request / 8-tool bounds. Already accepts injected `transport?: Transport`. |
| `src/ai/providers.ts` | 465 | Line 1 (`../platform/native`) | **Reuse with thin split** | `PROVIDERS`, `validateCredentials`, `protocolRequest`, `protocolReply`, `complete` are pure TS. Move default `httpTransport` out of `providers.ts` into platform adapters (Android `device.providerRequest` vs Web fixed-origin `fetch`). |
| `src/services/drive.ts` | 426 | Line 2 (`../platform/native`) | **Reuse with thin split** | `discoverSheets`, `readSheet`, `rowsToTransactions`, `parseCsv` are pure TS and already accept `transport: GoogleTransport`. Move default `googleGet` out to platform adapters. |
| `src/services/runtime.ts` | 233 | Line 2 (`../platform/native`) | **Reuse via factory** | `safeData` credential firewall, `exclusive` queue, `epoch` / `currentRevision` optimistic concurrency, CSV vs JSON import, `authorized: false` and `companionBills.enabled: false` reset. Refactor singleton `runtime` into `createRuntime(adapter: PlatformAdapter)` and add pluggable cross-tab lock hook. |
| `src/ui/AiPrivacyConsent.tsx` | 110 | `./kit` only | **Extract logic / share** | Context-token invalidation and `reviewRef` stale-guard state machine are UI-framework-agnostic; extract into a headless hook or thin shared component. |
| `src/ui/BillReview.tsx` | 279 | `View` + `./kit` | **Extract logic / rebuild view** | Reuse confirmation/revision/error state machine; render with semantic web components. |
| `src/platform/native.ts` | 90 | `react-native` | **Replace with Web adapter** | Split the 17-method `AndroidDevice` contract into platform-neutral capability ports; keep Android implementation untouched and add `src/platform/web.ts`. |
| `src/ui/kit.tsx` | 384 | `react-native` | **Rebuild for Web** | Replace RN primitives (`Modal`, `Pressable`, `Switch`, `TextInput`, `StyleSheet`) with accessible HTML/CSS primitives (`<dialog>`, `<button>`, `<input>`, responsive layout) preserving the existing palette (`#183343`, `#F6F5F0`, `#FF7B6D`, `#CBE9DB`). |
| `App.tsx` | 3,019 | `react-native`, `safe-area-context` | **Decompose + rebuild views** | Extract platform-neutral controllers (`AiGuard` abort/epoch guard, provider session lifecycle, consent context-token derivation, form-save lock) into shared hooks; rebuild the 5 screens (`Home`, `Activity`, `Plan`, `Ask`, `Settings`) as modular web views with virtualized transaction tables. |
| `android/` Kotlin native layer | — | Android SDK | **Not reused on Web** | `PrivateStore.kt`, `PrivateHttp.kt`, `MonzoDeviceModule.kt`, `PrivateCheckIns.kt`, `BudgetWidget.kt` stay Android-only. Their security invariants serve as the specification for Web equivalents. |
| `__tests__/*.test.ts` (5 suites) | 2,076 | None / mocked bridge | **Reuse directly** | `domain.test.ts`, `bills.test.ts`, `ai.test.ts`, `drive.test.ts`, `runtime.test.ts` validate shared core invariants across both Android and Web builds. |

### Why Clean Vite + React 19 Web UI Beats `react-native-web`

- `App.tsx` targets **React Native 0.88.1 + React 19.3 + `react-native-safe-area-context` 5.5** and relies on `Alert.alert`, `AppState`, `FlatList`, `KeyboardAvoidingView`, `Modal`, and `Share`. `react-native-web` typically lags cutting-edge React Native releases and adds fragile shim layers.
- Desktop and mobile-web users benefit materially from native HTML semantics: drag-and-drop CSV upload, keyboard-accessible `<dialog>` consent sheets, responsive split layouts (e.g., transaction evidence beside Ask), and high-throughput DOM virtualization (`@tanstack/react-virtual` or lightweight fixed-row windowing) for up to 100,000 transactions.
- Keeping the UI thin while sharing 100% of `domain/`, `ai/`, and `services/` avoids coupling the web bundle to Metro/RN tooling and keeps the static web build small and auditable under strict CSP.

---

## 3. Target Architecture

### System Overview

```mermaid
flowchart TD
    subgraph SharedCore["Shared Pure-TS Core (zero react-native / DOM imports)"]
        Domain["domain/ (index, bills, hash)\nInteger-pence math, validation, budgets, bills"]
        AI["ai/ (index, tools, providers)\n7 read-only tools, JSON-pointer grounding, schemas"]
        Services["services/ (drive, runtime)\nCSV/Sheets parser, safeData firewall, revision guard"]
        Ports["platform/ports.ts\nStorage, Credential, Http, File, Lock, Auth interfaces"]
        Services --> Domain
        AI --> Domain
        Services --> Ports
        AI --> Ports
    end

    subgraph WebApp["Web Application (Vite + React 19 Static SPA / PWA)"]
        UI["Web UI Views\nHome · Activity (virtualized) · Plan · Ask · Settings"]
        Consent["Just-in-Time Consent & Payload Inspector\nContext-bound SHA-256 token"]
        Worker["Dedicated Web Worker\nCSV parse, workspaceRevision SHA-256, bill scan, toolSession"]
        WebAdapter["platform/web/\nIndexedDB + WebCrypto Vault · Web Locks + BroadcastChannel\nFixed-Origin Fetch · File Picker / Blob Export"]
        UI --> Consent
        UI --> Worker
        Worker --> SharedCore
        UI --> WebAdapter
        WebAdapter --> Ports
    end

    subgraph LocalBrowser["Browser Storage (On-Device Only)"]
        IDB[("IndexedDB\nmonzo-bot-local-v1\nEncrypted workspace + optional key slots")]
        Mem["In-Memory Session\nVault CryptoKey · BYOK API Key (default)\nGoogle OAuth Token (optional)"]
        WebAdapter --> IDB
        WebAdapter --> Mem
    end

    subgraph ExternalOptIn["External Origins (Explicit Per-Action Opt-In Only)"]
        OpenAI["api.openai.com\n/v1/chat/completions"]
        Anthropic["api.anthropic.com\n/v1/messages"]
        Google["googleapis.com\nDrive metadata + Sheets read-only"]
        WebAdapter -. "Per-request consent + BYOK key" .-> OpenAI
        WebAdapter -. "Per-request consent + BYOK key" .-> Anthropic
        WebAdapter -. "Optional Phase 4 OAuth" .-> Google
    end
```

### Platform Port Decomposition (`src/platform/ports.ts`)

Replace the monolithic `AndroidDevice` singleton (`src/platform/native.ts`) with narrow capability interfaces so optional capabilities are explicitly typed rather than throwing runtime `"Android only"` errors:

- **`WorkspaceStoragePort`**: `loadWorkspace(): Promise<string | null>`, `saveWorkspace(json: string): Promise<void>`, `deleteWorkspace(): Promise<void>`, `withExclusiveLock<T>(fn: () => Promise<T>): Promise<T>` (backed by `synchronized(LOCK)` on Android; `navigator.locks` + `BroadcastChannel` on Web).
- **`CredentialPort`**: `readProviderKey(provider)`, `saveProviderKey(provider, key)`, `forgetProviderKey(provider | 'all')`, `persistenceMode: 'hardware' | 'passphrase-vault' | 'memory-only'`.
- **`HttpPort`**: `providerRequest(provider, key, bodyJson, signal?)`, `googleRequest(url, token, signal?)`.
- **`FilePort`**: `importFile(): Promise<string>`, `exportWorkspace(json: string): Promise<void>`.
- **`GoogleAuthPort` (optional)**: `authorizeGoogle()`, `disconnectGoogle()`.
- **`DeviceExtrasPort` (optional)**: `recognizeSpeech?()`, `notificationStatus?()`, `configureNotifications?()`, `openCalendarDraft?()` (on Web, `openCalendarDraft` downloads a previewed `.ics` file with amounts off by default; speech and background notifications are omitted).

### Performance Architecture (100,000-Transaction Budget)

[CHANGELOG.md](../CHANGELOG.md) explicitly notes: *"Full-history operations can feel slow."* Several pure domain functions scan up to 100,000 transactions synchronously (`uniqueTransactions`, `overview`, `searchHistory`, `budgetStatus`, `reviewFlags`, `billCandidates`, `parseCsv`, and `workspaceRevision`, which runs pure-JS SHA-256 over canonical JSON).

- **Dedicated Web Worker:** Run `parseCsv`, `rowsToTransactions`, `workspaceRevision`, `overview`, `searchHistory`, `billCandidates`, `reviewFlags`, and `toolSession` in a dedicated Web Worker (`worker/domainWorker.ts`) so the main thread stays responsive during imports and filtering.
- **Virtualized Activity Table:** Render the full transaction history through row windowing (`~20–30` mounted DOM rows regardless of history size), preserving emojis, original currency evidence, and instant search without budget-date filtering.
- **Caching Derived Views by `workspaceRevision`:** Memoize `overview(w)` and normalized search index inside the Worker keyed by `workspaceRevision`, invalidating automatically on any workspace commit or `deleteAll()`.

### Feature Parity & Honest Degradations (Android vs Web)

| Capability | Android (`0.5.0-alpha.1`) | Web Feasibility Plan | Notes |
| --- | --- | --- | --- |
| Whole history, search, overrides, emojis | Implemented | **Full parity** | Virtualized DOM table + Worker search. |
| CSV import & plaintext JSON backup/restore | Implemented | **Full parity** | File Picker / drag-and-drop + Blob download; identical `Workspace` schema. |
| Budgets, cash context, commitments, proposals | Implemented | **Full parity** | Reuses `src/domain/index.ts` verbatim. |
| Opt-in local bill review | Implemented | **Full parity** | Reuses `src/domain/bills.ts` verbatim; resets to off on backup import. |
| BYOK Ask & AI Plan Preparation | Implemented | **Full parity (with CORS caveats)** | Same 7 read-only tools, grounding, consent; adds payload inspector. |
| Read-only Google Sheets discovery/import | Implemented | **Optional Phase 4** | Client-side GIS OAuth token in memory; requires Cloud Console JS origin config. |
| Calendar / Notes handoff | Native intents (`Share`, Calendar) | **Degraded (safe)** | Previewed `.ics` download (amounts off by default) & explicit copy/`.txt` export. |
| `FLAG_SECURE` screen/recents blocking | Implemented | **Unavailable in browsers** | Mitigate with privacy blur on `visibilitychange` + auto-lock; disclose honestly. |
| Private background check-ins & Home widget | WorkManager + AppWidget | **Omitted** | Static web apps lack reliable private background execution without push servers. |
| On-device voice recognition | Android on-device recognizer | **Omitted (typing only)** | **Do not use Web Speech API**: major browsers stream audio to cloud servers, violating [docs/PRIVACY.md](PRIVACY.md). |

### Static Hosting & Security Hardening

Because XSS on the web origin compromises all in-browser data, the static web host must ship strict security headers:

- `Content-Security-Policy`:
  - `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'none'; connect-src https://api.openai.com https://api.anthropic.com https://www.googleapis.com https://sheets.googleapis.com;`
  - (When deployed in strictly offline CSV-only mode without AI/Google, `connect-src 'none'` can be enforced.)
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: no-referrer`
- `Cross-Origin-Opener-Policy: same-origin`
- `Permissions-Policy: microphone=(), camera=(), geolocation=(), payment=()`
- **Zero third-party runtime scripts, analytics, external fonts, or CDN imports.** Pin exact dependency versions in `package-lock.json` and audit before every release.

---

## 4. Local-First Data Storage Design

### Storage Engine: IndexedDB (`monzo-bot-local-v1`)

`localStorage` is unsuitable: it is synchronous, string-only, and typically capped at ~5 MB, whereas Monzo exports allow up to 10 MB CSV / 30 MB workspace JSON / 100,000 transactions.

Use **IndexedDB** with two strictly isolated object stores, mirroring `PrivateStore.kt`:

1. **`workspace` store** (key: `'budget-state-v1'`):
   - Stores `{ version: 1, cipher: 'AES-GCM', kdf: 'PBKDF2-SHA256' | 'none', salt?: Uint8Array, iterations?: number, iv: Uint8Array(12), aad: 'monzobot-web-workspace-v1', ciphertext: Uint8Array, updatedAt: string }`.
   - Enforces the same **30 MB maximum state limit** (`MAX_STATE = 30 * 1024 * 1024`) before writing.
   - Uses a single IndexedDB `readwrite` transaction for atomic replacement (preventing torn writes, analogous to Android `AtomicFile`).
   - Runs `safeData()` credential-field rejection before serialization so API keys or OAuth tokens can never enter the workspace blob.
2. **`credentials` store** (keys: `'openai'`, `'anthropic'` — **unused in memory-only default**):
   - Only written if the user explicitly opts into remembering a key **and** has an active passphrase-protected local vault.
   - Each provider uses a distinct record and provider-bound AAD (`monzobot-credential-slot-v1\0<provider>\0web-idb`), capped at **4,124 bytes**, mirroring `PrivateStore.kt`.
   - Never included in workspace JSON exports or backup files.

### Encryption at Rest: Honest Two-Tier Design

Browsers do not provide an app-isolated hardware Keystore like Android Keystore. The web app must choose transparently between two modes and never overstate guarantees:

1. **Tier 1 — Passphrase-Encrypted Local Vault (Recommended default when persisting data):**
   - User creates a local vault passphrase on first persistence.
   - Derive a 256-bit non-extractable `AES-GCM` `CryptoKey` using WebCrypto `PBKDF2` (`SHA-256`, random 16-byte salt, ≥600,000 iterations — or Argon2id WASM if audited).
   - Keep the derived `CryptoKey` **only in Worker/page memory** while unlocked. Never store the passphrase or raw key material.
   - Auto-lock (zeroing state and dropping the `CryptoKey` reference) on manual **Lock**, configurable idle timeout (e.g. 15 min), or tab close.
   - **What it protects:** Offline inspection of browser profile files on disk and casual access on a shared OS account after locking.
   - **What it does NOT protect:** Active same-origin XSS or a malicious browser extension running while the vault is unlocked.
2. **Tier 2 — Ephemeral / Session-Only Mode (Zero persistence option):**
   - For users who want to analyse a CSV or Android backup JSON in the browser without leaving *any* record on disk: workspace lives purely in RAM and disappears completely on tab close or reload.
   - (An optional "Remember without passphrase" mode using a non-extractable IndexedDB `CryptoKey` is technically possible, but should be **disabled by default** or clearly warned as casual-inspection obfuscation only, since any script on the origin can call `crypto.subtle.decrypt()`.)

### Fail-Closed Corruption & Cross-Tab Concurrency

- **Fail-closed reads:** If an existing IndexedDB envelope is truncated, exceeds 30 MB, fails AES-GCM tag/AAD verification, or fails `validateWorkspace()`, the app **must refuse to overwrite or auto-reset it** (matching `PrivateStore.kt` line 57 and [docs/PRIVACY.md](PRIVACY.md)). Present recovery options: retry passphrase, export raw encrypted diagnostic state if desired, or explicitly confirm "Delete local workspace & keys".
- **Cross-tab safety (`navigator.locks` + `BroadcastChannel`):**
  - `src/services/runtime.ts` serializes edits with an in-memory promise chain (`exclusive()`) and checks `currentRevision` against stored data before saving.
  - Because users can open multiple browser tabs on the same origin, wrap every `load`/`save`/`deleteAll` in `navigator.locks.request('monzo-bot-workspace-v1', ...)` so two tabs cannot interleave read-modify-write cycles.
  - Broadcast `{ type: 'revision-changed' | 'vault-locked' | 'workspace-deleted', revision }` over `BroadcastChannel('monzo-bot-sync')` so other open tabs immediately invalidate stale forms, revoke active AI consent tokens, clear in-memory keys on lock/delete, and prompt reload before saving.

### Storage Durability & Android Portability

- Call `navigator.storage.persist()` when the user opts into persistent storage, and display `Persisted` vs `Best-effort (may be evicted by browser)` honestly in Settings (along with quota usage from `navigator.storage.estimate()`). Warn explicitly in Private/Incognito windows.
- **Bidirectional Android ↔ Web Portability:**
  - Export/import uses the exact `Workspace` JSON contract (`transactions`, `overrides`, `categoryEmojiOverrides`, `companionPlan`, `conversationBudgets`, `companionBills`).
  - Importing an Android backup into Web (or vice versa) automatically forces `authorized: false` and `companionBills.enabled: false` (preserving `confirmedCandidateIds`) via existing `runtime.ts` logic, and strips/rejects any credential fields via `safeData()`.
  - Manual CSV import replaces the active transaction set with the same explicit pre-replacement backup warning documented in [README.md](../README.md).

### Honest Threat Model Comparison (Android vs Web)

| Security Property | Android (`0.5.0-alpha.1`) | Local-First Web Plan | Residual Gap / Mitigation |
| --- | --- | --- | --- |
| At-rest confidentiality | Android Keystore hardware-backed AES-GCM (`noBackupFilesDir`) | IndexedDB AES-256-GCM with passphrase-derived key (or ephemeral RAM-only) | Relies on user passphrase strength; no OS hardware key binding. |
| Provider API key isolation | Separate Keystore aliases + AAD files; cleared on `AppState` blur | Memory-only by default; cleared on lock/hide/switch; optional passphrase-wrapped IDB slot | Never use `localStorage`/`sessionStorage` plaintext; clear on `visibilitychange`. |
| Code integrity / XSS | Signed APK, no remote code loading | Static bundle + strict CSP (`script-src 'self'`), zero third-party scripts | Browser extensions with host permissions can still inspect DOM/memory; disclose clearly. |
| Screen / shoulder surfing | `FLAG_SECURE` blocks screenshots & recents thumbnails | CSS privacy blur on `visibilitychange` + manual Lock button | Browsers cannot block OS screenshots; disclose honestly. |
| Storage durability | App-private files persist until uninstall | `navigator.storage.persist()` is advisory; browsers may evict under pressure | Surface durability badge + encourage deliberate local backup exports. |
| Concurrent access | Single Android process | Multiple tabs possible | Web Locks API + `BroadcastChannel` + `workspaceRevision` CAS check. |

---

## 5. BYOK AI "Ask" Feature Design (Web)

The existing `src/ai/` engine (`index.ts`, `tools.ts`, `providers.ts`) and `src/ui/AiPrivacyConsent.tsx` already implement an exceptionally strong privacy-first BYOK architecture. The web design **reuses this entire core** and adds browser-specific transport hardening and transparency controls.

### 5.1 Explicit User Consent Before Any Data Leaves the Device

1. **Zero network calls by default:** Selecting a provider, pasting an API key, changing a model ID, or typing a question makes **zero** HTTP requests.
2. **Two-step named consent gate (reusing `AiPrivacyConsent`):**
   - Toggling/clicking the consent control opens an accessible modal (`<dialog>`) titled **"Before using `<Provider>` (`<host>`)"**.
   - The modal explicitly states:
     - Destination origin (`api.openai.com` or `api.anthropic.com`) and that the user's own API key authenticates directly and incurs charges on their provider account.
     - Exact data categories eligible to be sent: the typed question as written, reference date (`today`), source retrieval timestamp (`lastSync` or `unknown`), and bounded read-only tool results (individual transaction amounts/dates, spending totals, budgets, reported balance/reserve, commitment amounts/due dates).
     - Explicit status of the separate **"Share merchant, category and plan labels"** toggle (**OFF by default**).
     - Provider training/retention disclaimer (no zero-retention guarantee claimed by Monzo Bot) and explicit statement that **no payments, bank writes, or budget mutations** can occur.
   - Clicking **"Continue with `<Provider>`"** ONLY unlocks the separate **"Ask `<Provider>` with local evidence"** button. It sends nothing and saves no key. Clicking **Cancel** or pressing `Escape` leaves processing disabled.
3. **Context-bound consent revocation token:**
   - Reuse the exact `sha256` context token formula from `App.tsx`:
     ```ts
     sha256(JSON.stringify([
       provider, key, model, remember, question, labels, workspaceRevision, today
     ]))
     ```
   - Editing the question, switching providers, toggling label sharing, changing the key/model, modifying any workspace record (or receiving a `BroadcastChannel` revision update from another tab), or crossing midnight **immediately revokes consent** and closes any open consent dialog.
4. **Web transparency upgrade — Pre-send Summary & Post-send Audit Drawer:**
   - Before clicking Ask, users can expand **"Inspect allowed tools & redaction rules"** inside the consent sheet to see the exact 7 read-only tool names and current redaction status.
   - After an Ask turn completes, render a collapsible, in-memory-only **"Data sent in this request"** drawer displaying the exact tool calls and JSON tool payloads transmitted to the provider (with API keys never present). This makes data-minimisation directly verifiable by the user without logging anything to disk.

### 5.2 Bounded, Read-Only Tools Only & Local Evidence Grounding

All tool execution stays 100% local (inside the Web Worker) using `src/ai/tools.ts` and `src/ai/index.ts`:

| Tool Name | Read-Only Scope & Bounds | Redaction When `labels: false` (Default) |
| --- | --- | --- |
| `summarize_transactions` | Aggregate GBP-pence debits/credits, Pot count, future-row count, up to 80 opaque `evidenceRefs` for date range `[from, to]`. | Contains no labels; numeric totals & opaque refs only. |
| `browse_transactions` | Paged imported rows: `offset` 0–50,000, **`limit` 1–20**; flags `internalMovement` & `recordedDateInFuture`. | Omits `name`, `category`, `type`; sends only `ref`, `date`, `amountPence`, flags. |
| `assess_transaction` | Budget impact for **one** previously issued opaque `ref` (`ev_<nonce>_<idx>`). Rejects unissued/raw IDs. | Omits merchant `name` and budget/transaction `category`. |
| `category_totals` | Top **20** categories by gross debit pence + separate credits + up to 20 refs each. | Replaces category names with `Category 1`, `Category 2`, ... |
| `budget_status` | Up to **30** user budgets (limit, spent, credits, remaining, `remainingIsCash: false`). | Replaces category names with `Budget 1`, `Budget 2`, ... |
| `planning_context` | Reported balance/date (`balanceVerifiedByBank: false`), reserve, completeness flag, up to **30** commitments. | Omits commitment `name` labels; keeps amounts, due dates, confirmation flags. |
| `review_payments` | Up to **12** duplicate-like, recurring-looking, or unusually large debit review candidates (`confirmedFraud: false`). | Omits merchant `name`; keeps amounts, dates, kind, opaque `evidenceRefs`. |

**Hard execution ceilings (enforced in `src/ai/index.ts` and `src/ai/providers.ts`):**

- Max **3 model requests** per Ask turn; max **8 local read-only tool calls**; **0 automatic retries**.
- Max **256 KB** outbound request body; max **128 KB** inbound response body.
- Max **4 KB** per tool-call argument payload; max **24 KB** per tool result JSON.
- Output caps: OpenAI `max_completion_tokens: 800`, `store: false`, `response_format: { type: 'json_object' }`; Anthropic `max_tokens: 800`.
- **Zero write tools:** No tool can mutate budgets, commitments, transactions, storage, calendars, or external services.
- **Local JSON-pointer grounding (`grounded()` & `prose()`):** The model must return `{ interpretation, facts: [{ toolCallId, path }], evidenceRefs, nextSteps }`. Free text outside `{{fact:N}}` placeholders is **rejected** if it contains any digit (`0–9`), currency symbol (`£$€¥`), or banned claim (`confirmed bill`, `confirmed fraud`, `guaranteed`, `can afford`, `available balance`, `i paid`, etc.). Every displayed number or date is resolved locally from the verified tool output JSON pointer.

### 5.3 Data-Minimisation Matrix

| Data Field | Default (`labels: false`) | Opt-in (`labels: true`) | Hard-Excluded (Never in Tool Results) |
| --- | :---: | :---: | :---: |
| Typed user question (≤2,000 chars) | Sent as written | Sent as written | — |
| Reference day (`today`) & `lastSync` timestamp | Sent | Sent | — |
| Integer-pence amounts, dates, counts, boolean flags | Sent (bounded by tool) | Sent (bounded by tool) | — |
| Opaque per-session refs (`ev_<nonce>_<idx>`) | Sent | Sent | — |
| Merchant name, category, transaction type, plan/commitment labels | **Withheld** | Sent (truncated ≤120/80 chars; Pots stay anonymized as `Internal movement`) | — |
| Raw Monzo `Transaction ID`, `Notes and #tags`, `Address`, `Receipt`, `Pot` names, extra CSV columns | **Never sent** | **Never sent** | **Always excluded** |
| API keys, OAuth tokens, vault passphrase | **Never sent in prompt/body** | **Never sent in prompt/body** | **Always excluded** (`encoded.includes(key)` fails closed) |

*(Note: AI Plan Preparation — `preparePlan()` in `src/ai/index.ts` — uses a separate consent gate and sends only the typed planning message, reference date, and extraction instructions, with **zero** imported transactions, budgets, or tools.)*

### 5.4 Web Fixed-Origin Transport, CORS & Key Hygiene

`PrivateHttp.kt` enforces strict transport invariants on Android that browser `fetch()` does not enforce by default. The Web `HttpPort` adapter must replicate every invariant explicitly:

1. **Fixed-origin allowlist:** Only `https://api.openai.com/v1/chat/completions` and `https://api.anthropic.com/v1/messages` are permitted; reject any other URL before calling `fetch`.
2. **No redirects, cookies, caching, or referrer leakage:**
   ```ts
   fetch(endpoint, {
     method: 'POST',
     headers,
     body: encoded,
     redirect: 'error',      // Matches PrivateHttp.kt instanceFollowRedirects = false
     credentials: 'omit',
     cache: 'no-store',
     referrerPolicy: 'no-referrer',
     signal: combinedSignal, // User AbortController + 30s timeout
   });
   ```
3. **Streamed response byte bounding (before JSON allocation):** Never call `response.text()` or `response.json()` directly. Check `Content-Length` if exposed by CORS, then read via `response.body.getReader()`, aborting immediately if accumulated bytes exceed `128,000` bytes (AI) or `10,485,760` bytes (Google).
4. **Anthropic & OpenAI Browser CORS Realities:**
   - **OpenAI:** Historically permits direct browser CORS requests to `api.openai.com/v1/chat/completions`, subject to provider policy changes.
   - **Anthropic:** Direct browser requests to `api.anthropic.com/v1/messages` require the explicit CORS opt-in header `'anthropic-dangerous-direct-browser-access': 'true'`. Add this header **only inside the Web transport adapter** (keep `src/ai/providers.ts` and Android `PrivateHttp.kt` unchanged). Also verify the `anthropic-version` header (`2026-10-21` in current source) against Anthropic's live API during live-provider acceptance.
   - **CORS Fallback Boundary:** If a provider tightens browser CORS or a corporate firewall blocks direct calls, surface an honest actionable error — **never** route user API keys or financial data through a hosted third-party proxy. An optional documented **local-only loopback relay** (`127.0.0.1` script run on the user's own machine) can be offered as an advanced opt-in escape hatch without introducing hosted infrastructure.
5. **BYOK API Key Hygiene on Web:**
   - **Phase 1 / Default:** Keys live strictly in JS/Worker memory for the active session, cleared on tab close, provider switch, manual **Forget key**, or idle/visibility lock.
   - **Optional persistence:** Only available when Passphrase Vault encryption is enabled; stored in the separate `credentials` IndexedDB store with provider-bound AAD.
   - **DOM input hardening:** `<input type="password" autoComplete="off" spellCheck={false} data-1p-ignore data-lpignore="true" />` and never render keys into logs, error messages, URLs, or telemetry.

### 5.5 End-to-End Synthetic Fixture Walkthrough

Using strictly synthetic records modeled on `demoWorkspace()` (`today = "2026-12-14"`, `lastSync = "2026-12-14T09:00:00Z"`):

**Synthetic Local Workspace Excerpt (never leaves device raw):**
```json
{
  "transactions": [
    {
      "id": "synthetic-demo-0",
      "date": "2026-12-07",
      "name": "Example market",
      "category": "Groceries",
      "type": "Card payment",
      "amount": -3245,
      "raw": { "Emoji": "🛒", "Notes and #tags": "Synthetic demonstration only", "Address": "1 Example High St" }
    },
    {
      "id": "synthetic-demo-5",
      "date": "2026-12-12",
      "name": "Example savings pot",
      "category": "Savings",
      "type": "Pot transfer",
      "amount": -25000,
      "raw": { "Emoji": "🐖", "Notes and #tags": "Synthetic demonstration only" }
    }
  ]
}
```

**Step 1 — User asks:** `"How does my recent spending fit my budgets?"` with provider `OpenAI` and `Share merchant, category and plan labels = OFF`.

**Step 2 — Consent gate:** User reviews modal naming `OpenAI (api.openai.com)`, confirming labels are OFF, clicks **Continue with OpenAI**, then clicks **Ask OpenAI with local evidence**.

**Step 3 — Bounded Local Tool Execution (`budget_status`):**

- **With `labels: false` (default — sent to provider):**
  ```json
  {
    "tool": "budget_status",
    "sourceRetrievedAt": "2026-12-14T09:00:00Z",
    "sourceCoverage": "unknown",
    "bankDataVerified": false,
    "scope": { "observedThrough": "2026-12-14", "fullImportedHistoryAvailable": true },
    "totalBudgets": 1,
    "budgets": [
      {
        "budgetIndex": 0,
        "category": "Budget 1",
        "from": "2026-12-01",
        "to": "2026-12-31",
        "limitPence": 20000,
        "spentPence": 3245,
        "creditsPence": 500,
        "remainingPence": 16755,
        "essentialByUser": true,
        "remainingIsCash": false,
        "evidenceRefs": ["ev_demo9abc12_0"]
      }
    ]
  }
  ```
  Notice: `"Example market"`, `"Groceries"`, `"synthetic-demo-0"`, `"Notes and #tags"`, `"Address"`, and `"Example savings pot"` are **completely absent**.

- **Difference if `labels: true` (explicit opt-in):** `"category": "Groceries"` replaces `"Budget 1"`. Even with labels ON, `"synthetic-demo-0"`, `"Notes and #tags"`, `"Address"`, and Pot names remain hard-excluded.

**Step 4 — Model Structured JSON Reply (validated locally by `grounded()`):**
```json
{
  "interpretation": "In your imported history for {{fact:0}} through {{fact:1}}, recorded spending against {{fact:2}} is {{fact:3}} out of {{fact:4}}, leaving {{fact:5}} of budget allocation (not verified cash).",
  "facts": [
    { "toolCallId": "call_synth_1", "path": "/budgets/0/from" },
    { "toolCallId": "call_synth_1", "path": "/budgets/0/to" },
    { "toolCallId": "call_synth_1", "path": "/budgets/0/category" },
    { "toolCallId": "call_synth_1", "path": "/budgets/0/spentPence" },
    { "toolCallId": "call_synth_1", "path": "/budgets/0/limitPence" },
    { "toolCallId": "call_synth_1", "path": "/budgets/0/remainingPence" }
  ],
  "evidenceRefs": ["ev_demo9abc12_0"],
  "nextSteps": [
    "Refresh your export before relying on these totals, as bank coverage is unknown."
  ]
}
```

**Step 5 — Locally Rendered Output:**
> **AI interpretation:** In your imported history for 2026-12-01 through 2026-12-31, recorded spending against Budget 1 is £32.45 out of £200.00, leaving £167.55 of budget allocation (not verified cash).

Every figure is formatted locally from integer pence via `grounded()`; if the model had written `"£32.45"` directly in prose or cited an unissued ref, `grounded()` would reject the entire response with zero side effects.

---

## 6. Effort Estimates & Risk Register

### Effort Estimate (1 Senior TypeScript/Web Engineer)

| Phase | Scope | Estimated Effort | Confidence |
| --- | --- | --- | --- |
| **Phase 0** | Extract `PlatformAdapter` ports, decouple `providers.ts` / `drive.ts` / `runtime.ts` from `react-native`, verify all 238 existing tests pass | 2–3 days | High |
| **Phase 1** | Local-first Web MVP (Vite + React 19): IndexedDB + passphrase WebCrypto vault, Web Locks + `BroadcastChannel`, CSV/JSON import/export, `Home` + virtualized `Activity` + `Settings` | 5–7 days | High |
| **Phase 2** | Dedicated Web Worker offloading (100k-row perf) + `Plan` screen (budgets, cash context, commitments, offline conversational proposals, opt-in `BillReview`) | 4–6 days | High |
| **Phase 3** | BYOK AI `Ask` & `preparePlan` on Web: fixed-origin `fetch` adapter, Anthropic/OpenAI CORS validation, two-step consent modal, payload audit drawer, key lifecycle | 4–6 days | Medium-High |
| **Phase 4** | Optional read-only Google Sheets GIS OAuth, PWA offline manifest/service worker (static assets only), `.ics` export, security & live acceptance checklist | 4–6 days | Medium |
| **Total** | **Core Offline Web + BYOK AI (Phases 0–3)** / **With Optional Sheets & PWA (Phases 0–4)** | **15–22 days** / **19–28 days** | — |

### Risk Register

| Risk | Likelihood | Impact | Mitigation |
| --- | :---: | :---: | --- |
| **Anthropic/OpenAI browser CORS or API version drift** (`anthropic-dangerous-direct-browser-access`, `anthropic-version`, deprecated `gpt-4.1-mini`) | Medium | High | Keep provider headers isolated in Web adapter; make model IDs user-editable (already built); test live providers only in explicit manual acceptance; document optional localhost loopback relay if CORS tightens (never a hosted proxy). |
| **XSS or malicious browser extension reading unlocked vault / BYOK key** | Low–Med | Critical | Strict CSP (`script-src 'self'`, `connect-src` allowlist), zero third-party scripts, minimal npm graph, memory-only default BYOK keys, auto-lock on idle/hide, honest privacy notice explaining browser extension limits. |
| **Cross-tab race conditions or browser storage eviction causing data loss** | Medium | High | `navigator.locks` + `BroadcastChannel` + `workspaceRevision` CAS check; call `navigator.storage.persist()`; surface durability status and prompt regular local backups; fail closed on corrupt envelopes. |
| **Main-thread UI freeze on 50k–100k transactions** (`parseCsv`, `workspaceRevision` SHA-256, search) | High | Medium | Offload parsing, hashing, search, bill scan, and `toolSession` to a Web Worker; virtualize the `Activity` list; cache derived views by revision. |
| **Android ↔ Web schema or validation drift** | Medium | High | Single shared pure-TS core imported by both RN and Vite builds; run shared Jest/Vitest contract tests in CI covering identical synthetic fixtures and round-trip JSON compatibility. |
| **Google OAuth origin/verification friction on Web** | High | Low–Med | Keep CSV + workspace JSON as the first-class offline workflow (Phase 1); treat Google Sheets OAuth as strictly optional Phase 4 (usable in Google Cloud "Testing" mode for owner/personal accounts without public verification). |
| **Accidental privacy regression via browser APIs** (e.g. Web Speech cloud audio, autofill caching keys, Service Worker caching API responses) | Medium | High | Omit Web Speech API entirely; set `cache: 'no-store'` and never intercept external API origins in Service Worker; disable password-manager autofill on API key inputs; add automated unit tests for transport & redaction boundaries. |

---

## 7. Sequenced Implementation Plan

Each phase is shippable independently and preserves Android compatibility (`org.monzobot.app` signing, `PrivateStore.kt` envelopes, and all existing tests).

### Phase 0 — Core Decoupling & Port Contracts (Prerequisite)
- **Changes:**
  - Introduce `src/platform/ports.ts` splitting `AndroidDevice` into typed capability ports.
  - Keep `src/platform/native.ts` implementing those ports for Android with zero behavioral change.
  - Remove direct `../platform/native` imports from `src/ai/providers.ts`, `src/services/drive.ts`, and `src/services/runtime.ts` (export `createRuntime(ports)` and pass transport explicitly from platform entrypoints).
  - Verify `src/domain/`, `src/ai/`, and `src/services/` compile under a strict browser-compatible `tsconfig.core.json` with zero `react-native` types.
- **Exit Gate:** All 238 existing synthetic tests, `npm run typecheck`, `npm run lint`, and Android unit tests pass unchanged.

### Phase 1 — Offline Local-First Web MVP (Zero Network)
- **Changes:**
  - Scaffold `web/` with Vite + React 19 + TypeScript importing the shared core directly.
  - Implement `IndexedDB` vault (`monzo-bot-local-v1`), optional passphrase WebCrypto AES-256-GCM encryption + ephemeral RAM-only mode, `navigator.locks` + `BroadcastChannel` cross-tab sync, and fail-closed error recovery.
  - Implement browser File Picker / drag-and-drop CSV & workspace JSON import and Blob download export (preserving `safeData()` and `authorized: false` / `companionBills.enabled: false` resets).
  - Build semantic web UI for `Home` (overview + synthetic demo loader), `Activity` (virtualized full history + search + category/emoji overrides), and `Settings` (vault lock, persistence status, import/export, nuke local data).
  - Deploy/serve with strict `connect-src 'none'` CSP for this zero-network phase.
- **Exit Gate:** Automated synthetic tests for IndexedDB encryption/fail-closed corruption, cross-tab lock conflict rejection, Android ↔ Web workspace JSON round-trip, and 50,000-row synthetic CSV load performance.

### Phase 2 — Web Worker Offloading & Full Planning Parity
- **Changes:**
  - Move `parseCsv`, `workspaceRevision`, `overview`, `searchHistory`, `budgetStatus`, `reviewFlags`, and `billCandidates` into a dedicated Web Worker with revision-keyed caching.
  - Build Web `Plan` screen: budgets, dated user-reported balance/reserve, commitments, offline conversational proposals (`parseDraft` → `reviewProposal` → `assessAffordability` → `applyProposal`), and opt-in `BillReview`.
  - Add previewed `.ics` calendar draft download (amounts excluded by default) as the safe web replacement for Android calendar/share intents.
- **Exit Gate:** Synthetic test suite verifying stale-review/replay rejection, bill confirmation invariants, and responsive UI (<50 ms main-thread frame time) on a 100,000-row synthetic dataset.

### Phase 3 — BYOK AI "Ask" & Plan Preparation on Web
- **Changes:**
  - Implement Web `HttpPort` (`fetch` with fixed-origin allowlist, `redirect: 'error'`, `credentials: 'omit'`, `cache: 'no-store'`, streamed 128 KB byte reader, 30 s timeout + `AbortController`, and Web-only Anthropic CORS header).
  - Update CSP `connect-src` strictly to `https://api.openai.com https://api.anthropic.com`.
  - Build Web `Ask` screen and AI Plan Preparation flow reusing `src/ai/index.ts` and `src/ai/tools.ts` (executed inside the Web Worker), with two-step `<dialog>` consent, SHA-256 context-token revocation, memory-only default BYOK keys, optional passphrase-wrapped key slots, and the in-memory **"Data sent in this request"** audit drawer.
- **Exit Gate:** Fake-fetch unit & integration tests verifying: zero requests before Send, redirect rejection, >128 KB truncation/abort, key-in-payload rejection, consent revocation on any input/tab change, `labels: false` redaction, and grounded `{{fact:N}}` rejection on invented figures. Separate manual live-provider check documented before any public release (per [docs/VERSIONING.md](VERSIONING.md)).

### Phase 4 — Optional Read-Only Google Sheets & PWA Hardening
- **Changes:**
  - Add optional Google Identity Services (GIS) read-only token client (`drive.metadata.readonly` + `spreadsheets.readonly`, token held in memory only) wired into `discoverSheets` / `readSheet` via Web `HttpPort` (10 MB streamed bound).
  - Add static-asset-only PWA manifest & Service Worker (explicitly bypassing/never caching external API origins or IndexedDB secrets).
  - Complete security review, third-party license audit, and release documentation aligned with [docs/VERSIONING.md](VERSIONING.md).
- **Exit Gate:** Manual owner acceptance for GIS OAuth consent/disconnect, offline PWA reload with synthetic workspace, and CSP header audit across Chromium, Firefox, and Safari.
