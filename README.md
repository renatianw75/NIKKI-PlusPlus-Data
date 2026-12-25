# NIKKI-PlusPlus-Data

Packaged catalog data releases for **NIKKI++** ([software repository](https://github.com/renatianw75/NIKKI-PlusPlus)).

This repository hosts sanitized offline catalog metadata and packaged data snapshots via **GitHub Releases**. No scraping or sanitization scripts are stored here.

数据快照仓库：只发布打包好的目录数据，不含抓取与清洗脚本。软件本体见上方链接。

## Current Release: `v3.0.5`

- **Full Archive**: `nikki-data-v3.0.5.zip` (`339.91 MB` / `356,424,171` bytes)
  - SHA256: `d0c90ec1a9fb84ff45ebc2d447cf826c93c350b828ef50fd512386b6b65c6455`
- **Incremental Patch (v3.0.4 → v3.0.5)**: `winshu.zip` (`62.70 MB` / `65,746,268` bytes)
  - SHA256: `230ae0051b0bcb419564091356f2f14f47634290ad600fbe5455edd266292b29`

### Counts

- Base clothes: **4455** (glow-up variants: 2264, evolution variants: 2972)
- Icon index entries: **9691**
- Suits: **364** (variants: **534**, total forms/images: **898**, suit-makeup links: **54**)
- Palettes: **19** | Tags: **38** | Dyeable clothes: **3899**
- Makeup sets: **114** | Makeup items: **592**

### Archive Layout

Extracting `nikki-data-v3.0.5.zip` yields a `data/` directory containing:

- Metadata JSONs: `meta.json`, `makeup_meta.json`, `clothes.json`, `suits.json` (enriched with `variants`, `description_zh/en`, `makeup_set_ids`, `all_makeup_set_ids`, `has_image`), `makeups.json`, `makeup_catalog.json`, `makeup_sets.json`, `icon_index.json`, `palettes.json`, `tags.json`
- Multilingual dictionaries: `locales/zh.json`, `locales/tw.json`, `locales/en.json`, `locales/ja.json` (now includes `outfit_descriptions` for `zh` / `en`)
- Local images: `images.pak` (`clothes/` 9691, `details/` 4455, `makeups/` 592, `makeup_details/` 592, `outfits/` 898)
- Precomputed caches: 7 `.npz` files (including `factor_cache_3.0.5.npz`)

Extracting `winshu.zip` yields `NIKKI++/data/` containing only the v3.0.4 → v3.0.5 delta:

- `meta.json`, `suits.json`, `locales/{zh,tw,en,ja}.json`, `factor_cache_3.0.5.npz`, and `images/outfits/*.webp` (898 files)

## Data Sources / 数据来源

This data is curated from the following upstream projects, with thanks:

- **Infinity Nikki Toolkit （暖立方）** (https://github.com/sumopenny/Infinity-Nikki-Toolkit, MIT License): clothing / suit / makeup / palette / tag catalog and icon mappings.
- **gongeo.us tracker** (https://github.com/dastrokes/gongeo.us-nikki-tracker): English entries, Traditional Chinese and Japanese item names, item validation.

本数据整理自暖立方（目录与图标映射）与 gongeo 共鸣录（英文词条、繁日部件名、部件校验），特此致谢。

Game names, item names, and artwork are the property of Papergames / Infold Games. This is an unofficial fan project, not affiliated with Papergames or Infold Games.

游戏名称、部件名与图片素材版权归叠纸游戏 / Infold Games 所有。本项目为非官方粉丝作品，与叠纸游戏 / Infold Games 无关。

## License / 许可证

The curated data compilation is released under the **PolyForm Noncommercial License 1.0.0**: free for noncommercial use; redistribution must retain the LICENSE file and Required Notice. Videos, livestream demonstrations, and voluntary donations are not treated as commercial purposes; selling the data or paid services are. Game assets themselves are not licensed under these terms. See `THIRD_PARTY_NOTICES.md` for upstream attributions.

数据整理成果以 PolyForm Noncommercial 1.0.0 发布：非商业免费使用，再分发保留 LICENSE 与 Required Notice；视频/直播/自愿打赏不算商用，出售数据或收费服务算。游戏素材不在授权范围内。
