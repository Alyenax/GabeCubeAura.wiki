# Routing, brightness and priorities

Choose one permanent display for Home and another for games. Per-game choices can override the in-game default. The native light bar and optional Faceplate each have their own display and brightness settings.

## Choose displays

Open **Settings → Display Light → Display** for the bar. Set **Home display** and **In-game display**, then use the running game's selector if you want an exception.

Open **Faceplate Jsaux → Display** for matrix content. Its quick selector offers the same choices for the current context. Changing the Home selection does not replace your in-game choice.

## Turn off an output or return to Steam

- **Blackout** keeps the Home light bar dark.
- **Light bar off** darkens only the native bar for the selected game.
- **Light bar + Faceplate off** turns off both GCA outputs for that game.
- **Steam control** returns the native bar to Steam while leaving the Faceplate independent.
- The Faceplate's quick **Off** action turns off its screen and keeps its saved display choices.

Saved brightness and display preferences remain available when you turn the output back on.

## Ambiences and profiles

Moderate, Atmosphere, Signals, Immersive, Immersive+ and Festive provide complete starting points. Quieter Lights out, Essential and Focus choices are also available in full settings. Read each summary to see which temporary signals it allows.

Changing an ordinary ambience or display keeps global brightness. **Custom** returns to your saved custom setup. Named [ambience profiles](https://github.com/Alyenax/GabeCubeAura/wiki/Customization) can include explicit brightness settings of their own.

## Day and night brightness

Use **Light bar brightness** to set the shared day level. Optional evening dimming uses a percentage of it and follows the chosen city's sunset and sunrise. The supplied initial calibration uses 15/255 day brightness, with evening dimming initially off and an optional night level of 75%; existing choices are kept.

Important alerts can temporarily use day brightness. The Faceplate has its own brightness slider. Image brightness in Pixel Studio adjusts the picture, rather than either hardware slider.

**Extra dark LEDs** can help keep the native Countdown and Performance gauges distinct through the physical diffuser. It does not affect Artwork.

## Why an effect temporarily changes

Thermal protection and important Steam activity can take priority over an ordinary display. A countdown, launch animation or short alert can also replace it. When the temporary effect finishes, the selected display returns.

A short alert pauses a game-launch animation. During the final five minutes, a countdown takes priority over the launch animation. A recording marker does not overwrite a countdown or another event cue.

During an assistant response or screensaver, the outputs can show its presentation. When it ends, GabeCubeAura returns to the display appropriate for the current game or Home context.

## Steam activity

The **Steam ownership** control offers three choices:

| Choice | Behaviour |
| --- | --- |
| Compatible | Lets detected Steam light activity take over |
| Downloads + safety | Keeps GCA active except during confirmed downloads and safety events |
| Safety only | Keeps GCA active through ordinary Steam light activity, including downloads when supported |

Thermal protection stays active with every choice. If Steam takes the bar back unexpectedly, start with Compatible and check [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting).

## If the Faceplate is disconnected

An in-game Faceplate extension falls back to the current game's Artwork colours after the device is detected as unavailable. At Home, or if no current-game Artwork palette is available, GCA returns the bar to Steam. The saved extension and Faceplate routes remain intact and resume when their source returns. Off, Steam control, system protection and priority alerts still take precedence. See [Faceplate extension](https://github.com/Alyenax/GabeCubeAura/wiki/Light-Bar#faceplate-extension-and-disconnection).


## Faceplate ownership

The Faceplate has its own [Priority controls](https://github.com/Alyenax/GabeCubeAura/wiki/Faceplate-Priority): Automatic, GCA Priority or Other app. These are independent of native Steam light-bar ownership. The GCA Priority mode can allow temporary presentations from Decky Animated Screensaver and Decky Vocal Assistant.
