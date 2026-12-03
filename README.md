# @white-story/theme

Shared visual theme for all White Story sites: design tokens (CSS custom properties `--mw-*`), base styles and
self-hosted fonts. **The one source of the theme:** the website, the planner app and the love-story pages all load it
from here, by version tag.

## Install (in ws-web, ws-app, ws-lovestory)
```bash
npm i github:whitestory-croatia/ws-theme#v1.0.0
npm i -D sass
```
Always pin a tag (`#vX.Y.Z`). No login or key is needed: the repository is public (it holds only styles and
openly licensed fonts, which every visitor's browser downloads anyway).

## Changing the theme
1. Change it **here**, never inside an app (the apps have no copy of their own).
2. Bump `version` in `package.json` (see Versioning), add a Changelog line, commit, tag `vX.Y.Z`, push the tag.
3. In each app that should get the change: set the new tag in its `package.json`, `npm install`, check visually, deploy.

## Use
Global stylesheet (once per site):
```scss
@use '@white-story/theme';
```
Breakpoint mixins in any component stylesheet (mobile-first):
```scss
@use '@white-story/theme/_breakpoints.scss' as bp;

.mw-card-grid {
  grid-template-columns: 1fr;
  @include bp.mw-from(tablet) { grid-template-columns: repeat(2, 1fr); }
  @include bp.mw-from(desktop) { grid-template-columns: repeat(3, 1fr); }
}
```
Dark section: add `class="mw-theme-dark"`, which flips bg/ink/focus colours locally.

## Contents
| File | What |
|---|---|
| `src/index.scss` | Entry: fonts + tokens + base |
| `src/_tokens.scss` | All `--mw-*` values (colour, type scale, spacing, radius, motion, z-index) + `.mw-theme-dark` (flips bg/ink/focus and switches gold text to `#C2A57F`) |
| `src/_fonts.scss` | `@font-face` for EB Garamond (variable + italic), Manrope (variable), Great Vibes. Latin + Latin Extended only |
| `src/_base.scss` | Reset, typography, links, `:focus-visible` ring, reduced motion, `.mw-visually-hidden` |
| `src/_breakpoints.scss` | `mw-from()` / `mw-until()`: tablet 768, desktop 1024, wide 1440 |
| `src/fonts/` | `.woff2` files + SIL OFL 1.1 licences |

Cookie impact: none (no scripts, fonts are local files).

## Versioning
Semver via git tags, `package.json` `version` must match the tag.
- patch: value fixes · minor: new tokens/styles · major: renamed/removed tokens or visual breaking changes.

## Changelog
- **1.0.0** (2026-10-01): initial theme: tokens (deep gold for buttons, a separate gold-text token with a lighter value in dark sections, 4/8 px radius, fluid type scale), EB Garamond + Manrope + Great Vibes, base styles, breakpoints.
