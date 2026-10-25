# Choose a light-bar display

The native Steam Machine light bar has 17 addressable pixels behind a diffuser. GabeCubeAura uses them for a permanent display and temporary cues. A Faceplate is optional; every example on this page uses the plain Steam Machine model.

| Performance | Controller batteries | Weather |
| :---: | :---: | :---: |
| ![Simulated CPU and GPU light-bar meter](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-performance.gif) | ![Simulated controller battery light-bar display](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-controllers.gif) | ![Simulated weather light-bar animation](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-weather.gif) |

These are illustrated examples. See [About the previews](https://github.com/Alyenax/GabeCubeAura/wiki/Media-and-Evidence).

## Pick what appears

Open **Settings → Display Light → Display**. Choose a **Home display** and an **In-game display**. While a game is running, its AppID can have a saved exception. Temporary cues such as achievements and timers remain independent of that permanent choice.

| Display | Use it for |
| --- | --- |
| Artwork | The current game's local image colours |
| Performance | CPU/GPU load, with temperature colours |
| Controllers | Battery seats for connected controllers |
| Weather | An animated interpretation of local conditions |
| Customization+ | Your colours and a selected effect |
| Screen Sync | Colours from a running game |
| Audio Sync | A display driven by system playback |
| Faceplate extension, when available | Colours projected from the original Faceplate image |
| Steam control | Returning the native bar to Steam independently of the Faceplate |
| Blackout at Home / Light bar off in game | Keeping the native bar dark |
| Light bar + Faceplate off in game | Disabling both GCA outputs for that context |

Availability depends on context. Artwork and normal Screen Sync routes require a running game. Hardware-specific choices are offered when the required output is available. A saved Faceplate extension remains visible after disconnection so you can keep or change that choice.

## Start with an ambience

Moderate, Atmosphere, Signals, Immersive, Immersive+ and Festive provide complete starting points. Custom returns to your saved custom configuration. Quieter legacy choices remain accurately named when used. See [routing and priorities](https://github.com/Alyenax/GabeCubeAura/wiki/Routing-and-Priorities) for why the currently selected display can temporarily yield.

Use **Light bar brightness** for the global day value and optional night percentage. If an effect contains its own intensity control, that shapes the effect beneath the global output setting. It does not replace the shared brightness policy.

The complete feature guides cover [Artwork](https://github.com/Alyenax/GabeCubeAura/wiki/Artwork), [performance and controllers](https://github.com/Alyenax/GabeCubeAura/wiki/Performance-and-Controllers), [Playtime](https://github.com/Alyenax/GabeCubeAura/wiki/Playtime), [weather](https://github.com/Alyenax/GabeCubeAura/wiki/Weather), [events and launches](https://github.com/Alyenax/GabeCubeAura/wiki/Events-and-Game-Launches), [Customization+](https://github.com/Alyenax/GabeCubeAura/wiki/Customization), and [sync](https://github.com/Alyenax/GabeCubeAura/wiki/Screen-and-Audio-Sync).

## Rain colours and the diffuser

Bluewater and Pearl Rain each follow local day/night conditions with a dedicated saturated light-bar palette. Pale grey and brown can drift toward blue or red, while diffuser white can flatten contrast. The rain palettes use low coloured backgrounds and brief turquoise or violet contacts, without grey, beige or added white in the signal. Global brightness remains your own setting. See the four [day/night weather examples](https://github.com/Alyenax/GabeCubeAura/wiki/Weather#bluewater-and-pearl-rain-day-and-night).

## Faceplate extension and disconnection

**Faceplate image extension** supports Artwork, Realistic Weather, Dashboard backgrounds and Steam Players City. Choose **Whole image** or **Bottom edge** in Display settings. Animations provide stable average colours rather than synchronised motion. City uses its 45 artwork rows; the player counter and smiley are excluded in both projections and orientations.

When the Faceplate becomes unavailable, the bar uses the current game's Artwork palette. Without a running game or an available Artwork palette, GCA returns control to Steam. Your saved extension remains selected and resumes when a valid Faceplate source returns. The existing USB presence check runs about once per second.

Turning the bar off, disabling GCA, Steam control and priority alerts keep their normal precedence. The fallback does not change global brightness or saved display routes.
