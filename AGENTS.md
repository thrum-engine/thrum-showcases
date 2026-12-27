# Thrum Showcases — Agent Guide

Read [VISION.md](VISION.md) first. It holds the north star, quality bar, and boundaries for every showcase built here.

## Non-Negotiable Rules

1. **Public `thrum` SDK only.** Every showcase must depend strictly on the public `thrum` Game SDK crate — never
   internal engine crates or custom renderer forks. If a showcase needs a rendering, physics, weather, water, world
   loading, or character capability the SDK does not yet expose, stop and surface/build that capability in
   [`thrum-engine/thrum`](https://github.com/thrum-engine/thrum).
2. **Pipeline-first assets (never hand-hack one-off assets in Blender).** Every environment asset, species, building,
   material, or character in a showcase must trace cleanly to:
   - a verified drop-in kit in [`thrum-engine/thrum-assets`](https://github.com/thrum-engine/thrum-assets), or
   - a reproducible, verified generator/pipeline in
     [`thrum-engine/thrum-world-builder`](https://github.com/thrum-engine/thrum-world-builder).
   If a showcase needs something new, harden `thrum-world-builder` and publish the verified kit to `thrum-assets` first.
3. **Keep Git thin.** Commit only Rust SDK source (`src/`, `Cargo.toml`), declarative world recipes, camera routes,
   visual-battery manifests, and lockfiles. Never commit cooked asset stores, build outputs (`target/`), capture videos,
   `.evidence/` runs, or duplicated binary assets.
4. **Judge in motion on both targets.** Every showcase must define deterministic camera routes and headless smoke tests
   verifiable on both Mac Metal and Chrome WebGPU (via `thrum mcp`, `thrum shot`, `thrum playtest`, and the visual
   battery).

## Working Inside `thrum-studio`

Mount this repository on demand from [`thrum-studio`](https://github.com/thrum-engine/thrum-studio):

```sh
./ws checkout showcases
eval "$(./ws env)"
```

Inside a showcase project, use `thrum check`, `thrum run`, `thrum playtest`, and `thrum mcp` directly against the
mounted studio `engine/`, `world-builder/`, and `assets/` checkouts.
