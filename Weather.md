# Weather and evening dimming

The next-hour row uses a cyan scalloped umbrella beside the precipitation percentage. The separate weather-condition icon describes the forecast.

Weather uses a city you select manually. Open **Settings → Weather → Forecast**, search for a city or postal code, and confirm the matching place. If entering a country name, use the full name rather than a two-letter abbreviation. No automatic location detection or weather API key is required.

Current conditions come from Open-Meteo, normally about every fifteen minutes. The same city supplies solar times for night brightness and conditions for the optional Faceplate. A saved forecast is not proof of a live connection; check status and age if conditions look stale.

| Native light bar | Optional Faceplate |
| :---: | :---: |
| ![Simulated weather light-bar scenes](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-weather.gif) | ![Simulated full-matrix weather scene](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather.gif) |

*Rendered conditions are illustrative, not a live forecast.*

## Native light-bar scenes

Select Weather for Home or games in **Display Light → Display**. In **Weather → Animations**, choose the loops for clear, cloudy, partly cloudy, rain, snow and storm conditions, with day/night alternatives. The catalogue has 28 day/night animation choices. Rain · day and Rain · night each offer Bluewater and Pearl Rain. Snow and Thunderstorm also have separate day/night entries, each with two independently saved animation choices. Previews work without a network connection or saved city. Use **Preview this animation** for the selected condition; the former separate day/night colour-test buttons have been removed. The Faceplate image preview appears here only while a Faceplate is connected. The light-bar preview remains available.

LED previews in Settings and Decky use a shared colour-only stream targeting about 20 frames per second, so the brief rain contacts and their ripples remain visible. The Decky panel reads the latest composed engine frame, including overlays. Preview reads pause when the panel or document is hidden; they do not start a capture, write to the LEDs or save settings.

Weather scenes express conditions through motion and colour. They do not map the temperature onto LED colours. Effect brightness and faint-pixel cutoff help tune the physical diffuser; global day/night brightness still limits the output.

## SteamOS indicator

An independent top-bar indicator can show a locally bundled icon and temperature in °C or °F. Choose its icon style in Weather settings. This does not require Weather to own the bar. Its placement relies on SteamUI and can change with Steam updates; the existing report of one working Steam Machine does not establish compatibility with every Steam build.

## Faceplate weather

The optional [Faceplate](https://github.com/Alyenax/GabeCubeAura/wiki/Faceplate) can show animated realistic weather across the full matrix, or a [Dashboard](https://github.com/Alyenax/GabeCubeAura/wiki/Dashboards-and-Clock) with a small conditions notch and a chosen bottom row. They use the same selected city. A clock is optional and off for new custom Dashboards.

Forecast rows can show Next hour or Today. In the next-hour row, the umbrella identifies the probability of precipitation. The separate weather icon shows the expected conditions. Values and icons are real only when usable source data is available; GIF examples contain illustrative readings.

## Bluewater and Pearl Rain, day and night

In **Weather → Animations → Condition to configure**, choose **Rain · day** or **Rain · night**, then select Bluewater or Pearl Rain independently for each. The Faceplate weather catalogue shares these choices. Existing rain preferences are initially copied to both periods, and later changes are saved separately. The automatic route uses the matching choice for local day/night conditions on both the Faceplate and the light bar. This colour change is independent of night dimming; disabling dimming does not force daytime colours.

| Rain style | Day | Night |
| --- | :---: | :---: |
| **Bluewater** | ![Bluewater day: covered cyan harbour with original blue light-bar rain](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-bluewater-day.gif) | ![Bluewater night: blue harbour with original light-bar rain contacts](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-bluewater-night.gif) |
| **Pearl Rain** | ![Pearl Rain day: green ruins with matching green-turquoise rain impacts](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-pearl-rain-day.gif) | ![Pearl Rain night: ink-blue ruins with matching violet rain contacts](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-pearl-rain-night.gif) |

Bluewater day uses a darker petrol rain head and a soft cyan tail, so the falling rain remains visible against both the pale sky and the buildings. Pearl Rain night keeps the ruins dark with pearl-coloured rain. The Faceplate keeps its native temperature display in °C or °F.

The light bar uses its own saturated palette rather than copying pale tones from the picture. Bluewater uses its original blue background, clear contacts and small ripples in both day and night; the later magenta/violet contacts have been removed. Pearl Rain shifts from green/turquoise to cobalt with brief violet contacts. Short contacts spread into two small ripples, then fade.

Pale grey and brown can shift toward blue or red on the physical bar, and diffuser white can reduce contrast. Pearl Rain keeps its dedicated saturated phase palettes. Bluewater restores its original signal and contact intensities. Keep global brightness at a comfortable level; a brighter picture does not need a white light bar.

*These are software-rendered illustrations using the native weather frames and LED colours, not recordings of the physical diffuser. Each example runs for 24 seconds, preserving the 2.4-second Faceplate loop and eight-second light-bar loop. The 12°C reading is illustrative. Final colour and contrast still need checking on the device.*

## Snow and thunderstorms, day and night

In **Weather → Animations → Condition to configure**, choose **Snow · day**, **Snow · night**, **Thunderstorm · day** or **Thunderstorm · night**. Select either animation for each period independently. These preferences are shared with the Faceplate catalogue and automatic routes. Existing settings and older imports initially copy the previous selection to both periods; later changes remain independent. The preview always uses the selected period, even if the current local weather is in the opposite period.

| Animation | Day | Night |
| --- | :---: | :---: |
| **Melting snowfall** | ![Daytime Mountain Outpost and white LED snow with the original melting gaps](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-melting-snowfall-day.gif) | ![Original snowy night scene and white LED snow field](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-melting-snowfall-night.gif) |
| **Snow takes hold** | ![Daylight snowfall and white flakes settling on the light bar](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-snow-takes-hold-day.gif) | ![Night snowfall and white flakes settling on the light bar](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-snow-takes-hold-night.gif) |
| **Pulse and echoes** | ![Daylight Sea Fortress with dark storm clouds and white LED lightning](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-pulse-and-echoes-day.gif) | ![Original night fortress and white LED lightning with its echoes](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-pulse-and-echoes-night.gif) |
| **Storm break** | ![Daylight squall with the original double strike and pause](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-storm-break-day.gif) | ![Original night storm with white double strikes and the same pause](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-storm-break-night.gif) |

Daytime Faceplate snow uses cyan winter light, dark rocky planes and fixed petrol/light flake colours. The yellow night reflection is removed from the snowy path, including its artificial brightness; warmth stays limited to the window cores. The painted disc is veiled and fixed bright sky points are subdued; moving flakes keep their original paths. Daytime storms lift sea and stone while retaining a dark cloud bank around the existing lightning. Flash timing and the original night background files are retained.

The light bar uses the original white snow and white lightning in both day and night. Snow gaps, accumulation, flash intensities, lightning echoes and truly off intervals keep their original choreography. The separate day/night animation choices stay available. None of these choices changes global brightness or night dimming.

*Illustrations use the implemented native frames and LED provider. Each new example runs for 24 seconds, with 24 Faceplate frames per 2.4-second loop and a 20 Hz sample of the eight-second bar loop. Temperatures (2°C / 14°C) are illustrative. Physical colour and contrast remain to be checked on the device.*

## Night mode

Enable night dimming in **Display Light → Display → Light bar brightness** or guided setup. Choose a percentage of the day level. The change follows local sunset and sunrise for your chosen city. You can use it while displaying Artwork, Performance or another effect; Weather does not need to be the permanent route.

If weather is unavailable, inspect the city, network and data age. An ambience may use its bundled fallback until a current scene exists; do not reset all settings to repair a location lookup.

<!-- extended-media -->
## More animated examples

### Light-bar weather catalogue

![A 22-scene light-bar gallery, preserving each illustrated sequence.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-weather-gallery.gif)

### Faceplate weather catalogue

![A 22-scene Faceplate and light-bar gallery with illustrative conditions.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-weather-gallery.gif)

These galleries show the earlier 22-scene selection. The current animation menu has 28 day/night choices; the separate rain, snow and storm examples above illustrate its additional period-specific choices.

If you remove the weather city or its data is unavailable, weather-backed Faceplate routes use a neutral background with unknown weather readings. Saved display choices remain unchanged. Normal weather returns when valid data is available.
