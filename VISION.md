# Vision for Thrum Showcases

## The goal

> Thrum Showcases is a clean-slate collection of AAA-calibre runnable SDK showcases built from scratch on
> `thrum-engine/thrum` — proving the Thrum engine, `thrum-world-builder`, and `thrum-assets` together as cohesive,
> joyful, high-craft games and interactive vertical slices without legacy baggage.

## Why AI-first changes everything

Traditional engine demo repos rot quickly into stale marketing scenes: stitched together from private hacks, coupled
to engine internals, impossible to run headlessly, and painful to modify. Thrum Showcases starts from a different
premise:

- **Prove the public Game SDK under real creative pressure.** Every showcase consumes only Thrum's public SDK,
  drop-in `thrum-assets` kits, and `thrum-world-builder` outputs — exposing API friction, performance cliffs, or
  visual gaps immediately where both humans and AI agents can see them.
- **Make every showcase agent-verifiable and playable at once.** Human designers and AI agents iterate on the exact
  same runnable project: deterministic headless checks, automated visual captures, and interactive native/WebGPU play
  live side by side.
- **Build from a clean slate with high taste.** Starting fresh lets every showcase reflect Thrum's current renderer,
  physics, audio, weather, and asset standards from line one instead of carrying forward obsolete prototypes.

## The ambitions

1. **AAA-calibre visual and interactive craft.**
   *Atmospheric, cohesive, alive in motion.*
   Each showcase sets a high bar for lighting, weather, terrain, characters, sound, camera feel, and responsive
   gameplay — showing what ships out of the box when `thrum`, `thrum-world-builder`, and `thrum-assets` come together.

2. **Idiomatic public SDK exemplars.**
   *Readable, clean, copy-worthy.*
   Showcase code models how real games should be structured on `thrum`: concise scene setup, clean game-side state,
   and zero reliance on private engine internals or hidden editor files.

3. **Seamless mounting inside `thrum-studio`.**
   *Plug-and-play workspace integration.*
   Mounted on demand under `thrum-studio/projects/showcases/` via `./ws checkout showcases`, every showcase can be
   built, captured, and iterated alongside live engine and world-builder work without polluting the engine repository.

4. **Reproducible captures and automated smoke verification.**
   *Provable, regress-free, headless-friendly.*
   Every showcase ships deterministic entrypoints and visual smoke checks so regressions in rendering, simulation, or
   asset loading are caught automatically before anyone ships.

## Who it is for

- **Game developers and AI agents** learning idiomatic patterns for building 2D and 3D games with the `thrum` SDK.
- **Engine and world-builder contributors** validating end-to-end visual fidelity, performance, and asset workflows
  against real interactive scenes.
- **Players and visitors** experiencing interactive Thrum demos natively and on the web.

## What Thrum Showcases will not become

- **Not a home for engine crates or internal plumbing.** All engine code lives in
  [`thrum`](https://github.com/thrum-engine/thrum); showcases consume the public SDK as external game projects.
- **Not an asset generation or raw-scan pipeline.** Raw scans, botanical generators, and character/asset pipelines
  live in [`thrum-world-builder`](https://github.com/thrum-engine/thrum-world-builder), and finished kits live in
  [`thrum-assets`](https://github.com/thrum-engine/thrum-assets).
- **Not a port or archive of `valley-showcase`.** This repository starts clean and empty by design so new AAA SDK
  showcases can be built from scratch without legacy prototype debt.
