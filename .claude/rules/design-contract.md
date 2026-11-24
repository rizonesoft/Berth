---
trigger: always_on
---
# Design Contract Rule

## Contract
- Authoritative UI contract: `design/SPEC.md` and approved mockups in `design/mockups/main-window-light.png` and `design/mockups/main-window-dark.png`.
- Changes to look, copy, or behavior update `design/SPEC.md` first in the same commit range.

## Tokens and icons
- Token source: `design/tokens.json`, generated into `src/Berth/Theme/Tokens.Light.xaml`, `src/Berth/Theme/Tokens.Dark.xaml`, and `src/Berth/Theme/Tokens.HighContrast.xaml` via `scripts/build-tokens.py`.
- Brand and tray icons live in `assets/icon/berth-icon.svg` and `assets/icon/berth.ico`.

## Never
- Never add raw `#RRGGBB` or `0xRRGGBB`, hardcoded `rgb()` or `ColorF`, or literal spacing, radius, or font size where a token in `design/tokens.json` exists.
- Never add an inline unmanaged SVG, an emoji as an icon, or an unapproved backdrop.
- Never edit generated `src/Berth/Theme/Tokens.*.xaml` files by hand.

## Static lint
- Run `python scripts/design-lint.py` (`strict` mode, `.conclave/design-lint.json`, enforced by `scripts/hooks/pre-commit`).

## Rendered check
- Run `pwsh scripts/render-window.ps1` from the repository root to render built Berth window surfaces off-screen to `build/renders/` in light and dark themes.
