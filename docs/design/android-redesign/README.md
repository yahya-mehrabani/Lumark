# Lumark — Android UI/UX Redesign Mockups

High-fidelity HTML/CSS mockups for the Lumark Android app redesign.
Material 3 design language, turquoise accent preserved, full Light/Dark
theme coverage, RTL/Persian ready.

## Viewing

Open `index.html` in any browser (no build step required). Fonts and icons
load from Google Fonts CDN — an internet connection is needed only for
the first paint of typography and icons.

## Pages

| File | Contents |
|------|----------|
| `index.html` | Design system: color palettes (Light/Dark), typography scale, spacing system, key metrics |
| `screens-core.html` | Document reading, Home, Tab switcher, Navigation drawer |
| `screens-tools.html` | Search, TOC bottom sheet, Fullscreen mode, Print preview |
| `screens-dialogs.html` | About dialog, Settings screen |
| `styles.css` | Shared design-system stylesheet (phone frames + all components) |

## Design summary

- **Tab strip removed** → dedicated tab switcher (header badge icon → full-screen card overview). Saves ~48dp.
- **Floating toolbar removed** → actions distributed to header / overflow / gestures. Saves ~56dp.
- **Header simplified** → icon-only, 56dp, no logo/app name/filename in reading header.
- **Theme toggle** lives in the header only (removed from drawer).
- **Fullscreen** → no "Esc" text; Android Back or tap × to exit; scroll position preserved.
- **TOC** → bottom sheet with preserved scroll position, nested headings, active-section highlight.
- **Print preview** → 20mm-equivalent page margins, professional typography.
- **About dialog** → Material 3 text button, improved copy.
- **Settings** → full screen (not a dialog), segmented controls, switches, zoom slider.
- **Net reading-space gain:** ~112–136dp per screen.

## Screens covered (each in Light + Dark)

1. Document reading
2. Home (recent documents, RTL filenames)
3. Tab switcher
4. Navigation drawer
5. Search
6. TOC bottom sheet
7. Fullscreen reading
8. Print preview
9. About dialog
10. Settings
