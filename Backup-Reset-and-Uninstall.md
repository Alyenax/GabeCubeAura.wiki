# Back up, reset or uninstall

Open **Settings → Advanced → Data** to export, import or reset your configuration. Choose the action that matches what you want to keep.

## Save a configuration copy

Select **Export configuration JSON**. A progress message appears while saving, followed by a confirmation and the exact local file path. If saving fails, the error remains visible and you can retry. On a standard SteamOS setup, this is `/home/deck/Documents/GabeCubeAura-configuration.json`. Exporting again replaces that file.

The export contains your settings and per-game choices. It does not include your SteamGridDB key or a complete copy of prepared artwork. Keep any media you want to preserve separately before a complete reset.

## Complete saved-settings reference

Local exports include `calibration_reference`: every saved settings key and nested value, per-game profiles, Faceplate routes/themes, saved ambience recipes, artwork selections and preparation controls, and support preferences. Its coverage list names every settings key and collected store. Temporary previews and running timers are excluded. The original preset name is preserved here even though the compatible import block flattens it into a custom setup.

This reference is readable metadata for later consultation. It does not apply new defaults. Keep artwork media separately. The standard importer below continues to restore global settings and game profiles rather than apply the extra independent stores automatically.

## Save prepared media separately

With a Faceplate connected, open **Advanced → Data → Export a saved creation**. Select an active saved creation, then **Export creation locally**. If the list is empty, apply the intended artwork for a game first. The result gives the local ZIP path and checksum. The ZIP includes the prepared GIF, its available native Dashboard background and creation metadata, without credentials.

Keep that file separately before erasing the library. **Import configuration JSON** below accepts settings JSON, not a creation ZIP.

## Import settings

Select **Import configuration JSON**, choose an export and confirm. Import replaces saved settings and per-game preferences and stops a running personal timer. An invalid file leaves the current settings in place.

## Choose a reset

| Action | What changes | What stays |
| --- | --- | --- |
| **Reset settings only** | Returns settings and per-game preferences to defaults; forgets Faceplate setup and routes; stops the timer | Saved artwork, ambiences and SteamGridDB key |
| **Reset to defaults** | Deletes settings, profiles, saved artwork, ambiences and the SteamGridDB key; stops the timer | Files you exported separately and other plugins' data |

The complete reset asks you to confirm **Erase all GCA data**. This cannot be undone. Export what you need first. If an update or cleanup is running, finish or cancel it before trying again.

After a reset, complete the general guided setup. **Follow GabeCubeAura automatically** defaults to On again. Faceplate setup is forgotten independently of saved artwork: if you finish general setup without a Faceplate, reconnect it by USB and use **Set up my Faceplate** in the Decky panel. This remains true after restarting the plugin. An old routing revision or saved artwork no longer counts as a completed device setup.

Settings-only reset keeps your library and access keys. It does not erase the physical panel, firmware, local diagnostic evidence or flash-protection history. Those records do not suppress the setup prompt.

## Uninstall

Use Decky's plugin settings to uninstall GabeCubeAura. If you also want to erase its saved content, use the complete reset before uninstalling.

DVA and [DAS](https://github.com/Alyenax/Decky-Animated-Screensaver) are separate plugins with their own data. Removing GabeCubeAura does not remove their libraries or settings, although their optional GCA lighting/Faceplate output will no longer be available.

For an upgrade problem, try [Updates and recovery](https://github.com/Alyenax/GabeCubeAura/wiki/Updates-and-Recovery) before erasing anything.
