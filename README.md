[![GBIF Hosted Portal](https://docs.gbif.org/style/gbif-hosted-portal.svg)](https://github.com/gbif/hosted-portals)
[![Build Status](https://builds.gbif.org/job/hp-swissnatcoll/badge/icon)](https://builds.gbif.org/job/hp-swissnatcoll/lastBuild/console)
<!-- License badge example: [![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY%2D-SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/) -->

# GBIF Hosted Portal: SwissNatColl

_Last updated: 2026-12-03_

This Jekyll website — **[swissnatcoll.ch](https://swissnatcoll.ch)** ([staging](https://swissnatcoll.hp.gbif-staging.org/)) — uses a theme and biodiversity widgets developed by the GBIF network.
General editing documentation: [gbif/hosted-portals](https://github.com/gbif/hosted-portals) · [theme documentation](https://hp-theme.gbif-staging.org/documentation-intro).

## Repository map

| Folder / file | What it contains |
|---|---|
| [`en/`](en/) | **All site pages** (English, the root language) |
| [`de/`](de/) · [`fr/`](fr/) · [`it/`](it/) | Placeholders for future translations |
| [`_data/`](_data/) | Menus, home page blocks, image credits, events, colours, translations (YAML) |
| [`_includes/`](_includes/) | Reusable HTML snippets inserted into pages |
| [`_posts/`](_posts/) | News items (shown on `/news/`) |
| [`_sass/`](_sass/) | Custom styles (tables, info boxes, stats) |
| [`assets/`](assets/) | Images, GIFs and map style files |
| [`example-pages/`](example-pages/) | Templates and draft/working pages |
| [`HTML_files/`](HTML_files/) | Stand-alone HTML prototypes (not linked in the site) |
| `_config*.yml` | Site settings (title, colours, analytics). `_config.yml` = production |
| `404.md`, `archive.md`, `privacy.md`, `colorChart.md` | Error page, news archive, privacy policy, internal colour chart |

## Quick "where do I edit…?"

- **Top menu** → [`_data/navigation.yml`](_data/navigation.yml)
- **Left side menu of guide pages** → [`_data/sideNavigation.yml`](_data/sideNavigation.yml)
- **Home page** → [`en/home.md`](en/home.md) + [`_data/home.yml`](_data/home.yml)
- **Banner images & credits** → [`_data/images.yml`](_data/images.yml) + [`assets/images/`](assets/images/)
- **Footer logos** → [`_data/footer.yml`](_data/footer.yml)
- **Add a news item** → [`_posts/`](_posts/)

> Powered by [GBIF](https://www.gbif.org/)
