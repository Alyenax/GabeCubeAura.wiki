# Screen Sync and Audio Sync

Open **Settings → Display Light → Sync**, then use **Synchronization to configure**. Both modes process their input locally on the Steam Machine.

## Screen Sync

Screen Sync carries the running game's picture colours onto the native light bar.

- **Panorama** follows 17 zones across the picture.
- **Ambient** uses a calmer whole-picture colour.

Choose Screen Sync as the in-game default or for one game. Adjust reactivity, colour intensity, black threshold and black-bar handling, then use the fifteen-second preview to compare.

Normal in-game capture needs a running game. A separate option can use Screen Sync during Steam's screensaver without changing the usual Home/game displays.

Screen Sync smooths scene changes and reduces the influence of stable black borders and bright interface elements. Images are not saved or uploaded.

When Steam recording or another capture application needs the screen source, GCA can show your saved Customization+ effect instead. If capture is unavailable, read the message, check the effective display and try again after the other capture finishes. See [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting) if it persists.

## Audio Sync

Audio Sync reacts to mixed system playback. Choose one of ten patterns, including Hi-Fi Crest, Slow Prism, Spectrum and Stereo Field, then a built-in palette, custom colours, game Artwork colours or live Screen Sync colours.

Home and in-game settings can use different patterns and palettes. Screen colours need a usable picture source; Artwork colours need an image for the current game. Hi-Fi Crest remains available as a normal audio pattern; its former experimental calibration panel has been removed.

Audio Sync uses playback for lighting, rather than listening to the microphone for commands. It does not save an audio recording. Test ordinary system playback if the effect stays still.

## Previews and temporary effects

The Immersive setup preview demonstrates Slow Prism and Screen Sync even without live audio or a running game. Use each mode's own preview when checking the actual input.

Downloads, launches, alerts and countdowns can temporarily replace a sync display. The selected effect returns afterwards. See [Routing and priorities](https://github.com/Alyenax/GabeCubeAura/wiki/Routing-and-Priorities).

<!-- extended-media -->
## More animated examples

### Screen Sync

![Picture colours extend onto the native light bar.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-screen-sync.gif)

### Slow Prism

![Slow Prism with a magnified light-bar detail. Silent generated playback.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-audio-sync-prism.gif)

The inset enlarges the same light-bar colours to make their changing width easier to see. This silent software illustration uses generated playback and a custom cyan/pink/amber palette.

### Ten Audio Sync patterns

![Ten Audio Sync patterns driven by the same illustrative audio signal. Silent preview.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-audio-patterns.gif)


## Runtime refinements in 1.6.0

Audio analysis reuses its FFT and window tables and avoids rebuilding unchanged palettes. Screen Sync performs slow source-registry checks away from incoming-frame handling. The native LED read path reuses bounded sessions while reading fresh values and closes them at handoff or recovery. These reduce repeated work without changing the selected patterns or promising a particular game FPS result.
