# Performance and controller batteries

| Performance | Four controller colours |
| :---: | :---: |
| ![Simulated CPU GPU meter on the plain Steam Machine model](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-performance.gif) | ![Four distinct native player colours on the plain Steam Machine model](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-four-controllers.gif) |

*Rendered demonstrations with illustrative readings. Four-player colours: P1 cyan, P2 amber, P3 violet, P4 green.*

## Performance on the native light bar

Open **Settings → Signals light → Performance**. Choose CPU, GPU or both, a response profile, direction, and temperature palette. Responsive reacts quickly; Balanced and Smooth calm short changes. Cool and Hot temperatures define the colour range, with a middle colour blended between them.

In mixed mode each signal uses eight pixels and the centre stays dark. Length represents load and colour represents temperature. Mirroring lets the two meters grow towards the middle. Dark-pixel calibration can compensate for light bleeding through the native diffuser.

Select Performance as Home, in-game or a per-game display in **Display Light → Display**. The quick panel shows available CPU/GPU readings independently of whether the meter currently owns the bar. Sensors are sampled every half-second; missing or stale readings do not remain labelled live.

Performance is a native light-bar display. For the Faceplate, use Artwork, a Dashboard or another matrix scene.

## Controller batteries

Open **Signals light → Controllers**, then select Controllers as the permanent route where wanted. One to four controllers use fixed seats: two and four are mirrored; three use left-to-right zones. Separators and charge tips keep the gauges distinct.

The automatic colour preset uses battery colours with one controller and distinct player-seat colours with several. Manual choices retain either meaning at every controller count. Previewing one to four players does not alter Steam's actual controller roster.

Connection and low-battery alerts have their own switches. Choose where alerts may appear: Off, Home, in game, or both. The low-battery threshold is adjustable from 5% to 30%. Charging can be Off, Brief, continuous at Home, or continuous everywhere; continuous charging stops at full charge.

## Missing or imprecise data

Battery support depends on the controller and connection. A missing reading is not 0%, and coarse battery categories are not converted into an invented exact percentage. Check Steam's own controller information and reconnect if a reading is missing.

The optional [Dashboard](https://github.com/Alyenax/GabeCubeAura/wiki/Dashboards-and-Clock) can display controller information too. Its combined information rows use P1; the dedicated Controllers row supports both connected players. Economy refresh may round matrix percentages to five-point steps, without changing Steam's native reading.

A countdown or higher-priority Steam event can replace either permanent display temporarily. The [priority guide](https://github.com/Alyenax/GabeCubeAura/wiki/Routing-and-Priorities) explains the return behaviour.

<!-- extended-media -->
## More animated examples

### One to four controller zones

![Separate battery zones for one to four controllers.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-controller-seats.gif)

### Controller alerts

![Connection, low-battery and charging animations.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-controller-alerts.gif)
