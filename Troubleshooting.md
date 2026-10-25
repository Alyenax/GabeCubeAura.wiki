# Troubleshooting

Start by checking the installed GabeCubeAura version and the control for the affected display. A short, repeatable example is easier to solve than several settings changed at once.

## GabeCubeAura or its controls are missing

Confirm Decky is running and the ZIP installed successfully. Restart Decky once if the plugin does not appear. If guided setup is unfinished, complete and confirm it to unlock the other controls.

Faceplate settings appear only while a supported device is connected. Reconnect it and wait for detection; its saved preferences are retained.

## The light bar stays dark

Check the main enable switch, **Light bar brightness**, night dimming and the current Home/game display. Blackout and Light bar off intentionally keep it dark. **Steam control** gives Steam the bar.

A download, countdown, alert, other lighting plugin or thermal protection may temporarily replace your display. Try a local preview, then review [routing and priorities](https://github.com/Alyenax/GabeCubeAura/wiki/Routing-and-Priorities). If two lighting plugins compete, turn one off temporarily and try again.

## Artwork is missing or looks wrong

Check the selected game and image source. The native bar samples a row of local artwork; the Faceplate shows a prepared full picture. Game-launch colours have their own source setting.

For the matrix, prepare a preview and explicitly apply it to the right destination. For online browsing, verify the SteamGridDB key and connection. You do not need that key to sample an image already installed in Steam.

## Controller or performance information is missing

Check Steam's own controller information and reconnect if needed. Some controllers report only approximate charge or no battery level. Unavailable readings are not shown as an exact percentage.

Performance depends on the Steam Machine's available sensors. It is a native light-bar feature, rather than a selectable live Faceplate screen.

## Weather does not update

Check the saved city and Internet connection. Search by city or postal code and review the selected result. A forecast can take time to refresh. Offline animation previews still work, but do not check the weather connection.

## Screen Sync does not react

Confirm Screen Sync is the effective in-game display and a game is running, or start its manual preview. Screensaver capture has a separate opt-in setting.

Steam recording or another screen-capture application can make GCA use the saved fallback display. Stop the competing capture and try again. If both recording and capture remain unavailable, restart SteamOS and note what happened before the failure when reporting it.

For Audio Sync, test ordinary system playback and confirm the selected palette has the artwork or screen source it needs.

## The Faceplate shows an old image

Check power, **Follow GabeCubeAura automatically**, and the Home/game route. Give a transfer time to finish. If it fails, check the USB cable, connection and brightness notice, then reconnect.

If another application is using the matrix, close it or let its presentation finish. For Native Clock, turn off 180-degree rotation. Do not reset all your content just because a new scene has not appeared yet.

## Dashboard information is absent or late

Choose the correct Home/game context and enable its bottom row. For saved Home artwork, use **Use for Dashboard Home** first. The optional clock is off by default and is not required for the other information.

Steam statistics can be unavailable. Economy refresh can delay matrix updates, while the native light-bar timer continues independently. Combined controller rows show P1; the Controllers row can show both players.

## Steam Players City differs from the latest count

Steam measurements refresh more often than the displayed City. After its initial image, the City normally updates once per hour, with an extra refresh after a screensaver. Missing weather or a connection problem can leave the previous picture visible.

## Voice or screensaver settings are elsewhere

Use **DVA** for voice, microphone and assistant choices. Use a compatible **[DAS](https://github.com/Alyenax/Decky-Animated-Screensaver)** version for animated screensavers and collections. See [Integrations](https://github.com/Alyenax/GabeCubeAura/wiki/Integrations).

## An update failed

Read the message on the Updates page. Cancel preparation if that option is still available, then try again after checking the connection. If a backup exists, use **Return to the previous version**. See [Updates and recovery](https://github.com/Alyenax/GabeCubeAura/wiki/Updates-and-Recovery).

## Ask for help

Open a [GabeCubeAura issue](https://github.com/Alyenax/GabeCubeAura/issues). Include the GCA, Decky and SteamOS versions; the connected hardware; what you expected; what happened; and the steps that reproduce it. A short photo or video helps with a visible lighting problem. Keep API keys and personal information out of the report.

## Faceplate after removing a city or reconnecting

When weather data cannot be used, GabeCubeAura replaces the weather-backed scene with a neutral background and unknown readings. It keeps your Home and game choices. After a host or USB restart, automatic power-on waits for a confirmed current scene so a stored screensaver is not reactivated by an early power command. Manual Off remains available.


## Artwork is saved but a new display choice fails

Direct switching between Dashboard Weather and Dashboard Artwork is supported in GabeCubeAura 1.5.0. If you encounter the earlier Python Exception, check the installed version before recreating the image or resetting data. An image can have been saved even when its subsequent activation failed. The previous transfer receipt does not confirm a new failed choice.

## Export a local support report

Open **Settings → Advanced → Diagnostics → Export a local diagnostic**. The result shows the exact saved path; on a standard installation it is `Documents/GabeCubeAura-diagnostic.json`. For Screen Sync problems, enable **Capture diagnostics · 5 minutes** before reproducing, then export. These temporary details expire automatically.

The report is redacted and stays local. Review it and share it deliberately with your reproduction steps and versions. Configuration JSON and artwork ZIP exports contain different data and are not required for an ordinary bug report.
