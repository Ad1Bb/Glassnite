# Glassnite

**Your game library behind frosted glass. Built for a TV and a gamepad.**

![Glassnite main screen](docs/screenshots/glass-clear.jpg)

Glassnite is a fullscreen theme for Playnite. Three glass panels sit over your game's background art: the game list on the left, the cover in the middle, the logo and description on the right. Open a game and the panels slide into a details view with playtime, HowLongToBeat, achievements, screenshots and the full description. Every screen works with a controller, and the focused element is always clear from across the room.

## Highlights

- **Frosted glass over your games.** The cards blur the game's own background, so every game sets the mood of the whole screen.
- **Six game list styles**, from a plain list to rows and cards with the game's backdrop.
- **Three glass tones.** Clear, smoked or dark glass, switched on the fly.
- **Details that fill themselves.** HowLongToBeat, achievements, screenshots and game data appear when they exist and step aside when they don't. No empty boxes.
- **Screenshots in full screen.** Press A on the gallery to zoom a screenshot to the whole screen.
- **Large text option** for a TV across the room.
- **One look everywhere.** Menus, filters, settings, dialogs and notifications all match.
- **Plain XAML.** About 120 KB, no DLLs, nothing extra to install.

## Screenshots

### Game list styles

<table>
  <tr>
    <td align="center"><b>Standard</b><br><img src="docs/screenshots/main-standard.jpg" width="440" alt="Standard list"></td>
    <td align="center"><b>Large icon</b><br><img src="docs/screenshots/main-large-icon.jpg" width="440" alt="Large icon list"></td>
  </tr>
  <tr>
    <td align="center"><b>Capsules</b><br><img src="docs/screenshots/main-capsules.jpg" width="440" alt="Capsules list"></td>
    <td align="center"><b>Backdrop rows</b><br><img src="docs/screenshots/main-backdrop-rows.jpg" width="440" alt="Backdrop rows list"></td>
  </tr>
  <tr>
    <td align="center"><b>Backdrop cards</b><br><img src="docs/screenshots/main-backdrop-cards.jpg" width="440" alt="Backdrop cards list"></td>
    <td align="center"><b>Detail cards</b><br><img src="docs/screenshots/main-detail-cards.jpg" width="440" alt="Detail cards list"></td>
  </tr>
</table>

### Glass tones

<table>
  <tr>
    <td align="center"><b>Clear glass</b><br><img src="docs/screenshots/glass-clear.jpg" width="290" alt="Clear glass"></td>
    <td align="center"><b>Smoked glass</b><br><img src="docs/screenshots/glass-smoked.jpg" width="290" alt="Smoked glass"></td>
    <td align="center"><b>Dark glass</b><br><img src="docs/screenshots/glass-dark.jpg" width="290" alt="Dark glass"></td>
  </tr>
</table>

### Game details

<table>
  <tr>
    <td align="center"><b>Game details</b><br><img src="docs/screenshots/details-cuphead.jpg" width="440" alt="Game details"></td>
    <td align="center"><b>Game details</b><br><img src="docs/screenshots/details-thronefall.jpg" width="440" alt="Game details"></td>
  </tr>
  <tr>
    <td align="center"><b>Game details</b><br><img src="docs/screenshots/details-shadows.jpg" width="440" alt="Game details"></td>
    <td align="center"><b>Without the game list</b><br><img src="docs/screenshots/details-no-game-list.jpg" width="440" alt="Game details without the game list"></td>
  </tr>
  <tr>
    <td align="center"><b>Wide description</b><br><img src="docs/screenshots/details-wide-description.jpg" width="440" alt="Wide description"></td>
    <td align="center"><b>Screenshot zoom</b><br><img src="docs/screenshots/details-screenshot-zoom.jpg" width="440" alt="Screenshot in full screen"></td>
  </tr>
</table>

### Menus

<table>
  <tr>
    <td align="center"><b>Filters</b><br><img src="docs/screenshots/filters.jpg" width="290" alt="Filters"></td>
    <td align="center"><b>Game menu</b><br><img src="docs/screenshots/game-menu.jpg" width="290" alt="Game menu"></td>
    <td align="center"><b>Theme options</b><br><img src="docs/screenshots/theme-options.jpg" width="290" alt="Theme options"></td>
  </tr>
</table>

## Requirements

Playnite 10 (fullscreen theme API 2.10).

Every extension below is optional. Glassnite never breaks or leaves an empty space when one is missing.

| Extension | Author | What it adds | Without it |
|---|---|---|---|
| [Splash Plus](https://github.com/Ad1Bb/Splash-Plus) | Ad1Bb | An animated launch screen with the game's background, cover and logo, in 20 styles. It closes by itself once the game window appears | Playnite's plain launch screen |
| [Theme Options](https://github.com/ashpynov/ThemeOptions) | Artem Shpynov, Jono | The settings page for glass tone, list style and the other options | The theme runs on its defaults |
| [Extra Metadata Loader](https://github.com/darklinkpower/PlayniteExtensionsCollection) | darklinkpower | Game logos on the main screen and in game details | The game's name and art instead of the logo |
| [HowLongToBeat](https://github.com/Lacro59/playnite-howlongtobeat-plugin) | Lacro59 | Completion times and progress bars | The HLTB block disappears and game data takes its place |
| [Playnite Achievements](https://github.com/justin-delano/PlayniteAchievements) | justin-delano | Achievement progress, the latest unlock and badges in game details | Game data takes its place |
| [Screenshot Utilities](https://github.com/HerrKnarz/Playnite-Extensions) | HerrKnarz | The screenshot gallery and full-screen zoom in game details (with a provider such as Screenshot Utilities Steam Provider) | The game logo takes its place |

Splash Plus is the recommended companion: it gives every game launch the same look as the theme. Install it from the `.pext` file on its [Releases](https://github.com/Ad1Bb/Splash-Plus/releases/latest) page. The others are in Playnite's add-on browser.

## Installation

1. Download the latest `Glassnite_*.pthm` from [Releases](../../releases).
2. Drag the file onto the Playnite window, or open it with Playnite, and confirm the installation.
3. Choose Glassnite as the fullscreen theme: in fullscreen mode under **Settings → Visuals**, in desktop mode under **Settings → Appearance → Fullscreen**. Restart fullscreen mode if Playnite asks.

To install by hand, extract the `.pthm` file (it is a ZIP archive) into `Themes\Fullscreen\Glassnite` in your Playnite data folder.

## Theme options

With the Theme Options extension installed, these settings appear under **Settings → Theme Options**. Every change applies immediately.

| Option | Choices | Default |
|---|---|---|
| Glass tone | Clear glass, Smoked glass, Dark glass | Clear glass |
| Text size | Normal, Large | Normal |
| Blur behind cards | Low, Medium, High | Medium |
| Performance | Quality, Speed (no blur) | Quality |
| Game list style | Standard, Large icon, Capsules, Backdrop rows, Backdrop cards, Detail cards | Standard |
| HLTB on main screen | Main story, Main + extras, 100%, Hidden | Main story |
| Game list in details | On, Off | On |

## Controls

| Button | Main screen | Game details |
|---|---|---|
| A | Open game details | Select; zoom a screenshot; widen the description |
| B | | Back |
| X | Play | |
| Y | Search | |
| LB / RB | Switch filter preset | Previous / next game |
| Menu | Game menu | |
| View | Main menu | |
| Right stick click | Filters | |

## Languages

12 languages: English, Chinese (Simplified), Spanish, Portuguese (Brazil), Russian, Japanese, German, French, Italian, Polish, Ukrainian and Czech. The theme follows Playnite's interface language and reuses Playnite's own translations wherever they exist. Any other language falls back to English for the theme's own texts.

New languages are welcome as pull requests. Copy `Localization/en_US.xaml`, rename it to the Playnite language code (for example `de_DE.xaml`) and translate the values.

## License

Glassnite by Ad1Bb is released under the [MIT License](LICENSE).

The theme is built on Playnite's default fullscreen theme, © Josef Nemec, also under the MIT License. It uses the Segoe UI font that comes with Windows and bundles no fonts of its own.

---

Glassnite is a fan-made theme. It is not affiliated with or endorsed by Playnite or any other company. Game art in the screenshots belongs to its owners. All product names are trademarks of their owners.
