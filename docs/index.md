---
tags: [index, playable-ad, cocos-3.8, project-summary]
aliases: [README, docs-home]
---

# Free Chash Puzzle Match — Playable Ad

Cocos Creator 3.8.8 Web Mobile playable ad for "Free Chash Puzzle Match" — a match-style casual puzzle (exact mechanic TBD, see [[#Pending Inputs]]). Ad-network integration is handled by a user-owned **build extension**: game code stays network-agnostic and calls a single `PlayableExit` shim that the extension rewrites per network at build time (see [[ad-spec]]). Internal R&D — no fixed deadline. Output is a single self-contained HTML, hard ceiling **5MB**.

## Size Budget (5MB ceiling on final HTML)

Base64 inlining inflates raw bytes ~33%, so every "raw" KB on disk costs ~1.33 KB in the HTML. Plan in **HTML bytes**, not raw bytes.

| Slot                                    | HTML bytes | Notes |
|-----------------------------------------|-----------:|-------|
| Cocos 3.8 runtime JS (min modules)      |     ~900KB | After pruning per [[gotchas#Engine modules included by default]] |
| Game logic (TypeScript bundle)          |     ~200KB | Single scene, ≤15 components, [[architecture#Game Loop]] |
| Textures (one atlas, PNG→base64)        |    ~2.7 MB | Quantized PNG-8 where possible, single 2048² atlas |
| Audio (OGG SFX, base64)                 |     ~340KB | ≤5 clips, ≤300ms each, mono 22050Hz, [[ad-spec#Mute]] |
| Fonts                                   |      ~40KB | Prefer bitmap font baked into atlas |
| HTML/CSS/CTA overlay                    |      ~13KB | Inline `<style>`, no external CSS |
| End card (single image, base64)         |     ~270KB | Activated by [[architecture#Game Loop]] CTA stage |
| **Headroom**                            |    ~540 KB | Absorbs wrapper injection + per-network variance |
| **TOTAL**                               |   **~5.0 MB** | |

Every change that affects file size must record a delta in [[changelog]] and, if non-trivial, an ADR in [[decisions]].

## Knowledge Base
- [[architecture]] — scene graph, game loop, asset pipeline, build flow
- [[ad-spec]] — `PlayableExit` contract, CTA, mute, build-extension integration
- [[gotchas]] — pre-seeded Cocos 3.x + playable-ad traps
- [[decisions]] — ADRs for every non-trivial choice
- [[changelog]] — what changed, when, and which docs were affected

## Build Status

| Field              | Value |
|--------------------|-------|
| Engine             | Cocos Creator **3.8.8** |
| Build target       | Web Mobile |
| Build extension    | user-owned (API surface TBD — see [[ad-spec#Build-Extension Integration]]) |
| Last built HTML    | _none — no source code yet_ |
| Last tested device | _N/A_ |
| Last tested browser| _N/A_ |
| Current branch     | `main` |
| Deadline           | none (internal R&D) |

## Pending Inputs
- **Game mechanic** spec (match-3 swap vs. tap-group vs. other) — until provided, [[architecture#Scene Node Hierarchy v0]] uses a mechanic-agnostic `BoardRoot` placeholder.
- **Build-extension API** (package name, version, post-processor hooks, network adapter list) — populates [[ad-spec#Build-Extension Integration]].
- **Final art, palette, end-card layout.**
