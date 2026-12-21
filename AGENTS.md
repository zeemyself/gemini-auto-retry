# AGENTS.md

Guidance for AI coding agents working in `gemini-auto-retry`.

## What This Extension Does

**Gemini Auto-Retry** (Manifest V3, v2.1.0) automatically retries Google Gemini (`https://gemini.google.com/*`) prompts when Gemini hits errors, rate limits, or refusal messages — including when the Gemini tab is unfocused, minimized, occluded, or in the background.

It does **not** use `chrome.debugger` (removed in v2.0.0 to eliminate the persistent debugging banner, DevTools conflicts, and always-on 60fps CDP focus emulation). Deep-dive background is in [`background.md`](background.md).

## Architecture (Three Contexts)

No build step or bundler — Chrome loads these files directly via [`manifest.json`](manifest.json).

| File | Context | Responsibility |
| --- | --- | --- |
| [`background.js`](background.js) | MV3 Service Worker | Tracks browser tab/window state (`!tab.active \|\| win.state === 'minimized' \|\| !win.focused`), manages `autoDiscardable`, keeps a `0.5`-min `chrome.alarms` watchdog (`gar-keepalive-watchdog`), and sends adaptive heartbeats scaled by `backgroundMode` (`MODE_HEARTBEAT_MS`: `lowest` = `1000`/`3000ms`, `low` = `500`/`2000ms`, `medium`/`high` = `150`/`1000ms`; stopped when all Gemini tabs are active & focused). |
| [`content.js`](content.js) | Isolated World (`document_end`) | Turn-scoped error detection (latest `<model-response>` after latest `<user-query>`, plus snackbars/alerts), cooldown wakeup logic (`FAST_RETRY_COOLDOWN_MS = 1500`, `FALLBACK_COOLDOWN_MS = 8000`, `MAX_STREAM_HOLD_MS = 45000`, `BOOST_WINDOW_MS = 10000`), W3C pointer+mouse+focus+click sequence (`robustClick`), WebLock freeze immunity (`navigator.locks`), demand-driven loopback WebRTC (`RTCPeerConnection` + `RTCDataChannel`, no media tracks) while hidden, retry countdown widget, 500ms debounced `MutationObserver` + 4s fallback scan, and 5s `[Auto-Retry][hidden]` console diagnostics. |
| [`content.css`](content.css) | Isolated World CSS | Styles for `#ai-auto-retry-widget` (only mounted during a retry countdown and removed immediately after). |
| [`page-visibility.js`](page-visibility.js) | `MAIN` World (`document_start`) | Visibility/focus spoofing, unthrottled short timers (`<= 5000ms`), profile-driven (`BACKGROUND_PROFILES`) `requestAnimationFrame` pumping with on-demand catch-up bursts, finite animation settling, `WeakRef`-backed `IntersectionObserver`/`ResizeObserver` hidden fallbacks, and read-only `StreamGenerate` `fetch`/`XHR` lifecycle tracking (`activeStreams`). |
| [`popup.html`](popup.html), [`popup.js`](popup.js), [`popup.css`](popup.css) | Extension Popup | Settings (`enabled`, `delaySeconds`, `maxRetries`, `infiniteRetries`, `backgroundKeepAlive`, `backgroundMode`, `customErrorPatterns`), retry stats, and live keep-alive status. |

**Cross-context messaging:**
- `background.js` ↔ `content.js`: `heartbeat` runtime port (`BG_STATE`, `TICK`, `PONG`, `ACTIVITY`, `START`, `STOP`).
- `content.js` ↔ `page-visibility.js`: window `CustomEvent`s / `Event`s (`gar:config`, `gar:bg-state`, `gar:tick`, `gar:flush-now`, `gar:gen-state`, `gar:visibility`, `gar:stats`).

## Why Hidden/Focus Spoofing Is Required

Do **not** remove or weaken visibility/focus spoofing in [`page-visibility.js`](page-visibility.js):

1. **Generated results won't display when unfocused:** Gemini's frontend checks Page Visibility and focus state. Without spoofing `document.hidden = false`, `webkitHidden = false`, `visibilityState = 'visible'`, `webkitVisibilityState = 'visible'`, and `document.hasFocus() = true` (plus blocking `visibilitychange` / `webkitvisibilitychange` / window `blur` while backgrounded), **generated results do not display at all when the tab is not in focus**.
2. **Angular Material menu survival:** Null-target `blur` and `focusout` events inside `.cdk-overlay-pane` / `[role="menu"]` are blocked while backgrounded so Gemini's **Redo → "Try again"** popup menu does not dismiss before `robustClick()` clicks it.
3. **Keep it gated on `keepAliveEnabled`:** All five `Document.prototype` overrides check `keepAliveEnabled` (default `true` at `document_start`) and delegate back to the saved native getters/method when `Background Keep-Alive` or the extension is disabled. Keep that gating intact so turning keep-alive off genuinely disables spoofing.

## Hidden-Tab `rAF` Throttling & GPU Usage Trade-Offs

Earlier versions (`v2.0.0`) ran continuous **60fps** `MessageChannel` `rAF` catch-up bursts (`FRAME_MS = 1000 / 60`, up to `MAX_BURST_FRAMES = 120`) throughout the entire generation stream whenever native `rAF` paused in a hidden tab, registered/cancelled `nativeRAF` on every queued callback, and ran `settleAnimations()` / `scheduleFallbackFlush()` even on visible unfocused windows where native `rAF` was still ticking. That kept Gemini's streaming animations/UI work firing constantly and drove **~35% GPU usage** while a prompt was running (dropping immediately when generation finished).

Those parameters are now configurable via the 4-step **Background Aggressiveness** slider (`backgroundMode`: `'lowest' | 'low' | 'medium' | 'high'`, default `'medium'`), mapped to `BACKGROUND_PROFILES` in [`page-visibility.js`](page-visibility.js) and `MODE_HEARTBEAT_MS` in [`background.js`](background.js):

| Mode | Streaming / Idle `rAF` | `onStreamEnd` Burst | `gar:flush-now` Burst | Max Burst Frames | Observer Poll | `settleAnimations` when unstalled | Heartbeat (`fast` / `idle`) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `lowest` *(experimental `!`)* | `2000ms` (~0.5fps) / `4000ms` (~0.25fps) | **Off** | `500ms` window | `15` | `2000ms` (coalesced) | No | `1000ms` / `3000ms` |
| `low` | `1000ms` (~1fps) / `2000ms` (~0.5fps) | On (`1000ms`) | `1000ms` window | `30` | `1000ms` (coalesced) | No | `500ms` / `2000ms` |
| `medium` *(default, `v2.0.1` ~10% GPU)* | `250ms` (~4fps) / `500ms` (~2fps) | On (`2000ms`) | `2000ms` window | `60` | `250ms` (coalesced) | No | `150ms` / `1000ms` |
| `high` *(old `v2.0.0` ~35% GPU)* | Continuous 60fps burst | On (continuous) | Continuous | `120` | Unthrottled (`0ms`, uncoalesced) | Yes | `150ms` / `1000ms` |

Shared behavior across modes:
- **Single native VSync probe (`probeNativeRafId`):** When `isNativeRafStalled()` is `true`, queued `rAF` calls do **not** call `nativeRAF`/`nativeCAF` per callback. Only one sentinel `nativeRAF` runs to detect VSync resuming. `isNativeRafStalled()` returns `true` whenever `probeNativeRafId` is active so multiple callbacks queued in the same tick don't register duplicate native probes.
- **Foreground return:** On `gar:bg-state` (`false`) or `visibilitychange` (visible), reset `burstActive = false`, `catchUpBurstUntil = 0`, cancel `probeNativeRafId`, update `lastNativeRafTs = performance.now()`, and flush pending frames/timers.
- **Retry widget CSS ([`content.css`](content.css) / [`content.js`](content.js)):** Avoid `backdrop-filter: blur(...)` on `#ai-auto-retry-widget` (per-frame GPU readback/blur alongside `.retry-spinner` on macOS Metal), keep `will-change: transform` on `.retry-spinner`, and animate `.retry-progress-bar` via compositor-only `transform: scaleX(...)` instead of `width` (kept across all modes).

## Guardrails for Future Changes

- Keep `page-visibility.js` at `run_at: "document_start"` and `world: "MAIN"` so native timer/`rAF`/observer APIs are captured before Angular and `Zone.js` load.
- Do **not** change the default `backgroundMode` (`'medium'`) to `'high'` or reintroduce continuous 60fps `burstChannel` pumping outside the explicit `'high'` profile, and do **not** reintroduce per-callback `nativeRAF` calls while stalled.
- Keep `hidden` / `visibilityState` / `hasFocus()` spoofing active whenever `keepAliveEnabled` is `true`, and keep `keepAliveEnabled` gating intact.
- Keep error detection and `Redo` button lookup scoped to the latest `<model-response>` turn (never match historical turns or user prompts).
- Keep the loopback `RTCPeerConnection` data-channel-only (no audio/video tracks) and hidden-tab-only.
- Treat `background.js`'s `!win.focused` flag carefully: when Chrome is unfocused but still visible on screen, `bgHidden` is `true` while `realHidden()` is `false`. Gate compositor-stall fallbacks on `isNativeRafStalled()` (not just `bgHidden`).
- Maintain consistent `DEFAULT_SETTINGS` / `customErrorPatterns` between [`background.js`](background.js) and [`content.js`](content.js) when adding or changing defaults.

## Verification & Debugging

There is no build pipeline or automated test suite in this repo. After editing:

1. Run syntax checks on all JS files:
   ```sh
   node --check page-visibility.js && node --check content.js && node --check background.js && node --check popup.js
   ```
2. Reload the unpacked extension in `chrome://extensions`, then reload open `https://gemini.google.com/*` tabs (content scripts and `MAIN`-world hooks only inject on page load).
3. For hidden/unfocused tab debugging, inspect the `[Auto-Retry][hidden]` console log emitted every 5 seconds in the Gemini tab's DevTools — key fields:
   - `realHidden`, `bgHidden`, `nativeRafStalled`: distinguishes truly occluded/hidden tabs from visible unfocused windows.
   - `backgroundMode`, `framesRun`, `bursts`, `catchUpActive`: confirms active slider profile (`lowest` / `low` / `medium` / `high`) and throttled pumping vs. burst catch-up.
   - `runningAnims`, `animsSettled`, `ioSynthesized`, `roSynthesized`: checks animation settling and observer fallback activity.
   - `webLock`, `webrtc`, `activeStreams`, `busy`, `streaming`, `retryBtn`, `pendingRetry`, `isRetrying`.
