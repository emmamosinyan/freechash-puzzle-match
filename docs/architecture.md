---
tags: [architecture, cocos-3.8, scene-graph, build-pipeline, playable-ad]
---

# Architecture

## Scene Node Hierarchy (v0 — speculative)
Single scene: `assets/scenes/Main.scene`. Layout is mechanic-agnostic until [[index#Pending Inputs]] is resolved (`BoardRoot` is a placeholder).

```
Canvas (1080×1920 portrait, FIT_HEIGHT, target 60fps)
├── BackgroundLayer
│   └── BgSprite
├── GameLayer
│   ├── BoardRoot           ← mechanic-specific (TBD, see [[index#Pending Inputs]])
│   ├── TilePool            ← pre-instantiated, hidden, recycled — no runtime GC
│   ├── FxLayer             ← particles, tween targets
│   └── HUD
│       ├── ScoreLabel
│       └── MoveCounter
├── UILayer
│   ├── MuteButton          ← mandatory (see [[ad-spec#Mute / Unmute]])
│   ├── TutorialHand        ← auto-attract finger pointer
│   └── CTABanner           ← soft CTA, always visible (see [[ad-spec#CTA]])
├── EndCardLayer (active=false at start)
│   ├── EndCardBg
│   ├── EndCardLogo
│   └── CTAButton           ← hard CTA (see [[ad-spec#CTA]])
└── BootController          ← script-only node (no renderer)
```

Hard rules:
- **One scene.** No `director.loadScene`. End card is a layer toggled by `active = true`.
- **No runtime loading.** No `resources.load`, no `assetManager.loadAny`, no `loadRemote`. Every asset is reachable via a serialized field on a component in this scene. See [[gotchas#Cocos 3.x asset API — cc.loader is gone]].
- **TilePool pre-warm.** Instantiate the maximum tile count at boot to avoid mid-game allocations.
- **No prefabs loaded at runtime.** Prefab references are serialized fields; instantiation is allowed, loading is not.

## Game Loop

```
[load]    BootController.onLoad
            ├─ resize Canvas to window (see [[gotchas#Canvas resize in sandboxed iframes]])
            ├─ register visibilitychange → PlayableExit.pauseAd/resumeAd
            ├─ install one-shot gesture listener → resume AudioContext
            │                                       (see [[gotchas#Audio autoplay]])
            ├─ master gain = 0 (muted by default — see [[ad-spec#Mute / Unmute]])
            └─ PlayableExit.ready()

[init]    GameController.init
            ├─ build board from deterministic seed
            ├─ enable input
            └─ start TutorialHand attract animation

[play]    update loop (delta-time, never frame-count)
            ├─ input → action → resolve → animate → score
            └─ evaluate CTA trigger (see below)

[cta]     GameController.onCTAFired
            ├─ stop input, freeze tweens
            ├─ EndCardLayer.active = true
            └─ CTAButton.onClick = PlayableExit.go  (synchronous, no animation gating)

[exit]    PlayableExit.go() → build-extension shim → network exit
```

### CTA trigger heuristics
- **Soft CTA** (`CTABanner` in UILayer) — persistent, tap any time → `PlayableExit.go()`.
- **Hard CTA** (`EndCardLayer`) — shown when **any** of:
  - first win
  - `MAX_PLAY_TIME` elapsed (default 30s)
  - `MAX_MOVES` exhausted (default 8)

Both surfaces fire `PlayableExit.go()` synchronously. See [[ad-spec#CTA]].

## Asset Pipeline

All assets ship **inlined**. Source → Cocos build → extension post-process → single HTML:

```
assets/textures/*.png
assets/audio/*.ogg
assets/fonts/*.ttf (or bitmap)
        │
        ▼ Cocos Creator import (atlas pack, texture compression)
        │
        ▼ Build → Web Mobile → build/web-mobile/
        │
        ▼ User-owned build extension (see #Build Pipeline)
            ├─ concat + minify all .js
            ├─ base64-encode every asset → data: URI rewrite
            ├─ inline ad-network wrapper from extension config
            └─ emit dist/playable.html (single file, ≤5MB)
```

Asset rules (each line is a [[index#Size Budget 5MB ceiling on final HTML]] constraint):
- **Textures**: one atlas (`game.atlas`, max 2048×2048), PNG-8 (quantized) where palette permits. No mipmaps. No PVR/ASTC at runtime — the data URI is plain PNG.
- **Audio**: OGG primary. Add MP3 fallback only if iOS Safari is a target. Mono, 22050Hz, ≤300ms per SFX, ≤5 SFX total.
- **Fonts**: bitmap font baked into atlas (preferred). If TTF unavoidable, subset to digits + CTA glyphs only.
- **JSON**: minified. Atlas frames and tween curves only.
- **Sprite frames**: from atlas only. Loose PNGs are forbidden.

## Build Pipeline

```
Cocos Creator UI
   └── Build → Web Mobile → build/web-mobile/
         └── User-owned build extension
              ├─ inline-js step    : concat + minify game bundle
              ├─ inline-asset step : base64 + data: URI rewrite
              ├─ wrap step         : inject ad-network shim (see [[ad-spec#Build-Extension Integration]])
              └─ emit              : dist/playable.html (single file, ≤5MB)
```

**Verification gate** (run after every build):
1. Open `dist/playable.html` in Chrome (file:// is fine).
2. DevTools → Network → "Disable cache" → reload.
3. There must be exactly one entry: the HTML itself. Any additional request = a non-inlined asset = network rejection. See [[gotchas#Verifying zero network]].
4. Size: `ls -lh dist/playable.html` ≤ 5MB.
5. Console: zero errors, zero warnings about `localStorage` (see [[gotchas#Sandbox storage]]).

## Pending Inputs
- Mechanic-specific node graph (`BoardRoot` children, `TilePool` size, tile prefab definition).
- Build-extension exposed API — populates [[ad-spec#Build-Extension Integration]].
