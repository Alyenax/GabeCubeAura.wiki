# What’s new in GabeCubeAura 1.6.0

GabeCubeAura 1.6.0 adds standalone Faceplate clocks, per-game artwork controls and prepared Home playback, with more flexible setup and performance improvements.

## Nine Faceplate clocks

Five analog faces and four digital/calendar layouts, six colour palettes, independent Home/game choices, AM/PM options and English/French dates.

New configurations default to **Fixed minute**, about **60 transfers per hour**, independently for Home and games. Updating or switching between Stable and Beta preserves existing saved modes, including **Conservative** at about **15 transfers per hour**.

![The nine clock faces and six palettes in 1.6.0](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/v1.6.0/clocks-overview.gif)

[Browse the visual clock guide](https://github.com/Alyenax/GabeCubeAura/wiki/Clocks).

## Artwork where you choose a game

Open **JSAUX Faceplate artwork…** from a game’s Steam library menu when a Faceplate is connected. Edit that game’s artwork and layout; use the customized-game list in Settings to revisit choices or restore the default. Prepared copies, other games and Home artwork are kept.

[Artwork guide](https://github.com/Alyenax/GabeCubeAura/wiki/Faceplate-Artwork).

## A prepared library at Home

Play prepared artwork in order or randomly, changing every 5, 15 or 30 minutes, or every hour. The slideshow reuses local media.

[Home library](https://github.com/Alyenax/GabeCubeAura/wiki/Home-Library).

## Setup stays flexible

The guide is optional. An interrupted setup no longer locks normal controls, Settings, updates or Faceplate displays. **Restart setup** starts the guide again while keeping active settings, keys and media. It archives the old attempt when possible; an unusable file or failed archive does not prevent a fresh start. Progress can remain in memory for the current session if its file cannot be used. Old guide records are not replayed over saved settings at startup.


[First-time setup and restart](https://github.com/Alyenax/GabeCubeAura/wiki/First-Setup).

## Control and refinements

- **Faceplate Priority** provides Automatic, GCA Priority and Other app modes, plus allowances for Decky Animated Screensaver and Decky Vocal Assistant.
- Audio Sync, Screen Sync and LED reads reduce repeated background work. These changes do not promise a particular game frame-rate gain.
- Failed weather requests use a shorter, bounded recovery window.
- The game artwork editor uses the native Steam return flow and keeps its summary card aligned with the controls.
- The editor and guided setup reserve space for Steam’s top and bottom bars, keeping headings, the restart action and the last controls reachable while their content scrolls.

## Fixes

- Fix setup exceptions when an existing Home library or standalone clock is selected.
- Prevent an interrupted setup from locking normal displays, quick controls, Settings or updates.
- Fix Restart setup failures caused by an unusable draft, unexpected file owner/type or unavailable archive. Start fresh without resetting active settings, keys, routes or prepared media; keep progress for the current session if its file cannot be written.
- Keep old setup journals from being replayed over current settings at startup. Restart setup and Keep my settings actions do not activate hardware or change the active display.
- Keep setup headings, the restart action and the game artwork editor’s final controls clear of Steam’s top and bottom bars, with internal scrolling.
- Fix the game-summary card extending beyond the other artwork controls and wrap long game titles. Remove the redundant Back bar while preserving Steam’s native return navigation.
- Hide the game-menu Faceplate artwork entry when the device is absent or current detection is unavailable.
- Restore light-bar colour extension for prepared Home artwork and library GIFs without a Steam AppID.
- Preserve confirmed clock playback sessions when renewing packets, replanning playback or changing transfer mode. Avoid redundant power-on commands during normal renewal on the same confirmed connection.
- Prevent slow daylight calculations from being mistaken for a system-clock jump.
- Centre both analog hands on one shared pivot across all five dial designs, and invalidate older cached renders with offset hands.

[Faceplate Priority](https://github.com/Alyenax/GabeCubeAura/wiki/Faceplate-Priority) · [Updates](https://github.com/Alyenax/GabeCubeAura/wiki/Updates-and-Recovery) · [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting).

The light bar still works without a Faceplate. Screensavers and voice assistants remain separate optional plugins. Prepared previews and software checks do not establish physical hardware health or a fix for every firmware/flash failure.
