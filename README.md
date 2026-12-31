# Oblivion Theme

Home Assistant themes in the GMUNK *Oblivion* movie UI language.

Author: **futuristicvlad**

![Oblivion dark desktop](docs/screenshots/dark-desktop.png)

This repository is the **theme-only** Marketplace package. Dashboard cards and the optional font loader live in [lyte/ha-oblivion](https://github.com/lyte/ha-oblivion).

## Themes

- **Oblivion** — dark and day modes
- **Oblivion Lite** — dark and day modes, with no glow and no animation

`themes/ha-oblivion.yaml` is copied from the cards repo, where it is generated from the shared token source.

## Install

### Marketplace

1. Add this repository in **Settings → Marketplace** as a theme.
2. Install the cards separately from [lyte/ha-oblivion](https://github.com/lyte/ha-oblivion).
3. Reload themes, then pick **Oblivion** or **Oblivion Lite** in your profile.

### Manual

1. Copy `themes/ha-oblivion.yaml` into your Home Assistant `themes` folder.
2. Confirm `configuration.yaml` still has:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

3. Reload themes and select **Oblivion** or **Oblivion Lite**.

The theme works without card-mod. Cards are optional. For the Oblivion typefaces without installing the cards, load `oblivion-fonts.js` from the cards repo with `frontend.extra_module_url`.

## Screenshots

| Dark | Day | Lite |
| --- | --- | --- |
| ![Dark](docs/screenshots/dark-desktop.png) | ![Day](docs/screenshots/day-desktop.png) | ![Lite](docs/screenshots/lite-desktop.png) |

## Sync

A GitHub Action in this repository downloads `themes/ha-oblivion.yaml` from [lyte/ha-oblivion](https://github.com/lyte/ha-oblivion) and opens a pull request when the file changes. No extra secret is required.

## License

MIT. Credit: futuristicvlad
