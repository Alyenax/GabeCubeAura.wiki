# First-time setup

Open GabeCubeAura in Decky's quick-access menu and select the setup shortcut. The guide is optional: quick controls, Settings and updates remain available before it is complete. Apply guided choices only when you are ready.

The guide reserves space below Steam’s top bar and above its bottom bar. The title, **Restart setup**, **Continue**, **Back** and the final confirmation remain reachable; the content scrolls within that space.


## Upgrading from 1.4.0

Your existing light-bar setup stays available. When GCA detects a Faceplate that has not been configured, a yellow message appears in the Decky panel with **Set up my Faceplate**. This opens the Faceplate and relevant optional-service steps without changing your light-bar preset or brightness.

Confirm the display choices, or choose **Not now** and confirm to leave the Faceplate disabled. The choice is remembered. Connecting a Faceplate or opening the guide does not apply settings. Existing saved Faceplate configurations do not trigger this reminder.

## 1. Choose your experience

Choose **Keep initial settings** to retain the supplied calibration, or select Moderate, Atmosphere, Signals or Immersive. The guide explains the Home and in-game displays and can play a temporary ten-second preview on a detected native light bar. Use **Replay preview · 10 s** to compare the result.

The preview plays temporarily on the light bar. It does not save your choices or change the Faceplate. Your usual display returns when it ends.

## 2. Set brightness

The supplied initial calibration starts at **15/255** day brightness. Evening dimming is initially off; its optional level is **75%** of the selected day brightness. Existing configurations and resumed setup keep their saved choices.

Choose a comfortable level for your room. Night brightness uses the selected city's sunset and sunrise. The city is shared with weather, so you only choose it once. Routes and ordinary lighting presets keep the global brightness values you set.

## 3. Add a Faceplate if connected

A detected JSAUX Faceplate adds relevant Home and in-game choices. Choose **Yes, configure it** or **Not now**, then confirm the review. **Follow GabeCubeAura automatically** defaults to On, while existing saved choices are preserved. You can continue if the Faceplate is disconnected and apply its choices later.

Confirming **Yes, configure it** for a connected Faceplate activates the saved display through the normal power and transfer loop. **Not now** and an unplugged panel do not activate it. System sleep and global display Off retain their protections.

The Faceplate’s own brightness is separate from the light bar; the initial calibration uses **70%**. Review the USB-power notice above 70% and choose a level suitable for your connection. Dashboards do not need a clock: new custom Dashboards keep the clock off. The [clock page](https://github.com/Alyenax/GabeCubeAura/wiki/Dashboards-and-Clock) describes the optional setting.

## 4. Choose optional services

Choose a city or postal code for weather and sunset dimming. Review the matching location instead of accepting the first result blindly. You may continue without a city; weather then waits for configuration.

A personal SteamGridDB key is optional and used for online artwork browsing. Local Steam images remain usable when available. Saving a key and verifying it are different states: a green check means the connection was validated.

## 5. Review and confirm

Read the summary, then confirm to save the configuration and apply Faceplate choices. Until confirmation, the active configuration is preserved. The guide normally saves progress so you can resume if setup is interrupted. If that progress file cannot be used, you can continue for the current session; unsaved progress may be lost when GCA restarts.

To revisit the guide, open **Settings → Advanced → General → Guided setup**. The guide stays optional on first startup and after a settings reset. You can leave it at any time and use the normal controls. Final confirmation is required only to apply the choices made inside the guide; opening or restarting it does not replace your active configuration. Voice assistant setup belongs to the separate voice plugin, not this guide; see [Integrations](https://github.com/Alyenax/GabeCubeAura/wiki/Integrations).

<!-- extended-media -->
## More animated examples

### Immersive setup preview

![The ten-second Immersive setup preview.](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-setup-preview.gif)


## Restart an interrupted guide

Use **Restart setup**, which stays visible above the scrolling content and is highlighted on errors. It returns to the first step while keeping active settings, service keys, Home/game routes and prepared media.

GCA archives the old attempt when possible. An unexpected file owner or type, invalid contents, or an unavailable archive does not make that archive a condition for restarting. Unusable progress storage falls back to the current session; this does not require deleting files or changing their permissions.

**Keep my settings and resume** also retains the current configuration. Old guide records are archived when possible and are not replayed over saved settings at startup. Close the guide at any time to keep using normal controls. A saved setup warning does not reserve the display.
