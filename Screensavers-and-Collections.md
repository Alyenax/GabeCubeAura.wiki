# Screensavers and collections

Use **[Decky Animated Screensaver (DAS)](https://github.com/Alyenax/Decky-Animated-Screensaver)** to choose game artwork and create a screensaver collection in Decky. GabeCubeAura adds optional JSAUX Faceplate output while keeping your normal Home and game displays ready to return. Television playback works without GabeCubeAura or a Faceplate.

![Illustrated DAS screensaver on a television with a matching JSAUX Faceplate animation](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/das-tv-faceplate.gif?v=extension-1)

*The same games with different artwork on the television and Faceplate. The light bar extends the Faceplate's colours. The television also works on its own; GabeCubeAura adds optional JSAUX output.*

## Use a collection

1. Open **My collection** or **Add games** in DAS and choose your games and artwork.
2. For optional matrix output, connect the Faceplate and enable **Settings → Faceplate JSAUX → Show collection on Faceplate JSAUX** in DAS.
3. In **My collection**, select **Create my screensaver** for the first installation or **Update my collection** afterwards, then confirm.
4. In Steam, select **Settings → Customization → Screensaver → decky-animated-screensaver**. Set inactivity in Steam's Power settings.

**Synchronised (experimental)** coordinates the TV and Faceplate collection. **Independent loop** lets the matrix follow its own pace. If the Faceplate cannot be ready within the start window, playback can continue on the television alone. Coordination does not guarantee frame-accurate playback or an instantaneous USB transfer.

Changing artwork, framing or game order does not install those changes. Use the collection action to apply them. Previewing also does not select the screensaver in Steam.

## Automatic collections

For larger collections, DAS can prepare compact batches of Faceplate animations that play independently. The selected games are kept and your saved synchronisation preference remains available for another preparation. Prepare the set in DAS and let GCA handle playback; you do not need to switch each image manually.

## Returning to your display

When the screensaver ends, GabeCubeAura returns to the display appropriate for the current Home/game context. A brief light-bar alert does not need to stop the whole matrix screensaver.

**Continuous screensaver return (experimental)** can keep the previous animation visible while the Home scene loads. It is off by default and depends on your Faceplate's behaviour.

## Extend the Faceplate colours onto the bar

In **GabeCubeAura → Settings → Display Light → Display**, choose **During Steam screensaver → Faceplate extension**. Then set **Faceplate image projection** to **Whole image** or **Bottom edge**. The illustration above uses Whole image at 100% colour saturation, extending the Faceplate's colours onto the native bar.

Global light-bar brightness still applies. Disconnecting or powering off the Faceplate clears its cached projection; it cannot keep showing an old screensaver palette. The usual in-game extension route then falls back to current-game Artwork, or yields to Steam at Home. When the screensaver ends, your usual lighting returns. To follow the television picture instead, select Screen Sync for the screensaver. See [Screen Sync and Audio Sync](https://github.com/Alyenax/GabeCubeAura/wiki/Screen-and-Audio-Sync).

<!-- extended-media -->
## More animated examples

### Faceplate extension on the light bar

![Bottom edge and Whole image projection, then increased colour intensity.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-extension.gif)
