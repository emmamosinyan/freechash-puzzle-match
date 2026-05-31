---
tags: [ad-spec, playable-ad, cta, mute, build-extension]
---

# Ad Spec

## Target Network
**Network-agnostic** in source. A user-owned **build extension** owns network wrapping at build time. Game code never imports a network SDK — it calls a single shim, `PlayableExit`, which the extension rewrites during the `wrap` step (see [[architecture#Build Pipeline]]).

| Field                  | Value |
|------------------------|-------|
| Networks supported     | Determined by build extension (Mintegral / Meta / IronSource / Unity / AppLovin) |
| SDK/API version        | TBD — populate when extension API surface is shared |
| Wrapper injection      | Post-build, inside extension's `wrap` step |
| Game-side import       | **None** — only `PlayableExit` (declared in game source as a stub) |

## Build-Extension Integration

Game code imports a stub:

```ts
// assets/scripts/ad/PlayableExit.ts  (stub — extension overwrites at build time)
export const PlayableExit = {
  ready:    () => console.warn('[PlayableExit] ready stub — extension not wired'),
  go:       () => console.warn('[PlayableExit] go stub — extension not wired'),
  pauseAd:  () => {},
  resumeAd: () => {},
};
```

The build extension replaces these calls with the per-network implementation:

| Internal call            | Mintegral             | Meta (FAN)                       | MRAID (IronSource / Unity / AppLovin) |
|--------------------------|-----------------------|----------------------------------|----------------------------------------|
| `PlayableExit.ready()`   | `gameReady()`         | (register `FbPlayableAd.onCTAClick`) | poll `mraid.getState() === 'default'`  |
| `PlayableExit.go()`      | `window.install()`    | `FbPlayableAd.onCTAClick()`      | `mraid.open(storeURL)`                 |
| `PlayableExit.pauseAd()` | `gamePause()`         | `FbPlayableAd.onPauseGame()`     | `mraid.viewableChange → false`         |
| `PlayableExit.resumeAd()`| `gameResume()`        | `FbPlayableAd.onResumeGame()`    | `mraid.viewableChange → true`          |

**Action item**: replace this table's `TBD`s once the build-extension API surface is confirmed. Until then, the stub `console.warn`s — useful for local dev to verify CTA wiring is reached.

## CTA
- **Mandatory.** Every playable must expose at least one surface that calls `PlayableExit.go()`.
- **Soft CTA**: persistent `CTABanner` node in `UILayer` (see [[architecture#Scene Node Hierarchy v0 — speculative]]) — visible from `t=0`.
- **Hard CTA**: `CTAButton` in `EndCardLayer` — visible when end-card activates.
- **End-card trigger** (any of):
  - first win
  - `MAX_PLAY_TIME` elapsed — default **30s**
  - `MAX_MOVES` exhausted — default **8**
- **Fallback URL**: not stored in game code. The build extension owns the store URL per network (passed through the wrapper config, not the bundle).
- **Synchronous**: every CTA tap calls `PlayableExit.go()` immediately. No `setTimeout`, no awaiting animations, no debouncing.

## Mute / Unmute
- **Mandatory.** `MuteButton` in `UILayer`, top-right.
- **Initial state**: **muted**. Master gain = 0 on boot. Avoids autoplay-audio violations across networks; matches Meta / IronSource / Mintegral recommendations.
- **Toggle**: `MuteButton.onClick` → `AudioManager.setMuted(boolean)` → master gain 0/1.
- **No persistence.** `localStorage` and `sessionStorage` are unavailable in sandboxed iframes (see [[gotchas#Sandbox storage]]). State lives in memory only.
- **Visual state**: icon flips between muted/unmuted on toggle. State source of truth = `AudioManager.muted`.

## Required Wrapper / Metadata (owned by extension, not by source)
| Network    | Wrapper artifact                                                                  |
|------------|-----------------------------------------------------------------------------------|
| Mintegral  | `<script>` shim auto-injected by Mintegral; game must expose `window.install`     |
| Meta (FAN) | **Do NOT include `mraid.js`.** Reference `FbPlayableAd.*` only.                   |
| IronSource | MRAID 2.0+ — include `<script src="mraid.js"></script>` placeholder; network replaces |
| Unity Ads  | MRAID — identical placeholder to IronSource                                       |
| AppLovin   | MRAID 3.0 compatible — identical placeholder                                      |

These are emitted by the build extension's `wrap` step, **not** by the Cocos build output. See [[architecture#Build Pipeline]].

## Lifecycle Events
- `visibilitychange → hidden` → `PlayableExit.pauseAd()` → freeze tweens, pause audio.
- `visibilitychange → visible` → `PlayableExit.resumeAd()` → resume tweens, resume audio (still respecting mute state).
- `window.focus` / `window.blur` are **not** reliable in ad iframes (see [[gotchas#window.focus / visibilitychange quirks]]). Do not bind to them.

## Pending Inputs
- Build-extension package name + version
- Extension's exposed config schema (network selector, store URLs, wrapper template paths)
- Final CTA copy and end-card art
