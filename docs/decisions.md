---
tags: [decisions, adr, playable-ad]
---

# Decision Log (ADRs)

## ADR Format
```
## ADR-NNN — Title (YYYY-MM-DD)
**Status**: Proposed | Accepted | Superseded by ADR-MMM
**Context**: Why this came up.
**Decision**: What we picked.
**Consequences**: Trade-offs, file-size delta, follow-ups.
```

---

## ADR-001 — File size ceiling: 5MB (2026-05-31)
**Status**: Accepted
**Context**: Networks differ — Meta 2 MB, Mintegral / IronSource 5 MB, Unity 10 MB. User confirmed 5 MB target.
**Decision**: Hard ceiling 5 MB on the final inlined HTML. Plan against an effective ~3.75 MB raw asset budget (base64 inflates ~33%).
**Consequences**: Excludes Meta as a primary target without a separate 2 MB build profile. Allows Spine/Box2D headroom, but neither is enabled by default (see [[#ADR-004 — Disable Box2D, Spine, DragonBones, tiled-map, video, webview (2026-05-31)]]). Reflected in [[index#Size Budget 5MB ceiling on final HTML]].

## ADR-002 — Network-agnostic via build extension (2026-05-31)
**Status**: Accepted
**Context**: User owns a build extension that wraps the output per ad network. Game code should not import any SDK directly.
**Decision**: All exit/lifecycle calls go through a `PlayableExit` shim. The build extension overwrites `PlayableExit` at build time with the per-network implementation. See [[ad-spec#Build-Extension Integration]].
**Consequences**: One layer of indirection. Zero network SDK in game source. Switching networks = changing extension config, not source. Until the extension API surface is shared, the stub `console.warn`s, which is useful for catching un-wired CTAs in local dev.

## ADR-003 — Single scene, no runtime loading (2026-05-31)
**Status**: Accepted
**Context**: `assetManager.loadRemote` requires the network; `resources.load` requires a `resources/` directory the build extension may strip. Sandboxed iframes restrict cross-origin requests anyway.
**Decision**: Everything reachable from the scene root via serialized fields. No `director.loadScene`, no `resources.load`, no `assetManager.loadAny`, no `loadRemote`. End card is a layer in the same scene, toggled by `active = true`.
**Consequences**: Slightly larger scene file; zero asset-load risk at runtime. Forces all assets to be considered at design time, which is desirable for a fixed-budget playable.

## ADR-004 — Disable Box2D, Spine, DragonBones, tiled-map, video, webview (2026-05-31)
**Status**: Proposed (pending mechanic confirmation)
**Context**: All six are in current `defaultConfig.includeModules` (`settings/v2/packages/engine.json`) and cost a combined ~500–800 KB raw. A match puzzle does not need any of them.
**Decision**: Strip from `includeModules` before first build. Keep: `2d`, `affine-transform`, `animation`, `audio`, `base`, `custom-pipeline`, `gfx-webgl`, `gfx-webgl2`, `graphics`, `mask`, `tween`, `ui`. Re-evaluate `particle-2d` and `rich-text` based on mechanic needs.
**Consequences**: ~500–800 KB raw savings, ~660–1060 KB after base64. Re-enabling any of these requires a follow-up ADR documenting the size cost. See [[gotchas#Engine modules included by default — BIG size hit]].

## ADR-005 — Audio muted by default (2026-05-31)
**Status**: Accepted
**Context**: Web Audio autoplay is blocked until a user gesture. Networks penalize unmuted autoplay audio.
**Decision**: `MuteButton` initial state = muted. Master gain = 0 on boot. Unmute on tap.
**Consequences**: No autoplay-audio violation. Sound design must be tap-revealed (acceptable for a 30s playable). See [[ad-spec#Mute / Unmute]] and [[gotchas#Audio autoplay — AudioContext must resume on first gesture]].

## ADR-006 — Defer mechanic specification (2026-05-31)
**Status**: Proposed
**Context**: User will send mechanic requirements later. Scene graph in [[architecture#Scene Node Hierarchy v0 — speculative]] is mechanic-agnostic (`BoardRoot` is a placeholder).
**Decision**: Lock all non-mechanic infrastructure now: boot, audio, CTA, end-card, build pipeline. Defer `BoardRoot` children + `TilePool` shape until mechanic spec arrives.
**Consequences**: Implementation of boot, CTA, mute, end-card, and `PlayableExit` stub can start immediately. Reduces critical-path risk by parallelizing infra with mechanic design. Re-open this ADR once specs arrive — likely supersede with ADR-007.
