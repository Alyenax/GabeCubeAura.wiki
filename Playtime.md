# Playtime and personal timers

Playtime shows remaining time on the native bar. The bar empties from right to left, turns amber below fifteen minutes and red below five. In the last eight seconds, three short white flashes repeat until zero.

| Native light bar | Optional Faceplate |
| :---: | :---: |
| ![Simulated personal countdown on the native bar](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-countdown.gif) | ![Simulated Faceplate personal countdown without a clock](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/faceplate-countdown-resident-evil.gif) |

*Illustrative timer progression, not a real deadline.*

## Start a personal timer

Open **Settings → Signals light → Timers**, or the timer control in the quick panel. Choose a duration from one to 240 minutes. Select its starting colour and scale: the timer's own duration or a fixed one-, two-, three- or four-hour full bar.

Start it explicitly. The timer keeps running with Decky's panel closed, without a Faceplate and without a voice assistant. Stopping it ends the timer. With **Remaining time on Faceplate** enabled, personal timers can be displayed in a [Faceplate Dashboard](https://github.com/Alyenax/GabeCubeAura/wiki/Dashboards-and-Clock) or [Steam Players City](https://github.com/Alyenax/GabeCubeAura/wiki/Steam-Players-City#timer-priority), before the saved content returns.

In City rows that include players, the compact player count stays on the left and the timer takes the right-hand information slot. With **Without player count**, City uses the full Dashboard timer row. The timer does not change the saved City row or its battery display setting. It also does not force a newer Steam player count past City's hourly schedule.

## Optional end action

Do nothing is the default. Sleep and shutdown are optional actions that require confirmation when you start the timer. Save your game before using them. Stopping the timer or choosing Do nothing disarms the pending action. A preview does not schedule a power action.

## Steam Families

When Steam exposes a remaining-time limit for a running game, GCA can show that deadline automatically. Changing or closing the game clears the former game's family countdown. The signal is information from Steam; it is not a replacement for Steam's parental controls.

A Steam Families deadline does not itself trigger GCA's optional personal-timer sleep or shutdown. Missing family information does not create a timer.

## Priorities and freshness

During most of a countdown, launch effects can take the bar temporarily and then the timer returns. In the final five minutes the deadline outranks game-launch effects. Short events and Steam/hardware safety rules still apply as described in [Routing and priorities](https://github.com/Alyenax/GabeCubeAura/wiki/Routing-and-Priorities).

A Faceplate timer is baked into prepared images in minute steps and may update later than the native light-bar countdown. It turns red for the final five minutes, shows **<1MIN** in the last minute and briefly shows **TIME'S UP** at expiry. The saved information row returns after cancellation or completion. Keeping the custom Dashboard clock off does not disable timer information you explicitly choose. Check the native countdown and Steam for the current deadline when matrix information is delayed.
