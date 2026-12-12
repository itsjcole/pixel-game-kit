# Pixel Game Kit

One kit for **shipping pixel games with AI**: characters & tiles, combat VFX, lit scenes/loops, and coded SFX — in a single clone.

Point your coding agent at this repo and build.

## What’s inside

| Folder | You use it for |
|--------|----------------|
| [`pixel-art/`](./pixel-art) | Characters, walk cycles, tilesets, UI chrome, procedural sprites (Python pipeline) |
| [`pixelfx/`](./pixelfx) | Hit sparks, explosions, status FX, UI juice — coded effects + sheet export |
| [`pixelcore/`](./pixelcore) | Lit multi-plane scenes, loops, posters, full-screen looks (WebGL2 engine + skill) |
| [`plinkfx/`](./plinkfx) | Game SFX as code + tiny Web Audio player + WAV/OGG export |
| [`earshot/`](./earshot) | Plain-language SFX for coding agents — CPU synthesis, export audio files |

**Typical agent flow:** generate base sprites (`pixel-art`) → add impact/VFX (`pixelfx`) → compose scenes & motion (`pixelcore`) → add SFX (`plinkfx` or `earshot`).

## Quick start

```bash
git clone --depth 1 https://github.com/itsjcole/pixel-game-kit.git
cd pixel-game-kit
```

Or grab the release zip: [Releases](https://github.com/itsjcole/pixel-game-kit/releases).

Then open the folder your task needs and follow that pack’s own `README` / `SKILL.md`.

### Agent prompt (drop-in)

```text
Use Pixel Game Kit in this workspace.
- Sprites / tiles / walk cycles → pixel-art/
- Combat & juice VFX → pixelfx/
- Lit scenes, loops, posters → pixelcore/
- Catalogued game SFX (Web Audio) → plinkfx/
- Plain-language SFX for agents (CPU make → wav/ogg) → earshot/
Keep each pack’s LICENSE when you copy files into the game.
```

## Requirements (by pack)

- **pixel-art** — Python 3.9+, Pillow  
- **pixelfx** — Node (export tools); sheets or runtime painter in-game  
- **pixelcore** — Node 22+, Chrome/Chromium for scripts  
- **plinkfx** — Node/browser Web Audio; optional CLI export  
- **earshot** — Python 3.10+; `pip install -e ./earshot` then `earshot make "…" -o out.wav`

## License

MIT components from open upstream projects, kept in each folder. See [`NOTICE.md`](./NOTICE.md). Keep `LICENSE` (and `NOTICE` where present) when you redistribute.
