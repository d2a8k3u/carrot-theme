<p align="center">
  <img src="icon.svg" width="72" alt="">
</p>

<h1 align="center">Carrot</h1>

<p align="center">
  A warm, red-accented theme for <a href="https://github.com/l0ng-ai/openidea">OpenIDEA</a> and <a href="https://code.visualstudio.com">VS Code</a> in thirteen shades: four from pure black to white, plus dim, high-contrast, red-green and orange-accent versions.
</p>

<p align="center">
  <a href="https://github.com/l0ng-ai/openidea"><img src="https://img.shields.io/badge/OpenIDEA-plugin-d40000" alt="OpenIDEA plugin"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=d2a8k3u.carrot-theme"><img src="https://img.shields.io/badge/VS_Code-extension-d40000" alt="VS Code extension"></a>
  <a href="#accessibility"><img src="https://img.shields.io/badge/contrast-WCAG_AA-2b5c97" alt="Contrast: WCAG AA"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/d2a8k3u/carrot-theme" alt="License"></a>
</p>

![Carrot Black](screenshots/carrot-black.png)

## Design

Red marks what you need to find fast: keywords, focus, the active tab, primary buttons and the caret. Everything else sits on warm greys, and lists and trees select in grey, not in colour.

- Every text colour meets WCAG AA on the background it is drawn on, comments, line numbers and terminal colours included.
- Added, modified and conflicting lines differ in both the line background and the gutter mark.
- Keywords are italic and types are bold, so the structure of the code shows before you read it.
- Carrot sets every coloured token OpenIDEA exposes except shadows, scrollbars and window buttons, so no stock blue shows up in tabs, toolbars, search results or notifications.

## Shades

Every shade is a UI theme with a matching editor colour scheme.

### Black, Dark, Light and White

The standard shades, from an OLED black to pure white.

| Carrot Black | Carrot Dark |
| :---: | :---: |
| ![Carrot Black](screenshots/carrot-black.png) | ![Carrot Dark](screenshots/carrot-dark.png) |
| **Carrot White** | **Carrot Light** |
| ![Carrot White](screenshots/carrot-white.png) | ![Carrot Light](screenshots/carrot-light.png) |

### Dim

Carrot Dim is a softer dark on a lighter grey with less contrast between text and background, for long evenings when Dark feels harsh. Text still meets WCAG AA.

![Carrot Dim](screenshots/carrot-dim.png)

### High Contrast

Carrot Dark High Contrast and Carrot Light High Contrast hold every text colour at WCAG AAA (7:1 or more) and draw borders and indent guides stronger. Use them for low vision, bright rooms or projectors.

| Carrot Dark High Contrast | Carrot Light High Contrast |
| :---: | :---: |
| ![Carrot Dark High Contrast](screenshots/carrot-dark-high-contrast.png) | ![Carrot Light High Contrast](screenshots/carrot-light-high-contrast.png) |

### Red-Green

Black, Dark, Light and White each come in a Red-Green version for protanopia and deuteranopia. Added, modified, conflicting and untracked changes use blue, amber, teal and violet instead of green, blue, orange and red. Errors are darker than warnings, and in the light shades strings are blue so they stay apart from keywords. Red stays as the UI accent, and the terminal keeps the standard ANSI colours.

| Carrot Dark Red-Green | Carrot Black Red-Green |
| :---: | :---: |
| ![Carrot Dark Red-Green](screenshots/carrot-dark-red-green.png) | ![Carrot Black Red-Green](screenshots/carrot-black-red-green.png) |
| **Carrot Light Red-Green** | **Carrot White Red-Green** |
| ![Carrot Light Red-Green](screenshots/carrot-light-red-green.png) | ![Carrot White Red-Green](screenshots/carrot-white-red-green.png) |

### Orange

Carrot Dark Orange and Carrot Light Orange move the accent to orange: focus, the active tab, buttons, links, the editor selection and the caret. Code colours are the same as in Dark and Light.

| Carrot Dark Orange | Carrot Light Orange |
| :---: | :---: |
| ![Carrot Dark Orange](screenshots/carrot-dark-orange.png) | ![Carrot Light Orange](screenshots/carrot-light-orange.png) |

## Install

### OpenIDEA

In OpenIDEA, open **Settings › Plugins › Available**, search for **Carrot Theme** and install it. Then pick a shade in **Settings › Appearance › Theme**.

To install from source instead, download or clone this repository, choose **Install Plugin from Disk…** from the gear icon in **Settings › Plugins** and pick the `carrot-theme` folder.

Like the editor colours but not the UI? Every shade is also a colour scheme in **Settings › Editor › Color Scheme**, so you can use it with any UI theme.

### VS Code

Install **Carrot Theme** from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=d2a8k3u.carrot-theme), or from [Open VSX](https://open-vsx.org/extension/d2a8k3u/carrot-theme) in Cursor, VSCodium and other editors built on VS Code. Then run **Preferences: Color Theme** and pick a shade. The High Contrast shades are VS Code high-contrast themes. Screenshots from VS Code are in [vscode/README.md](vscode/README.md).

## Accessibility

| Shades | Text | Other |
| --- | --- | --- |
| Black, Dark, Light, White, Dim, Orange | at least 4.5:1 (WCAG AA) | accent, caret and gutter marks at least 3:1 |
| Dark High Contrast, Light High Contrast | at least 7:1 (WCAG AAA) | accent, caret and gutter marks at least 3:1 |
| Red-Green versions | at least 4.5:1 (WCAG AA) | paired states stay apart under simulated protanopia and deuteranopia |

Syntax colours are measured against the editor background and the current line. Plain code text is also measured on selections, diff lines, search results and the debugger line. UI labels and the change colours in the project tree are measured on panels, popups, hovered and selected rows, terminal colours on the console. Whitespace markers, indent guides and the terminal's black and white are decorative and are not held to these ratios.

The Red-Green check simulates both deficiencies (Machado et al., 2009) and compares added, modified, deleted and conflicting changes, errors against warnings, and keywords against strings.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
