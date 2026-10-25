# Light events and game launches

Open **Settings → Signals light → Events**. Use **Event to configure** to reach Light events or Game launches. These are temporary layers, independent of the permanent Home/in-game display.

## Light events

Each category has a switch, style selector and local preview. A cue briefly replaces the eligible current display and then returns to the current route.

| Event | Source and behaviour |
| --- | --- |
| Notification | A Steam notification; Return beacon is the fresh-install style |
| Screenshot | Detection of a newly written Steam screenshot; an icy shutter and echo styles are available |
| Achievement | Steam's achievement notification; Constellation is the supplied starting style |
| Recording | Start/stop traces plus an optional persistent centre marker over compatible displays |

The recording marker uses a red centre pixel with dark neighbours by default to remain legible through the diffuser. It does not overwrite another event animation or the Playtime countdown. Screen Sync avoids competing capture when Steam recording or another capture consumer is detected and uses its configured fallback.

If a preview works but the real event does not appear, check the event switch and whether Steam showed that event. See [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting) for more help.

| Notification | Screenshot | Achievement |
| :---: | :---: | :---: |
| ![Simulated notification light cue](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-notification.gif) | ![Simulated screenshot light cue](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-screenshot.gif) | ![Simulated achievement light cue](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-achievement.gif) |

![Simulated recording start, marker and stop light cue](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-recording.gif)

*Rendered event examples; they do not test a Steam callback.*

## Game launches

![Simulated artwork-colour game-launch sequence](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-game-launch.gif)

Enable **Animate from game artwork**. GCA reacts to a newly running Steam AppID; starting the plugin while a game is already running does not replay the sequence.

Choose Hero, Header or Capsule as its separate local artwork source. Extract two or three dominant colours, or use a custom per-game palette. Choose a pattern and duration from three to 45 seconds. The catalogue contains ten launch patterns.

A launch sequence is separate from the permanent Artwork route. It can play above Weather, Controllers or another compatible permanent display. A short alert pauses its visible timer; the sequence resumes afterwards. The final five minutes of a countdown cancel and outrank it.

Use the local preview before saving a more energetic effect. Read [Routing and priorities](https://github.com/Alyenax/GabeCubeAura/wiki/Routing-and-Priorities) if the animation is suppressed by Steam ownership, protection or another higher-priority event.

<!-- extended-media -->
## More animated examples

### Ten launch movements

![Ten launch movements using an illustrative game palette.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-launch-patterns.gif)

### Event signals

![Nineteen notification, screenshot, achievement and recording signals.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-event-gallery.gif)
