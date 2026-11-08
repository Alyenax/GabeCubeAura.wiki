# Steam Players City

Steam Players City turns the running game's Steam player count into an animated city, with your selected weather and time of day. Choose whether its information row shows the player count or uses the full range of in-game Dashboard rows.

[View all 72 City variants](#all-city-variants): six weather conditions, day and night, and six population ranges.

## Enable it

1. Choose a weather city in **Settings → Weather → Forecast**.
2. Start a Steam game.
3. Select **Steam Players City** in **Faceplate Jsaux → Display → Faceplate in game**, or the in-game **JSAUX screen** shortcut.

First-time setup also offers this choice. It does not need a SteamGridDB key. City is an in-game display for Steam games, rather than a Home scene or a population estimate for non-Steam shortcuts.

## Choose the bottom row

With **Steam Players City** selected in **Settings → Faceplate Jsaux → Display → Faceplate in game**, use **Players City bottom row** directly below it.

The supplied starting configuration uses **Players + controller**, with a battery bar. Select **Player Count Only** (**Nombre de joueurs uniquement**) for a count without secondary details. Updating preserves your saved row.

| Choice | Information shown |
| --- | --- |
| Player Count Only | The exact player count with US thousands separators (48,213), centred with the City smile; no secondary information until a timer is active |
| Players + controller | Players on the left; P1 followed by its battery percentage or battery bar on the right |
| Players + session time | Players and the current game's session duration |
| Players + achievements | Players and available achievement progress |
| Players + total playtime | Players and available Steam total playtime for the current game |
| Without player count | A second **Bottom row content** selector provides all eight in-game Dashboard rows |

Combined rows use a lowercase **k** from 1,000: `999`, `1k`, `1.9k`, `32.8k`, `184k`. Abbreviations truncate rather than round up. The full Steam count still determines the population range and remains available in City status. Long achievement totals can use a percentage to fit. Missing controller or Steam data stays unknown rather than becoming zero. A true 100% battery remains 100% in **Players + controller**.

Selecting **Players + controller** reveals **Battery display** immediately below, with **Percentage** and **Battery bar** choices. Its P1 marker identifies the controller reading. City keeps this battery-style preference when changing rows, including the Dashboard rows without a player count.

Count Only is centred and keeps every digit, using a comma between groups of three digits: `999`, `1,000`, `48,213`, `1,000,000`. The City smile remains beside the count in all count modes, including timers. Combined rows leave two dark columns on each side when they fit; only longer values reduce these margins. Session information uses five-minute steps. Total playtime uses complete hours. City keeps these choices separately from Dashboard at Home and Dashboard in game.

### Without player count

Select **Without player count** (**Sans nombre de joueurs**) to use the full width for one of these choices:

| Bottom row content | Information shown |
| --- | --- |
| Weather ,  Next hour | Next-hour weather, temperature and precipitation risk, identified by an umbrella |
| Weather ,  Today | Today's weather with morning and afternoon temperatures |
| Controllers | Connected controller batteries, including P2 when available |
| Achievement Progress | Achievement progress and its progress bar |
| Session + Controller | Session duration and P1 battery |
| Total Playtime + Achievements | Steam total playtime and achievement progress |
| Session + Achievements + Battery | Session, achievements and P1 battery |
| Total Playtime + Achievements + Battery | Total playtime, achievements and P1 battery |

Rows containing batteries also show **Battery display**, with **Percentage** and **Battery bar** choices. These use the same native layouts as [Dashboard in game](https://github.com/Alyenax/GabeCubeAura/wiki/Dashboards-and-Clock#choose-useful-information), including its compact battery-slot conventions. City remembers its own row and battery style when you switch back to a row with players. Hiding the regular Dashboard row does not hide the City row.

### Timer priority

Enable **Remaining time on Faceplate** in the timer settings to show a running personal timer or an available Steam Families deadline in City. With players enabled, the timer replaces the information on the right and keeps the compact player count on the left. In **Without player count**, the timer uses the full Dashboard timer row.

The remaining time is prepared in minute steps, turns red in the final five minutes and displays **<1MIN** in the last minute. At expiry, **TIME'S UP** appears briefly before the saved row returns. Stopping the timer also restores the saved choice. See [Playtime and personal timers](https://github.com/Alyenax/GabeCubeAura/wiki/Playtime).

### Bottom-row examples

![Current native-renderer examples: centred Player Count Only, P1 percentage and battery bar, session and total clocks, achievements, eight Dashboard rows and two timer layouts](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rows.png)

*Simulated output from the native renderer. Player Count Only shows 48,213 with US thousands separators; combined rows show 48.2k. The next-hour row uses an umbrella for precipitation risk, beside the separate weather-condition icon. Controller, timer and Steam statistics are illustrative. These examples are not physical Faceplate recordings.*

## How it changes

GabeCubeAura checks Steam's current player count about every five minutes. The first usable City appears when you select it or start a different game.

After that, the picture normally refreshes **once per hour**, combining the latest count, weather and day/night state. Returning from a Steam screensaver allows an additional refresh. The prepared City animation loops in 24 seconds between these updates.

Visible bottom-row changes can refresh the image between hourly updates: timer minute/state changes, a new row selection, or changed visible controller/session/statistics information. They reuse the last confirmed City count, weather and day/night scene. They neither admit a newer count early nor postpone the next hourly update. Information hidden by a timer does not trigger its own image changes.

A newer count in the quick panel can therefore differ from the number in the current image. The number stays fixed within each animation loop. Cars keep their shape while moving and grow as they approach the foreground.

Rain falls in diagonal trails. Brief impacts appear on roads, paths, paved areas in front of buildings and visible roofs. Foreground objects hide the impacts; grass and building walls are excluded.

Two low planters and a small planted bed add greenery in front of the urban buildings. Smaller settlements use low garden hedges. Plants follow the weather and day/night colours; snow settles on their upper surfaces. They stay clear of roads and entrances.

Storm scenes show six lightning events per 24-second loop, at varying positions behind the skyline. Each has a bright peak and a brief echo. The information row stays fixed within each prepared animation.

## Extend City onto the light bar

Select **Faceplate image extension** as the in-game light-bar display, then choose **Whole image** or **Bottom edge**. Both use the original city artwork, excluding the entire information row: players, timer, controller, weather and statistics. The bar shows stable colours averaged across the complete animation, with the selected day/night scene and population range. Changing only the row does not change these source colours. Rotation is supported.

If you unplug the Faceplate, the bar uses Artwork from the running game after disconnection is detected. The City and extension choices stay saved and resume when the Faceplate returns. See [light-bar routing](https://github.com/Alyenax/GabeCubeAura/wiki/Light-Bar#faceplate-extension-and-disconnection).

<!-- CITY-GALLERY-START -->
## All City variants

Each weather condition has six population ranges, shown in day and night versions. The player counts below are examples using Player Count Only with US thousands separators. Every GIF retains the full 24-second loop.

*Simulated Faceplate and light-bar output. These illustrations are not hardware recordings.*

[Clear sky](#clear) · [Partly cloudy](#partly-cloudy) · [Cloudy](#cloudy) · [Rain](#rain) · [Snow](#snow) · [Storm](#storm)

<h3 id="clear">Clear sky</h3>

<table class="city-variants">
<thead><tr><th scope="col">Players</th><th scope="col">Day</th><th scope="col">Night</th></tr></thead>
<tbody>
<tr><th scope="row">1–9<br><small>Example: 7</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, day, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, night, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10–99<br><small>Example: 42</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, day, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, night, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100–999<br><small>Example: 386</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, day, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, night, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">1,000–9,999<br><small>Example: 6,176</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, day, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, night, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10,000–99,999<br><small>Example: 32,809</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, day, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, night, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100,000+<br><small>Example: 184,627</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-day-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, day, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-clear-night-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: clear sky, night, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
</tbody></table>

<h3 id="partly-cloudy">Partly cloudy</h3>

<table class="city-variants">
<thead><tr><th scope="col">Players</th><th scope="col">Day</th><th scope="col">Night</th></tr></thead>
<tbody>
<tr><th scope="row">1–9<br><small>Example: 7</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, day, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, night, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10–99<br><small>Example: 42</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, day, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, night, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100–999<br><small>Example: 386</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, day, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, night, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">1,000–9,999<br><small>Example: 6,176</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, day, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, night, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10,000–99,999<br><small>Example: 32,809</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, day, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, night, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100,000+<br><small>Example: 184,627</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-day-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, day, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-partly-cloudy-night-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: partly cloudy, night, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
</tbody></table>

<h3 id="cloudy">Cloudy</h3>

<table class="city-variants">
<thead><tr><th scope="col">Players</th><th scope="col">Day</th><th scope="col">Night</th></tr></thead>
<tbody>
<tr><th scope="row">1–9<br><small>Example: 7</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, day, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, night, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10–99<br><small>Example: 42</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, day, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, night, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100–999<br><small>Example: 386</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, day, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, night, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">1,000–9,999<br><small>Example: 6,176</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, day, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, night, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10,000–99,999<br><small>Example: 32,809</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, day, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, night, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100,000+<br><small>Example: 184,627</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-day-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, day, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-cloudy-night-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: cloudy, night, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
</tbody></table>

<h3 id="rain">Rain</h3>

<table class="city-variants">
<thead><tr><th scope="col">Players</th><th scope="col">Day</th><th scope="col">Night</th></tr></thead>
<tbody>
<tr><th scope="row">1–9<br><small>Example: 7</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, day, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, night, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10–99<br><small>Example: 42</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, day, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, night, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100–999<br><small>Example: 386</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, day, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, night, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">1,000–9,999<br><small>Example: 6,176</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, day, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, night, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10,000–99,999<br><small>Example: 32,809</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, day, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, night, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100,000+<br><small>Example: 184,627</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-day-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, day, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-rain-night-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: rain, night, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
</tbody></table>

<h3 id="snow">Snow</h3>

<table class="city-variants">
<thead><tr><th scope="col">Players</th><th scope="col">Day</th><th scope="col">Night</th></tr></thead>
<tbody>
<tr><th scope="row">1–9<br><small>Example: 7</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, day, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, night, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10–99<br><small>Example: 42</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, day, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, night, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100–999<br><small>Example: 386</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, day, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, night, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">1,000–9,999<br><small>Example: 6,176</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, day, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, night, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10,000–99,999<br><small>Example: 32,809</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, day, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, night, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100,000+<br><small>Example: 184,627</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-day-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, day, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-snow-night-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: snow, night, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
</tbody></table>

<h3 id="storm">Storm</h3>

<table class="city-variants">
<thead><tr><th scope="col">Players</th><th scope="col">Day</th><th scope="col">Night</th></tr></thead>
<tbody>
<tr><th scope="row">1–9<br><small>Example: 7</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, day, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-01-09.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-01-09.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, night, 7 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10–99<br><small>Example: 42</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, day, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-10-99.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-10-99.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, night, 42 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100–999<br><small>Example: 386</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, day, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-100-999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-100-999.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, night, 386 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">1,000–9,999<br><small>Example: 6,176</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, day, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-1000-9999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-1000-9999.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, night, 6,176 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">10,000–99,999<br><small>Example: 32,809</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, day, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-10000-99999.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-10000-99999.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, night, 32,809 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
<tr><th scope="row">100,000+<br><small>Example: 184,627</small></th>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-day-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, day, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
<td><a href="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-100000-plus.gif?v=city-us-umbrella-1"><img src="https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-city-storm-night-100000-plus.gif?v=city-us-umbrella-1" alt="Steam Players City: storm, night, 184,627 example players" loading="lazy" decoding="async" width="416" height="440"></a></td>
</tr>
</tbody></table>
<!-- CITY-GALLERY-END -->

## If the previous image stays visible

Check the Internet connection, weather city and running Steam game. If a usable count or weather is missing, the previous picture is kept rather than replaced with an invented population. A connection failure is different from Steam reporting zero players.

Allow a new picture time to load. If it still does not appear, see [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting).
