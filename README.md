<!-- brand-kit:banner:start -->
<picture>
  <source media="(max-width: 640px)" srcset="./brand/banner-mobile.png">
  <img src="./brand/banner.png" alt="Tree-shakeable TypeScript wrappers around 40+ browser Web APIs — one subpath per spec." width="1600">
</picture>
<!-- brand-kit:banner:end -->

# Browser Common

Small, tree-shakeable TypeScript wrappers around 52 browser Web APIs.

[![CI](https://github.com/rtorcato/browser-common/actions/workflows/ci.yml/badge.svg)](https://github.com/rtorcato/browser-common/actions/workflows/ci.yml)
[![npm version](https://badge.fury.io/js/@rtorcato%2Fbrowser-common.svg)](https://badge.fury.io/js/@rtorcato%2Fbrowser-common)
[![npm downloads](https://img.shields.io/npm/dm/@rtorcato%2Fbrowser-common)](https://www.npmjs.com/package/@rtorcato/browser-common)
[![Bundle size](https://img.shields.io/bundlephobia/minzip/@rtorcato/browser-common)](https://bundlephobia.com/package/@rtorcato/browser-common)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[<img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" height="40">](https://buymeacoffee.com/rtorcato)

Typed, ESM-only wrappers for clipboard, geolocation, media devices, storage, observers, and 46 other Web APIs — each one a separate subpath export so consumers only ship what they use. Most wrappers guard their underlying API, returning `null` or `false` on unsupported browsers; alert, canvas, and observer modules may throw if the API is unavailable. No runtime dependencies, `sideEffects: false`, fully tree-shakeable.

**Status:** Stable since v1.0 (2026-06). See [Releases](https://github.com/rtorcato/browser-common/releases) for release history.

## Install the agent skill

A skill ships with the package so AI coding tools use browser-common the way it's meant to be used.

**Any agent with the [`skills`](https://www.npmjs.com/package/skills) CLI** — install it straight from GitHub, no clone, no package install:

```bash
npx skills add https://github.com/rtorcato/browser-common --skill browser-common
```

**[Claude Code](https://claude.com/claude-code)** — register the marketplace once, then install the plugin:

```bash
/plugin marketplace add rtorcato/browser-common
/plugin install browser-common@browser-common
```

**Other tools (Cursor, Copilot, Codex)** — the package ships an [`AGENTS.md`](AGENTS.md) with the same rules; agents that read `AGENTS.md` pick it up from `node_modules`, or copy the rules into your project's agent config.

## Why this over `vueuse/core` or `usehooks-ts`?

Framework-agnostic. If you're in a Vue or React app, those libraries are excellent — use them. But if your code needs to work the same way from a Node script, a service worker, a vanilla-TS module, or alongside *any* framework, `browser-common` ships unopinionated functions with no React/Vue dependency and per-subpath imports that tree-shake to bytes (under 1 kB brotlied per module, enforced by size-limit). Smaller surface, broader reach.

## Installation

```bash
pnpm add @rtorcato/browser-common
# or
npm install @rtorcato/browser-common
# or
yarn add @rtorcato/browser-common
```

Requires Node ≥22 for development; the published package targets ES2022 + DOM and runs in any modern browser.

## Usage

Import only the module you need:

```ts
import { isClipboardApiAvailable, copyToClipboard } from '@rtorcato/browser-common/clipboard'

if (isClipboardApiAvailable()) {
	const ok = await copyToClipboard('hello world')
	console.log(ok) // true on success, false otherwise
}
```

## Modules

Every module is a separate subpath export — import only what you need.

| Module | Subpath import | Exports |
|---|---|---|
| alert | `@rtorcato/browser-common/alert` | `showAlert`, `showConfirm`, `showPrompt` |
| backgroundtasks | `@rtorcato/browser-common/backgroundtasks` | `isBackgroundSyncAvailable`, `isBackgroundFetchAvailable`, `registerBackgroundSync`, `registerBackgroundFetch` |
| battery | `@rtorcato/browser-common/battery` | `isBatteryApiAvailable`, `getBatteryManager`, `onBatteryLevelChange`, `onBatteryChargingChange` |
| broadcastchannel | `@rtorcato/browser-common/broadcastchannel` | `isBroadcastChannelAvailable`, `createBroadcastChannel` |
| canvas | `@rtorcato/browser-common/canvas` | `createCanvas`, `getCanvasContext2D`, `clearCanvas`, `drawImageOnCanvas`, `canvasToDataURL`, `fillCanvas` |
| clipboard | `@rtorcato/browser-common/clipboard` | `isClipboardApiAvailable`, `readFromClipboard`, `copyElementTextToClipboard`, `copyToClipboard` |
| common | `@rtorcato/browser-common/common` | `isBrowser`, `getUserAgent`, `isMobile`, `getBrowserLanguage`, `getPlatform`, `isIOS`, `isAndroid` |
| cookies | `@rtorcato/browser-common/cookies` | `setCookie`, `getCookie`, `deleteCookie`, `hasCookie`, `getAllCookies` |
| dom | `@rtorcato/browser-common/dom` | `$`, `$$`, `createElement`, `removeElement`, `setAttributes`, `addClass`, `removeClass`, `toggleClass`, `hasClass`, `getData`, `setData` |
| draganddrop | `@rtorcato/browser-common/draganddrop` | `enableFileDrop`, `makeDraggable`, `enableTextDrop`, `disableDragAndDrop` |
| encodingapis | `@rtorcato/browser-common/encodingapis` | `isTextEncoderAvailable`, `isTextDecoderAvailable`, `encodeUTF8`, `decodeUTF8` |
| filesystem | `@rtorcato/browser-common/filesystem` | `isFileSystemApiAvailable`, `pickFiles`, `saveFile`, `readFileAsText`, `readFileAsArrayBuffer`, `writeTextToFile`, `writeDataToFile` |
| focus | `@rtorcato/browser-common/focus` | `focusFirst`, `focusLast`, `focusNext`, `focusPrev`, `focusBySelector` |
| forms | `@rtorcato/browser-common/forms` | `serializeForm`, `resetForm`, `setFormValues`, `isFormValid`, `onFormSubmit` |
| fullscreen | `@rtorcato/browser-common/fullscreen` | `enterFullscreen`, `exitFullscreen`, `isFullscreen`, `onFullscreenChange` |
| geolocation | `@rtorcato/browser-common/geolocation` | `isGeolocationAvailable`, `getCurrentPosition`, `watchPosition`, `clearWatch` |
| history | `@rtorcato/browser-common/history` | `pushState`, `replaceState`, `goBack`, `goForward`, `go`, `onPopState` |
| htmlmedia | `@rtorcato/browser-common/htmlmedia` | `playMedia`, `pauseMedia`, `setCurrentTime`, `setVolume`, `setMuted`, `loadMediaSource`, `onMediaEvent` |
| idle | `@rtorcato/browser-common/idle` | `isIdleDetectionApiAvailable`, `onIdle`, `cancelIdle`, `detectIdle` |
| iframe | `@rtorcato/browser-common/iframe` | `isIframe`, `getIframeWindow`, `getIframeDocument`, `postMessageToIframe`, `setIframeSrc`, `reloadIframe`, `isIframeLoaded`, `onIframeLoad` |
| intersection | `@rtorcato/browser-common/intersection` | `observeIntersection`, `unobserveIntersection`, `disconnectIntersectionObserver`, `observeOnce` |
| keyboard | `@rtorcato/browser-common/keyboard` | `isKey`, `isModifierKey`, `isPrintableKey`, `onShortcut`, `preventKeyDefault` |
| localstorage | `@rtorcato/browser-common/localstorage` | `isLocalStorageAvailable`, `setLocalStorage`, `getLocalStorage`, `removeLocalStorage`, `clearLocalStorage` |
| location | `@rtorcato/browser-common/location` | `getCurrentLocation`, `redirectTo`, `reloadPage`, `getPathname`, `getSearch`, `getHash` |
| mediadevices | `@rtorcato/browser-common/mediadevices` | `isMediaDevicesAvailable`, `getMediaDevices`, `getUserMedia`, `stopMediaStream`, `getMediaPermissionStatus` |
| mediaquery | `@rtorcato/browser-common/mediaquery` | `isMediaQueryAvailable`, `matchesMedia`, `onMediaQueryChange`, `prefersDarkMode`, `prefersReducedMotion` |
| motion | `@rtorcato/browser-common/motion` | `isDeviceMotionAvailable`, `onDeviceMotion`, `isGenericSensorApiAvailable`, `requestMotionPermission` |
| mutationobserver | `@rtorcato/browser-common/mutationobserver` | `observeMutations`, `disconnectMutationObserver`, `observeMutationOnce` |
| notifications | `@rtorcato/browser-common/notifications` | `isNotificationAvailable`, `requestNotificationPermission`, `showNotification`, `notifyIfPermitted` |
| orientation | `@rtorcato/browser-common/orientation` | `isDeviceOrientationAvailable`, `onDeviceOrientation`, `getScreenOrientationType`, `lockScreenOrientation`, `unlockScreenOrientation` |
| performance | `@rtorcato/browser-common/performance` | `isPerformanceApiAvailable`, `now`, `getPerformanceEntriesByType`, `mark`, `measure` |
| permissions | `@rtorcato/browser-common/permissions` | `isPermissionsApiAvailable`, `queryPermission`, `onPermissionChange` |
| pointerevents | `@rtorcato/browser-common/pointerevents` | `isPointerEventsAvailable`, `onPointer`, `getPointerType`, `isPrimaryPointer` |
| print | `@rtorcato/browser-common/print` | `printPage`, `printElementById`, `isPrintAvailable` |
| resizeobserver | `@rtorcato/browser-common/resizeobserver` | `observeResize`, `disconnectResizeObserver`, `observeResizeOnce` |
| screen | `@rtorcato/browser-common/screen` | `getScreenWidth`, `getScreenHeight`, `getViewportWidth`, `getViewportHeight`, `isLandscape`, `isPortrait` |
| screencapture | `@rtorcato/browser-common/screencapture` | `isScreenCaptureAvailable`, `getDisplayMedia` |
| selectionapi | `@rtorcato/browser-common/selectionapi` | `isSelectionApiAvailable`, `getSelection`, `getSelectedText`, `clearSelection`, `selectElementText` |
| serviceworkers | `@rtorcato/browser-common/serviceworkers` | `isServiceWorkerAvailable`, `registerServiceWorker`, `unregisterAllServiceWorkers`, `getServiceWorkerRegistration`, `postMessageToServiceWorker` |
| sessionstorage | `@rtorcato/browser-common/sessionstorage` | `isSessionStorageAvailable`, `setSessionStorage`, `getSessionStorage`, `removeSessionStorage`, `clearSessionStorage` |
| touchevents | `@rtorcato/browser-common/touchevents` | `isTouchEventsAvailable`, `onTouch`, `getTouchPoints`, `getTouchCount` |
| urlpattern | `@rtorcato/browser-common/urlpattern` | `isURLPatternAvailable`, `createURLPattern`, `matchURLPattern` |
| vibrate | `@rtorcato/browser-common/vibrate` | `isVibrationApiAvailable`, `vibrate`, `stopVibration`, `vibratePulse`, `vibrateNotification` |
| viewtransitions | `@rtorcato/browser-common/viewtransitions` | `isViewTransitionsSupported`, `startViewTransition` |
| visibility | `@rtorcato/browser-common/visibility` | `isVisibilityAvailable`, `getVisibilityState`, `isPageVisible`, `onVisibilityChange` |
| visualviewport | `@rtorcato/browser-common/visualviewport` | `isVisualViewportAvailable`, `getVisualViewportInfo`, `onVisualViewportChange` |
| webanimations | `@rtorcato/browser-common/webanimations` | `isWebAnimationsAvailable`, `animateElement` |
| webauthn | `@rtorcato/browser-common/webauthn` | `isWebAuthnAvailable`, `createCredential`, `getCredential` |
| weblocks | `@rtorcato/browser-common/weblocks` | `withLock`, `isWebLocksAvailable` |
| webshare | `@rtorcato/browser-common/webshare` | `isWebShareAvailable`, `share`, `isFileShareAvailable` |
| websockets | `@rtorcato/browser-common/websockets` | `isWebSocketAvailable`, `createWebSocket`, `sendWebSocketMessage`, `closeWebSocket` |
| window | `@rtorcato/browser-common/window` | `openWindow`, `closeWindow`, `focusWindow`, `blurWindow`, `scrollToTop`, `scrollToBottom`, `reloadWindow`, `getWindowSize`, `onWindowResize` |

## Browser support

Most modules expose an `is<Name>Available()` feature check (a few like `alert`, `dom`, `forms` don't need one). Most operations degrade gracefully on unsupported environments, returning `null` / `false` / empty. A few that must return a live object (`createBroadcastChannel`, `createCanvas`, `getDisplayMedia`, `createCredential`, `createURLPattern`, and the `observe*` helpers in `intersection`, `mutationobserver` and `resizeobserver`) or a dialog result (`showAlert` / `showConfirm` / `showPrompt`) instead throw a clear "requires a browser environment" error — guard those with the feature check first. Importing any module is always SSR / Node-safe; nothing touches `window` at module load.

The browsers below are the latest stable releases. For an authoritative source on each underlying Web API, see [MDN: Web APIs](https://developer.mozilla.org/en-US/docs/Web/API).

### Universally supported

Available in all evergreen browsers (Chrome, Firefox, Safari, Edge):

`alert`, `broadcastchannel`, `canvas`, `clipboard`, `common`, `cookies`, `dom`, `draganddrop`, `encodingapis`, `focus`, `forms`, `fullscreen`, `geolocation`, `history`, `htmlmedia`, `iframe`, `intersection`, `keyboard`, `localstorage`, `location`, `mediadevices`, `mediaquery`, `motion`, `mutationobserver`, `notifications`, `orientation`, `performance`, `permissions`, `print`, `resizeobserver`, `screen`, `screencapture`, `selectionapi`, `serviceworkers`, `sessionstorage`, `visibility`, `visualviewport`, `webanimations`, `webauthn`, `weblocks`, `websockets`, `window`

A few of these require **HTTPS** at runtime (or `localhost` for dev): `clipboard`, `geolocation`, `mediadevices`, `serviceworkers`, `notifications`.

### Chromium-only

These wrap APIs that ship in Chrome and Edge but not Firefox or Safari. Always check `is<Name>Available()` first; on unsupported browsers it returns `false` and ops no-op.

| Module | Chrome | Edge | Firefox | Safari |
|---|---|---|---|---|
| `backgroundtasks` | ✅ | ✅ | ❌ | ❌ |
| `filesystem` (File System Access) | ✅ 86+ | ✅ 86+ | ❌ | ❌ |
| `idle` (Idle Detection) | ✅ 94+ | ✅ 94+ | ❌ | ❌ |

### Quirks worth knowing

| Module | Note |
|---|---|
| `battery` | Firefox **removed** the Battery Status API in v52. Safari never shipped it. Chrome and Edge only. |
| `vibrate` | Safari (desktop + iOS) never shipped the Vibration API. Chrome, Firefox, Edge only. |
| `webshare` | Wide support on **mobile** (iOS Safari, Android Chrome) and Safari desktop. Firefox desktop never shipped it. |
| `motion` / `orientation` | iOS 13+ Safari requires an explicit user-gesture permission grant before events fire — use `requestMotionPermission()`. |
| `viewtransitions` | Same-document view transitions ship in Chrome/Edge 111+ and Safari 18+; Firefox lags. `startViewTransition()` runs the callback synchronously as a fallback, so it's always safe to call. |
| `urlpattern` | `URLPattern` ships in Chrome/Edge and Safari 18.4+; Firefox is behind a flag. Guard with `isURLPatternAvailable()` — `createURLPattern()` throws where unsupported. |

## Contributing

Issues and PRs welcome. See [open issues](https://github.com/rtorcato/browser-common/issues) for known gaps and good first issues, and [Releases](https://github.com/rtorcato/browser-common/releases) for release notes. For "how do I use this?" questions, use [Discussions](https://github.com/rtorcato/browser-common/discussions). See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on developing locally and submitting changes.

`pnpm verify` runs typecheck, lint, tests, size budgets, and a tree-shaking assertion — see [`apps/treeshake-check`](apps/treeshake-check/README.md) for how the assertion works.

## Related packages

- [@rtorcato/js-common](https://github.com/rtorcato/js-common) — General TypeScript/JS utilities (strings, dates, numbers, async, errors)
- [@rtorcato/repo-tooling](https://github.com/rtorcato/repo-tooling) — Project scaffolding for TypeScript libraries (Biome, Vitest, Husky, semantic-release)

## License

MIT — see [LICENSE](LICENSE).
