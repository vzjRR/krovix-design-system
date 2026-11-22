# KROVIX brand usage

Publisher: Krovix Team. Brand Kit v1.0, integrated in design-system 0.2.0 on 22 November 2026.

All 23 files from `KROVIX_Brand_Kit.zip` are bundled unchanged in `assets/brand/`, including the kit's README, PDF guide, brand board and approved concept. `tokens/brand.json` records the archive and file SHA-256 hashes, compatibility aliases and palette references. Import that inventory through `@krovix/design-system/brand.json`, or fetch it from a static installation.

![Brand assets in the interactive catalog](brand.png)

## Choose an asset

| Use | File beneath `assets/brand/` |
| --- | --- |
| Primary logo on dark backgrounds | `krovix-transparent.png` or `krovix-primary-dark.png` |
| Horizontal lockup | `krovix-horizontal.png` |
| White monochrome | `krovix-white-monochrome.png` / `.svg` |
| Gold monochrome | `krovix-gold-monochrome.png` / `.svg` |
| Compact identity on dark surfaces | `krovix-icon-transparent.png` / `.svg` |
| Compact identity on light surfaces | `krovix-icon-dark.png` / `.svg` |
| App icon | `krovix-app-icon-1024.png` |
| Sized icons | `krovix-icon-128.png`, `krovix-icon-256.png`, `krovix-icon-512.png` |
| Browser favicon | `krovix-favicon.ico` |
| Approved visual reference | `approved-concept.png` |
| Visual presentation | `brand-board.png` |
| Supplied usage guide | `KROVIX_Brand_Guide.pdf` |

The kit also includes SVG versions of the transparent, primary-dark and horizontal logos. SVG and icon exports are geometric reconstructions, not pixel-perfect traces of the approved concept. Compare them with the approved artwork before final trademark or production use. The board is a presentation, not an inventory of delivered fonts or formats: no Exo 2, Inter or ICNS file is supplied. Existing licensed system fonts remain bundled and unchanged.

Use the primary logo on dark backgrounds; choose white or gold monochrome where contrast requires it. Preserve clear space and aspect ratio. Avoid stretching, recoloring, shadows and busy backgrounds. Theme accents must not recolor the logo. In the catalog, full logos sit on a dark navy surface even when a light theme is selected.

```js
import { assetUrl, themeOf } from '@krovix/design-system';

const logo = document.querySelector('#brand-logo');
logo.src = assetUrl(themeOf('krovix-gilded').logo);
logo.alt = 'Krovix';
```

## Palette and themes

The guide references existing Gilded tokens. No theme token values change in this update.

| Role | Color | Gilded token |
| --- | --- | --- |
| Dark navy | `#05080f` | `--bg-solid` |
| Primary gold | `#d4b26a` | `--accent` |
| Champagne | `#f6e7b8` | First stop of `--grad-accent` |
| Silver-white | `#e9edf5` | `--text` |
| Gold shadow | `#a9823f` | Last stop of `--grad-accent` |

All six signature themes now use kit icons. Sapphire and Arctic use the dark-backed icon for contrast; the other signature themes use the transparent icon. Classic and Light retain their unbranded registry metadata.

## Compatibility and provenance

Existing URLs remain valid and now contain the corresponding kit artwork:

| Legacy path | Kit replacement |
| --- | --- |
| `assets/krovix-mark.png` | `krovix-icon-transparent.png` |
| `assets/krovix-badge.png` | `krovix-icon-dark.png` |
| `assets/krovix-gold.png` | `krovix-gold-monochrome.png` |
| `assets/logo.svg` | `krovix-icon-transparent.svg` |
| `assets/app-icon.png` | `krovix-app-icon-1024.png` |

Keep image sizing proportional when updating consumers; the kit's dimensions differ from the former artwork. `SOURCE.json` remains the historical Event Studio extraction record. The brand inventory records this replacement separately. Source notices and font licenses remain in force; adding these files grants no new license to the code or brand assets.
