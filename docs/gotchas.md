---
tags: [gotchas, cocos-3.8, playable-ad, traps]
---

# Gotchas — Pre-Seeded Traps

## Cocos 3.x asset API — `cc.loader` is gone
Cocos 3.x uses `assetManager`. Any 2.x sample with `cc.loader.loadRes` will not compile. For a playable, **prefer serialized references over runtime loading** — no `resources.load`, no `assetManager.loadAny`, no `loadRemote`. Everything reachable from the scene root via a serialized field on a component. See [[architecture#Scene Node Hierarchy v0 — speculative]].

## Engine modules included by default — BIG size hit
`settings/v2/packages/engine.json` → `defaultConfig.includeModules` currently includes modules that bloat the bundle. Audit and prune **before first build**:

| Module             | Currently | Recommendation                       | Approx raw delta |
|--------------------|-----------|--------------------------------------|-----------------:|
| `physics-2d-box2d` | included  | **disable** unless a mechanic needs it | ~180–250 KB |
| `spine-3.8`        | included  | **disable** unless needed             | ~150–250 KB |
| `dragon-bones`     | included  | **disable** unless needed             | ~120–200 KB |
| `tiled-map`        | included  | **disable**                           |       ~30 KB |
| `video`            | included  | **disable**                           |       ~20 KB |
| `webview`          | included  | **disable**                           |       ~15 KB |
| `profiler`         | included  | **disable** for production builds     |       ~10 KB |
| `particle-2d`      | included  | keep only if used                     |       ~25 KB |
| `rich-text`        | included  | replace with `Label` if possible      |       ~30 KB |

Total prunable: **~500–800 KB** raw, ~660–1060 KB after base64. Tracked as [[decisions#ADR-004 — Disable Box2D, Spine, DragonBones, tiled-map, video, webview (2026-05-31)]].

## Canvas resize in sandboxed iframes
Ad iframes are often resized after load. Cocos `screen` listens for `window.resize`, but some networks fire only `orientationchange` or `visibilitychange`. **Bind all three** in `BootController`, then call `view.resizeWithBrowserSize(true)` and manually `screen.emit('window-resize')`. Test rotation in Chrome DevTools device emulator before signing off.

## `window.focus` / `visibilitychange` quirks
- Inside an MRAID iframe, `document.hidden` toggles when the ad scrolls out of view — **not** when the user backgrounds the browser.
- `window.focus()` calls from inside the ad are ignored.
- `blur` / `focus` events do not fire reliably in iframes — do not bind to them.
- Pause tweens and audio on `visibilitychange → hidden`. Resume on visible. See [[ad-spec#Lifecycle Events]].

## Audio autoplay — `AudioContext` must resume on first gesture
Chrome, Safari, and Meta's in-app webview suspend `AudioContext` until a user gesture. Cocos 3.8's audio system uses Web Audio. Pattern:

```ts
const resumeOnce = () => {
  // Cocos 3.8 exposes audio via cc.AudioEngine on web — but the underlying
  // AudioContext often needs an explicit resume() as well.
  (globalThis as any).cc?.audioEngine?.resume?.();
  const ctx = (globalThis as any).__cc_audio_ctx ?? (globalThis as any).audioContext;
  ctx?.resume?.();
  document.removeEventListener('touchstart', resumeOnce);
  document.removeEventListener('click', resumeOnce);
};
document.addEventListener('touchstart', resumeOnce, { once: true });
document.addEventListener('click', resumeOnce, { once: true });
```

Auto-play visuals are allowed. Auto-play audio is **not** until a gesture. Mute-by-default (see [[ad-spec#Mute / Unmute]]) sidesteps the issue.

## Sandbox storage — `localStorage` / `sessionStorage` / cookies UNAVAILABLE
Sandboxed iframes throw `SecurityError` on storage access. Cocos's `sys.localStorage` wraps `window.localStorage` and will throw. Never call them. If state persistence is needed (it shouldn't be for a 30s playable), keep it in memory only.

## Base64 inlining inflates assets ~33%
A 1 MB PNG becomes a ~1.37 MB data URI. A raw budget of 3.7 MB inlines to ~5 MB. **Texture compression is mandatory**:
- Quantize PNG-24 → PNG-8 (256 colors) where palette allows (e.g. `pngquant`) — typically 70% reduction.
- Single atlas, no loose sprites.
- Crop transparent borders before atlas packing.

## Physics + animation runtimes are budget killers
Box2D ~200 KB, Spine ~200 KB, DragonBones ~150 KB. **Justify before enabling.** For a match puzzle, all three should stay off. Use `tween` (small, already included) for movement.

## Profiler ships if not stripped
`profiler` is currently in `defaultConfig.includeModules`. Even hidden it costs ~10 KB and runs each frame. Disable for production builds.

## Single-file HTML: relative paths break
The build extension rewrites `url(...)` and `<img src=...>` to `data:` URIs. Any code that does `require('./foo.png')` or `assetManager.loadRemote(...)` will fail post-process. Use only **serialized `SpriteFrame` references**. See [[architecture#Asset Pipeline]].

## `Date.now()` vs frame count on slow Android
On low-end Android WebViews, `rAF` can drop to 20fps. Never pin animation duration to frame count — always use seconds (delta-time integration). Test on a 2019-era device (e.g. Pixel 3a, mid-range Samsung).

## Verifying zero network
After every build:
1. Open `dist/playable.html` in Chrome (file:// is fine).
2. DevTools → Network → "Disable cache" → reload.
3. Network panel must show only the HTML itself (or nothing, if opened from `file://`).
4. Any other request = a non-inlined asset = network rejection.
