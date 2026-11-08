# Dashboards and the optional clock

The next-hour row uses a cyan scalloped umbrella beside the precipitation percentage. The separate weather-condition icon describes the forecast.

A Dashboard keeps the background visible and adds the information you choose. New custom Dashboards start **without a clock**. Home and in-game information settings are separate.

![The Witcher 3 Dashboard without a clock](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-dashboard-witcher.gif)

*Model demonstration. Readings and progress are illustrative.*

## Choose the background

Open **Settings → Faceplate Jsaux → Display** and choose **Dashboard Artwork** or **Dashboard Weather** for Home or in game. The yellow reminder links these choices to the **Dashboard** tab, where their information is configured.

The Home background is chosen in **Display**, rather than in Dashboard at Home. **Dashboard Weather** uses the current weather animation; **Dashboard Artwork** uses the saved Home image. Prepare and assign it using **Use for Dashboard Home** in the Artwork tab. The Dashboard tab keeps the same Home clock, notch and bottom-row choices for both backgrounds. Weather is the fallback until usable artwork exists.

In game, Dashboard Artwork uses the current game's prepared background or a usable local Steam image. Plain Artwork remains the choice for an unobstructed image.

## Choose useful information

For each context, choose whether to show the weather notch and bottom row. The weather notch contains a conditions icon and temperature. With the clock off, you can place the notch left, centre or right.

| Bottom-row choice | Where it is available |
| --- | --- |
| Weather ,  Next hour | Home and in game |
| Weather ,  Today | Home and in game |
| Controllers | Home and in game; both connected players where available |
| Achievement Progress | In game |
| Session + Controller | In game; P1 in the combination |
| Total Playtime + Achievements | In game |
| Session + Achievements + Battery | In game; P1 |
| Total Playtime + Achievements + Battery | In game; P1 |

Battery can be shown as a percentage or bar. Economy refresh may use five-point percentage steps; it does not alter the source battery reading. In one compact combined percentage slot, a true 100% is rendered as 99% to fit the layout. This display convention must not be confused with a changed Steam battery measurement.

[Steam Players City](https://github.com/Alyenax/GabeCubeAura/wiki/Steam-Players-City#without-player-count) offers these same eight in-game choices when **Without player count** is selected. City saves its own row and battery style; these Dashboard preferences remain separate.

Steam session, playtime and achievements depend on local Steam information and available loaded statistics. Missing data stays unknown. An active personal timer can temporarily take the bottom row, then the saved choice returns. Timers and visible session information may require image refreshes even with the clock disabled.

| Controllers | Forecast |
| :---: | :---: |
| ![Simulated controller Dashboard with the custom clock off](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-controllers.gif) | ![Simulated forecast Dashboard with the custom clock off](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-forecast.gif) |

*Illustrative readings. Clock-free layouts are the default.*

## Standalone clock faces

The new **Clock** display fills the matrix with one of nine standard designs. It is available at Home and in games, with independent palettes and time formats. Browse the [visual clock gallery](https://github.com/Alyenax/GabeCubeAura/wiki/Clocks).

![The nine standalone GCA clock designs: analog at 12:12 and digital at 12:15](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/v1.6.0/clocks-overview.png)

The standalone Clock, optional Dashboard clock below and firmware Native Clock are separate choices. Dashboard Economy refresh does not choose the standalone clock’s transfer mode.

## Add a Dashboard clock only if wanted

The Home Dashboard clock is **off by default**. In **Dashboard at Home**, enable **Home Dashboard Clock** to opt in. Choose 24-hour or 12-hour format. If no weather notch is shown, clock position can be left, centre or right. When both are enabled, the notch uses its supported fixed layout.

![Optional custom Dashboard clock demonstration](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-clock.gif)

*Optional clock example, not the default layout.*

This is time baked into a GIF. Keeping it current requires new prepared images and transfers. Economy refresh displays the clock in five-minute steps, for example 14:03 → 14:00. Turn it off for one-minute clock updates. This setting is in Faceplate → Maintenance; Artwork Dashboard uses the same control. The native clock is independent. Existing inherited clock choices are retained and may ask you to explicitly keep or disable them.

The separate **Native Clock (24h)** route is the panel's autonomous firmware clock. It is blue, 24-hour, has a fixed appearance and requires disabling 180-degree rotation. Entering the mode may still change persistent settings; Low-Wear is not a certified endurance guarantee. See [Faceplate maintenance](https://github.com/Alyenax/GabeCubeAura/wiki/Faceplate).

<!-- extended-media -->
## More animated examples

### Eight Dashboard bottom rows

![All eight bottom-row choices, with the clock off.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-dashboard-rows.gif)
