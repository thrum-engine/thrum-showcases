# Thrum Showcases

Clean-slate AAA-calibre runnable SDK showcases built from scratch on [`thrum-engine/thrum`](https://github.com/thrum-engine/thrum),
combining finished kits from [`thrum-engine/thrum-assets`](https://github.com/thrum-engine/thrum-assets) and authored
content from [`thrum-engine/thrum-world-builder`](https://github.com/thrum-engine/thrum-world-builder).

This repository intentionally starts as a clean, empty scaffold — with zero legacy `valley-showcase` files — ready for
new showcases built cleanly against Thrum's public Game SDK. See [VISION.md](VISION.md) for the north-star goals and
boundaries.

## Ecosystem

- Engine & Game SDK: [`thrum-engine/thrum`](https://github.com/thrum-engine/thrum)
- Unified studio workspace: [`thrum-engine/thrum-studio`](https://github.com/thrum-engine/thrum-studio)
- Creation toolchain: [`thrum-engine/thrum-world-builder`](https://github.com/thrum-engine/thrum-world-builder)
- Drop-in 3D asset kits: [`thrum-engine/thrum-assets`](https://github.com/thrum-engine/thrum-assets)

## Mounting inside `thrum-studio`

Inside a [`thrum-studio`](https://github.com/thrum-engine/thrum-studio) checkout, mount this repository into the
gitignored `projects/showcases/` slot on demand:

```sh
./ws checkout showcases
```

This clones `https://github.com/thrum-engine/thrum-showcases.git` onto `main` at `thrum-studio/projects/showcases/`.
