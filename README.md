# GamRef Asset Packs

Public **mirror** of three MIT open-source pixel / VFX packs used by [GamRef](https://github.com/itsjcole) MCP (`list_assets` / `get_asset`).

> **Not GamRef-original art.** We redistribute for reliable agent downloads. Keep each pack’s `LICENSE` (and `NOTICE.md` when present).

## Layout

| Folder | Upstream | Role |
|--------|----------|------|
| [`pixelfx/`](./pixelfx) | [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | Coded pixel VFX + export tools |
| [`pixelcore/`](./pixelcore) | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | Lit pixel scene engine + agent skill |
| [`pixel-art/`](./pixel-art) | [ervareza/agent-skill-pixel-art](https://github.com/ervareza/agent-skill-pixel-art) | PixelForge pipeline (Python) |

## Download

```bash
# whole mono-repo
git clone --depth 1 https://github.com/itsjcole/gamref-asset-packs.git
# or zip
curl -L https://codeload.github.com/itsjcole/gamref-asset-packs/zip/refs/heads/main -o packs.zip
```

GamRef servers may also serve per-pack archives from a synced checkout (`pixelfx/`, `pixelcore/`, `pixel-art/` as siblings).

## License

See root [`NOTICE.md`](./NOTICE.md) and each folder’s `LICENSE`.
