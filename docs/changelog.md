---
tags: [changelog, living-doc]
---

# Changelog

Reverse-chronological. Each entry: what changed, why, which docs were touched, any file-size delta.

---

## 2026-05-31 — Docs bootstrap
**What**: Initialized knowledge base under `docs/`.
**Why**: Establish architecture, constraints, and decision-tracking before any source code is written.
**Touched**:
- created [[index]]
- created [[architecture]]
- created [[ad-spec]]
- created [[gotchas]] (pre-seeded with 12 Cocos 3.x + playable-ad traps)
- created [[decisions]] (seeded ADR-001 through ADR-006)
- created [[changelog]] (this file)

**Confirmed inputs**:
- Engine = Cocos Creator **3.8.8** (from `package.json`)
- Build target = Web Mobile
- File size ceiling = **5 MB** on the final HTML
- Ad network = handled by user's **build extension** (game stays network-agnostic via `PlayableExit` shim)
- Deadline = none (internal R&D)

**Pending inputs**:
- Game mechanic spec (match-3 swap vs. tap-group vs. other)
- Build-extension API surface (package, version, exposed config, network adapter list)

**Findings**:
- `settings/v2/packages/engine.json` → `defaultConfig.includeModules` currently includes Box2D, Spine, DragonBones, tiled-map, video, webview, profiler — combined ~500–800 KB raw of preventable bloat. Tracked as [[decisions#ADR-004 — Disable Box2D, Spine, DragonBones, tiled-map, video, webview (2026-05-31)]] and called out in [[gotchas#Engine modules included by default — BIG size hit]].
- No source code, scenes, or assets exist yet — `assets/` is empty. Repo state: only Cocos Creator project metadata (`.creator/`, `settings/`, `library/`, `temp/`).

**Size delta**: n/a (no build yet).
