# Faceplate artwork and Pixel Studio

Pixel Studio is the native Decky artwork workflow inside GabeCubeAura. It prepares images for the matrix and keeps ready media for reuse when a game starts. It is distinct from the separate animated screensaver plugin.

![Simulated prepared game artwork on the JSAUX model](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-artwork.gif)

*Illustrated example on the Steam Machine model.*

## Start from a game’s menu

With a Faceplate connected, open the game’s Steam library menu and choose **JSAUX Faceplate artwork…**. The editor opens for that game. With GCA in French, the entry is **Illustration JSAUX Faceplate…**. The entry stays hidden without current device detection.

**Settings → Faceplate Jsaux → Artwork** lists customized games. Choose **Customize a game** for another installed title, **Edit artwork** to revisit a choice, or **Use default** to remove that game’s custom selection/layout after confirmation. Prepared files, other games and Home remain intact. The editor uses Steam’s native return navigation, without an extra Back bar. Its game-summary card follows the same width as the other controls, including long game titles.

The layout reserves space for Steam’s top and bottom bars, with scrolling inside the editor so the heading and final controls remain reachable.

Artwork layout choices are saved for the selected game. Opening its editor or menu does not download a new image or transfer content to the panel.

## Choose a source

Open **Settings → Faceplate Jsaux → Artwork** and select an installed game. Online browsing can show static and animated artwork from SteamGridDB using your personal key. Local Steam sources remain useful when available.

For SteamGridDB, use the login and API-key buttons to open the system browser. Paste the personal key, save it, and use **Verify SteamGridDB key now**. A stored key is not automatically a validated connection. The key stays local and is excluded from exports. Forgetting it does not delete prepared media.

## Prepare a preview

1. Browse artwork and choose a source; lightweight browsing previews do not replace the physical display.
2. If needed, enable **Adjust image** and tune crop, saturation and brightness.
3. Choose artwork layout, optional logo positioning and size, and loop-ending cleanup where available.
4. For a Dashboard background, choose its treatment and compression. The default artwork layout keeps the picture unobstructed.
5. Select **Apply to**, then **Prepare preview** or **Prepare animation preview**.

Preparation runs in the background. Some animated conversions require leaving gameplay idle; the button explains that condition. Static preparation can work during a game. Cancelling a job ends that preparation, while existing ready artwork remains available.

Animated sources become native 64 × 54 GIFs. A wide static hero can produce an out-and-back panorama. If preparation cannot open a source, try another supported image or read the message shown.

## Logo size

In **Adjust image**, choose a layout with a logo. **Logo size** appears below **Logo position** and runs from **50% to 100%**, in 5% steps. **100% is the normal size** and preserves the existing rendering. Smaller values reduce the added logo proportionally while keeping its selected top, centre or bottom anchor. This works with static artwork, animated artwork and scrolling panoramas.

Only the separate logo added by GabeCubeAura is resized. A title or logo already embedded in the source image or GIF remains part of that image. The slider is hidden for the artwork-only layout.

The value is saved with the prepared creation, including its Home copy and local export. Older creations without this setting keep their original 100% rendering. Moving the slider does not change the active display: prepare a new preview, inspect logo readability, then apply the result. Existing prepared GIFs are not edited automatically. To restore the normal size, select **100%**, prepare another preview and apply it.

Logo size is included in GabeCubeAura 1.5.0. Preview and automated pixel tests do not establish physical readability through the JSAUX diffuser.

## Preview, apply and reuse

Inspect the prepared result, then apply it to this game, Dashboard Home, or both as offered. Preparation and preview are separate from application. An active destination can then transfer its result; an inactive game keeps its ready media for later.

**Artwork** shows the prepared picture. **Dashboard Artwork** reuses its background beneath optional information. For Home, assign a creation using **Use for Dashboard Home**, then select **Artwork** or **Dashboard Artwork** in **Display**. The Home copy stays independent of later game replacements. Applying artwork only to a game keeps the existing Home choice. Weather remains the fallback until the Home background is ready.

The custom Dashboard clock is off by default. Adding it is a deliberate option in the [Dashboard guide](https://github.com/Alyenax/GabeCubeAura/wiki/Dashboards-and-Clock); prepared artwork does not need it.

## Offline use and attribution

Prepared media is reused locally at game launch without another download or conversion. Online search still needs connectivity. Artwork rights remain with the original owners and artists; an API key does not grant permission to redistribute every downloaded image. See [credits](https://github.com/Alyenax/GabeCubeAura/wiki/Contributing-and-Credits) and [About the previews](https://github.com/Alyenax/GabeCubeAura/wiki/Media-and-Evidence).

## Game examples

| The Witcher 3 | Cyberpunk 2077 |
| :---: | :---: |
| ![The Witcher 3 animated artwork and Faceplate colour extension](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-artwork-witcher.gif) | ![Cyberpunk 2077 animated artwork and Faceplate colour extension](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-artwork-cyberpunk.gif) |

These examples show prepared 64 × 54 artwork for each game. Cyberpunk uses the Pixel Studio conversion result, including its reduced colour palette and frame rate. The light bar uses Whole image Faceplate extension.


## Applying a prepared artwork

Select **Apply** once after reviewing the preview. The current image may remain visible while the requested content is sent. Repeated activation events while an application is in progress share one request. If a status refresh fails after the application completes, the saved choice remains applied; a real application failure stays retryable. USB confirmation and visible playback remain separate.


GabeCubeAura 1.5.0 supports switching directly between **Dashboard Weather** and **Dashboard Artwork** in both directions without selecting Artwork in between. It fixes an exception caused by comparing the two Dashboards’ different time representations. If a new choice fails, the previous transfer receipt is no longer shown as confirmation of that choice. The error says that the choice could not be applied, since an activation error can occur after the choice was saved. USB reception remains separate from visually checking the Faceplate.


## Home artwork

No Home artwork is preloaded. Prepare a creation and explicitly assign it to Home to use your own background. Upgrading keeps existing artwork and assignments. The general guide is optional. Preparing an image does not apply it: confirm the intended destination explicitly.

Home accepts prepared static or animated creations. Dashboard information follows your Home settings; artwork remains separate from its optional information rows.


For automatic rotation of prepared media at Home, see [Home library slideshow](https://github.com/Alyenax/GabeCubeAura/wiki/Home-Library).
