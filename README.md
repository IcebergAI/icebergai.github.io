# icebergai.github.io

The IcebergAI organization landing page — <https://icebergai.github.io/>.

GitHub serves an org's Pages **root** exclusively from a repo named `<org>.github.io`,
which is this one. Every other repo publishes as a *project* site under its own path:

| Site | Served from |
|------|-------------|
| <https://icebergai.github.io/> | this repo |
| <https://icebergai.github.io/IcebergTTX/> | `IcebergAI/IcebergTTX` → `website/` |
| <https://icebergai.github.io/IcebergEBS/> | `IcebergAI/IcebergEBS` |
| <https://icebergai.github.io/IcebergSCA/> | `IcebergAI/IcebergSCA` → `website/` |

So this site is a hub: it links out to each project's own docs. It does not host them.

## Layout

- `docs/index.md` — the single landing page. Its project list mirrors the org profile
  README in [`IcebergAI/.github`](https://github.com/IcebergAI/.github/blob/main/profile/README.md);
  keep the two in sync when a project ships or a new one appears.
- `docs/stylesheets/iceberg.css` — the shared Iceberg design system (tokens + Material
  theme mapping), copied verbatim from `IcebergTTX/website/docs/stylesheets/`. Re-sync it
  wholesale rather than editing it here.
- `docs/stylesheets/site.css` — the rules unique to this landing page.
- `docs/fonts/`, `docs/assets/` — self-hosted Archivo / JetBrains Mono / Spectral, and the
  IcebergAI logo set.

## Build

```sh
pip install zensical==0.0.50
zensical serve          # http://localhost:8000
zensical build --clean  # → site/
```

Every pull request builds the site with read-only permissions through
[`.github/workflows/pr-build.yml`](.github/workflows/pr-build.yml).
Pushes to `main` that touch `docs/`, `zensical.toml`, or the workflow deploy via
[`.github/workflows/docs.yml`](.github/workflows/docs.yml).
