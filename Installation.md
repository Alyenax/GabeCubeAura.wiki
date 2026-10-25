# Installation and compatibility

GabeCubeAura is designed for the official Steam Machine's 17-pixel light bar, running SteamOS with Decky Loader. The optional JSAUX Pixel Matrix Faceplate adds a second display. You do not need a Faceplate to use the light-bar features.

The current public download is **GabeCubeAura 1.4.0**, available from [Releases](https://github.com/Alyenax/GabeCubeAura/releases/tag/v1.4.0). The **1.5.0** package is not yet released. This guide describes its setup and Faceplate features; see [what’s new in 1.5.0](https://github.com/Alyenax/GabeCubeAura/wiki/Release-1.5.0).

## What you need

| Feature | Requirement |
| --- | --- |
| Light bar | Steam Machine and Decky Loader |
| Performance | Available CPU/GPU sensor information |
| Controller battery | Battery information reported by the controller through Steam |
| Weather and sunset dimming | A city you select and an Internet connection |
| Screen Sync | A working SteamOS screen-capture service |
| Audio Sync | A working system-playback audio source |
| Faceplate displays | Connected JSAUX Pixel Matrix Faceplate |
| Online artwork browsing | A personal SteamGridDB API key |
| Voice or animated screensavers | The separate optional plugins described in [Integrations](https://github.com/Alyenax/GabeCubeAura/wiki/Integrations) |

Battery detail varies by controller and connection. If a required service is unavailable, GabeCubeAura explains what is missing. It does not install additional system packages automatically.

GabeCubeAura is distributed through GitHub Releases and in-plugin updates. Install the plugin ZIP through Decky; it is not distributed through the Decky Plugin Store.

## Install through Decky

1. Install [Decky Loader](https://decky.xyz/).
2. Download the GabeCubeAura ZIP from [Releases](https://github.com/Alyenax/GabeCubeAura/releases). Keep it zipped.
3. Open Decky's settings. Enable **Developer mode** if the Developer section is hidden.
4. Open **Developer → Third-Party Plugins → Install Plugin from ZIP File**.
5. Choose **Browse**, select the downloaded ZIP and wait for installation.
6. Open GabeCubeAura and complete [first-time setup](https://github.com/Alyenax/GabeCubeAura/wiki/First-Setup). Restart Decky once if the plugin does not appear.

## Already installed?

Use the [Updates](https://github.com/Alyenax/GabeCubeAura/wiki/Updates-and-Recovery) page for a newer version. Before a major change, [export your configuration](https://github.com/Alyenax/GabeCubeAura/wiki/Backup-Reset-and-Uninstall).

If an older installation cannot open a new ZIP, follow the recovery instructions provided with that release. Avoid extracting another copy over the plugin while an update is running.
