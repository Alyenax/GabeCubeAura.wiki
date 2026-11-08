# JSAUX Faceplate: connection, displays and power

The optional JSAUX Pixel Matrix Faceplate adds a 64 × 54 screen. Its artwork, information and brightness are independent of the Steam Machine's native light bar.

## Connect and choose a display

Connect the Faceplate, then open **Settings → Faceplate Jsaux → Display**. The category appears while the device is connected. Unplugging it keeps your saved choices.

**Follow GabeCubeAura automatically** defaults to On on fresh installation and after settings reset. Keep or enable it and choose separate Home and in-game displays.

| Context | Choices |
| --- | --- |
| Home | Clock, Artwork, Dashboard Artwork, Weather, Dashboard Weather, GIF library slideshow and Native Clock (24h) |
| In game | Steam Players City, Clock, Artwork, Dashboard Artwork, Weather and Dashboard Weather |
| Quick selector | The same ordered choices for the current context, then Off |

**Dashboard Artwork** and **Dashboard Weather** show a yellow reminder to configure their information in the **Dashboard** tab. Select the background in **Display**; Dashboard at Home shares its information settings across both backgrounds. Home Artwork uses its saved copy independently of the game.

**Artwork** and **Dashboard Artwork** show a yellow guide in the Decky panel while no current creation is ready. The Faceplate keeps its current image. Choose **Create artwork** to open **Faceplate JSAUX → Artwork**, then prepare and apply a creation. An older transfer receipt does not confirm that new artwork is ready.

**Off** turns off the screen while preserving its saved display. Select another scene to turn it back on. [Artwork](https://github.com/Alyenax/GabeCubeAura/wiki/Faceplate-Artwork), [Dashboards](https://github.com/Alyenax/GabeCubeAura/wiki/Dashboards-and-Clock) and [Steam Players City](https://github.com/Alyenax/GabeCubeAura/wiki/Steam-Players-City) have their own guides.

## Clocks, library and control

**Clock** opens the nine [GCA clocks](https://github.com/Alyenax/GabeCubeAura/wiki/Clocks), with colours and formats saved separately for Home and games. **GIF library slideshow** plays prepared Home artwork; see [Home library](https://github.com/Alyenax/GabeCubeAura/wiki/Home-Library). Neither replaces the existing optional Dashboard clock or the separate firmware Native Clock.

Use the [Priority tab](https://github.com/Alyenax/GabeCubeAura/wiki/Faceplate-Priority) to select Automatic, GCA Priority or Other app. Connecting a device does not make setup mandatory.

## Brightness

Use **JSAUX brightness** for the panel, independently of **Light bar brightness**. The supplied initial calibration uses 70%; existing choices are retained. Review the notice below before choosing your level. The current image can keep playing as you adjust it.

A USB power notice appears above 70%. Use a level suitable for your connection and room. A picture's brightness adjustment in Pixel Studio changes the image itself; the panel slider controls its output level.

## Power and sleep

**Turn faceplate off** switches off the matrix without deleting the stored image. **Turn faceplate on** lets it resume.

For automatic power handling, choose **Sleep / shutdown power → Auto**. GabeCubeAura turns the matrix off before sleep or shutdown, then restores the current display after resume. This also helps when the USB connection stays powered during sleep.

**Continuous screensaver return (experimental)** can keep the previous animation visible while the Home scene loads. It is off by default and may behave differently between Faceplates.

## Refresh and loading

A newly selected picture can take time to load. The previous animation may remain visible until the new one is ready. If a transfer fails, check the cable, USB connection and whether another application is using the device.

The Decky quick panel shows **Preparing image…** and **Transferring to Faceplate… Please wait.** beneath the JSAUX selector. Once finished, **Transfer confirmed by Faceplate.** reports the device’s USB response. **Faceplate confirmation not received.** means the image may have been received without final confirmation. During a pending display recovery, GCA waits 30 seconds and retries the complete transfer once. A message identifies that scheduled retry. If confirmation is still missing, automatic attempts stop; **Power on** lets you try again explicitly. The display is relit only after a confirmed replacement. Failures and protection delays have separate messages and direct you to Faceplate diagnostics. The existing status refresh is reused, so a very short transfer can appear directly confirmed. A USB confirmation does not verify visible playback.


**Economy refresh is enabled by default.** It uses battery steps of 5%: 77% is displayed as 75%. Dashboard clocks use five-minute steps: 14:03 is displayed as 14:00. With Economy refresh off, battery percentages are exact and clocks update each minute. This controls Dashboard refresh, including Artwork Dashboard. Standalone GCA clocks have a separate Clock transfer mode; the firmware Native Clock is independent.

Transfer statistics show confirmed GIF transfers for the session and in total, avoided duplicates, delayed requests and unconfirmed transactions. One animated GIF counts as one transfer. Open **Faceplate diagnostics** for three sections: **Connection** (USB, power and errors), **Display** (saved choices, preparation and the last USB-confirmed image), and **Transfers** (queue, times and recent history). Repeated errors and matching counters appear once. A USB confirmation does not verify visible playback.

For a display that stays unchanged, see [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting).
