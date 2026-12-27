# Thrum Showcases

**Clean-slate AAA-calibre games and interactive worlds built strictly on the public [Thrum](https://github.com/thrum-engine/thrum) Game SDK — proving the engine, [Thrum World Builder](https://github.com/thrum-engine/thrum-world-builder), and [Thrum Assets](https://github.com/thrum-engine/thrum-assets) together under real visual-battery pressure.**

Most engine demo repositories become stale one-off scenes wired to private engine internals. **Thrum Showcases** exists
to solve the opposite problem: every showcase here is a **real, idiomatic public-SDK game** whose worlds, characters,
and assets come reproducibly from `thrum-world-builder` and `thrum-assets` — turning every gap we hit into an upstream
improvement for all Thrum creators.

| Dynamic Skies, Weather & Water (`thrum`) | Procedural AAA Landscapes (`thrum-world-builder`) | Expressive Characters (`thrum-world-builder`) |
| --- | --- | --- |
| ![Sunset ocean waves and golden cumulus clouds rendered in Thrum](https://raw.githubusercontent.com/thrum-engine/thrum/main/site/pictures/coast-1600.webp) | ![Golden sunset mist above a forested river bend](https://media.githubusercontent.com/media/thrum-engine/thrum-world-builder/main/landscapes/docs/images/river-bend.png) | ![Real-time smiling character portrait](https://raw.githubusercontent.com/thrum-engine/thrum-world-builder/main/craft/docs/images/orla-smile.jpg) |

*The craft bar our clean-slate SDK showcases are bringing together across rendering, biomes, architecture, and characters.*

Read **[VISION.md](VISION.md)** for the north star and boundaries, and **[AGENTS.md](AGENTS.md)** for the SDK-only and
pipeline-first rules.

---

## Status: Clean Slate Ready for Showcase #1

This repository intentionally starts **clean and empty** — with zero legacy `valley-showcase` code or internal-crate
workarounds — so every showcase built here exercises Thrum's public 3D SDK, dynamic weather/water, walkable buildings,
characters, and verified `thrum-assets` kits from line one.

*(The earlier prototype remains archived for historical reference at
[`ryannel/valley-showcase`](https://github.com/ryannel/valley-showcase).)*

### What Every Showcase Proves
- **Public SDK only:** Built strictly against `thrum-engine` (zero private engine-crate backdoors).
- **Pipeline-first assets:** Every species, prop, building, and character traces to `thrum-assets` or reproducible
  `thrum-world-builder` recipes — no one-off hand-hacked Blender blobs.
- **Thin in Git:** Rust SDK code, declarative recipes, camera routes, and lockfiles only (no cooked builds or duplicate
  binary packs).
- **Automated visual battery:** Deterministic routes and headless checks verified on both Mac Metal and Chrome WebGPU.

---

## How to Use

Mount `thrum-showcases` on demand inside a [`thrum-studio`](https://github.com/thrum-engine/thrum-studio) checkout (it
lives in the gitignored `projects/` slot so `thrum-studio` stays lightweight):

```sh
git clone --recursive https://github.com/thrum-engine/thrum-studio.git
cd thrum-studio
./ws setup
./ws checkout showcases
eval "$(./ws env)"
```

This clones `https://github.com/thrum-engine/thrum-showcases.git` onto `main` at `thrum-studio/projects/showcases/`,
wired directly to your local `engine/`, `world-builder/`, and `assets/` checkouts.

---

## Ecosystem

- **Engine & Game SDK:** [`thrum-engine/thrum`](https://github.com/thrum-engine/thrum)
- **Unified studio workspace:** [`thrum-engine/thrum-studio`](https://github.com/thrum-engine/thrum-studio)
- **Authoring toolchain:** [`thrum-engine/thrum-world-builder`](https://github.com/thrum-engine/thrum-world-builder)
- **Drop-in 3D asset kits:** [`thrum-engine/thrum-assets`](https://github.com/thrum-engine/thrum-assets)
