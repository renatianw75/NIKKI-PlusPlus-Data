# nikki-data-pipeline

Public packaged catalog data releases for **NIKKI++**.

This repository hosts sanitized offline catalog metadata and packaged data snapshots via **GitHub Releases** (no scraping or sanitization scripts are stored here).

## Current Release: `v3.0.4`

- **Archive**: `nikki-data-v3.0.4.zip` (`286.32 MB` / `300,232,205` bytes)
- **SHA256**: `451586a07f93ec7f4473f09303336d38f248110276250c098d983f9ad577282a`

### Counts

- Base clothes: **4455** (glow-up variants: 2264, evolution variants: 2972)
- Icon index entries: **9691**
- Suits: **364** | Palettes: **19** | Tags: **38** | Dyeable clothes: **3899**
- Makeup sets: **114** | Makeup items: **592**

### Archive Layout

Extracting `nikki-data-v3.0.4.zip` yields a `data/` directory containing:

- Metadata JSONs: `meta.json`, `makeup_meta.json`, `clothes.json`, `suits.json`, `makeups.json`, `makeup_catalog.json`, `makeup_sets.json`, `icon_index.json`, `palettes.json`, `tags.json`
- Multilingual dictionaries: `locales/zh.json`, `locales/tw.json`, `locales/en.json`, `locales/ja.json`
- Local images: `images.pak`, `images/clothes/`, `images/details/`
- Precomputed caches: 7 `.npz` files (including `factor_cache_3.0.4.npz`)
