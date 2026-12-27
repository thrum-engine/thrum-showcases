# Vision for Thrum Showcases

## The goal

> Thrum Showcases is a clean-slate collection of AAA-calibre runnable SDK showcases built from scratch on
> [Thrum](https://github.com/thrum-engine/thrum) — proving the public Game SDK,
> [Thrum World Builder](https://github.com/thrum-engine/thrum-world-builder), and
> [Thrum Assets](https://github.com/thrum-engine/thrum-assets) together as cohesive, atmospheric, playable worlds and
> visual-battery targets without legacy prototype debt.

## Why AI-first changes everything

Traditional engine demo repositories rot quickly into stale marketing scenes: stitched together from private hacks,
coupled to engine internals, impossible to run headlessly, and painful to modify. Thrum Showcases starts from a
different premise:

- **Prove the public Game SDK under real creative pressure.** Every showcase consumes only Thrum's public `thrum` SDK,
  verified kits from `thrum-assets`, and authored outputs from `thrum-world-builder` — exposing API friction,
  performance cliffs, or visual gaps immediately where both humans and AI agents can see them.
- **Turn every showcase need into upstream pipeline strength.** Showcases are never built by hand-hacking one-off
  Blender meshes and calling it a day. When a showcase needs a new tree species, building kit, character, or engine
  rendering feature, we harden `thrum-world-builder`, publish the verified asset to `thrum-assets`, or improve `thrum`
  itself so the next world is faster and better.
- **Make every showcase agent-verifiable and playable at once.** Human designers and AI agents iterate on the exact
  same runnable project: deterministic headless checks, automated Metal and Chrome WebGPU visual batteries, and live
  interactive play stay synchronized in one place.
- **Build from a clean slate with high taste.** Starting fresh lets every showcase reflect Thrum's current renderer,
  physics, audio, weather, water, and asset standards from line one instead of carrying forward obsolete prototypes.

## The ambitions

1. **AAA-calibre visual and interactive craft.**
   *Atmospheric, cohesive, alive in motion.*
   Each showcase sets a high bar for lighting, physical skies, weather, water, terrain, characters, sound, camera feel,
   and responsive gameplay — proving what ships out of the box when `thrum`, `thrum-world-builder`, and `thrum-assets`
   come together.

2. **Idiomatic public SDK exemplars.**
   *Readable, clean, copy-worthy.*
   Showcase code models how real games should be structured on `thrum`: concise Rust rules and scenes, clean game-side
   state, and zero reliance on private engine crates or hidden editor files.

3. **Pipeline-first asset discipline.**
   *Reproducible recipes, zero mystery blobs.*
   Every asset in a showcase traces cleanly to a verified kit in `thrum-assets` or a reproducible pipeline in
   `thrum-world-builder`. Showcases stay lightweight in Git (Rust source, declarative world recipes, camera routes, and
   lockfiles — never checked-in cooked stores or duplicated raw assets).

4. **Seamless mounting inside `thrum-studio`.**
   *Plug-and-play workspace integration.*
   Mounted on demand under `thrum-studio/projects/showcases/` via `./ws checkout showcases`, every showcase can be
   built, captured, and iterated alongside live engine and world-builder work without bloating `thrum-studio` or the
   engine repository.

5. **AAA visual batteries and automated smoke verification.**
   *Provable, regression-free, native and web.*
   Every showcase ships deterministic camera routes, visual-battery scenarios, and headless smoke checks on Mac Metal
   and Chrome WebGPU so rendering, simulation, and performance regressions are caught before anyone ships.

## Who it is for

- **Game developers and AI agents** studying idiomatic patterns for building ambitious 2D and 3D games with the public
  `thrum` SDK and `thrum-world-builder`.
- **Engine, world-builder, and asset contributors** testing end-to-end visual fidelity, frame rate, and asset workflows
  against real AAA interactive scenes.
- **Players and visitors** experiencing interactive Thrum worlds natively and on the web.

## What Thrum Showcases will not become

- **Not a home for engine crates or internal plumbing.** All engine code lives in
  [Thrum](https://github.com/thrum-engine/thrum); showcases consume the public SDK strictly as external game projects.
- **Not an asset generation pipeline or binary dumping ground.** Raw scans, botanical generators, and sculpting/building
  pipelines live in [Thrum World Builder](https://github.com/thrum-engine/thrum-world-builder), finished kits live in
  [Thrum Assets](https://github.com/thrum-engine/thrum-assets), and cooked builds or capture archives stay out of Git.
- **Not a port or archive of `valley-showcase`.** This repository starts clean and empty by design so new AAA SDK
  showcases can be built from scratch without legacy engine-crate workarounds.

---

*Only the owner changes this vision. Contributor and agent rules live in [AGENTS.md](AGENTS.md), and mounting and usage
instructions live in [README.md](README.md).*
