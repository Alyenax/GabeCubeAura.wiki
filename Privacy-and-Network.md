# Privacy and network

Most lighting work happens on the Steam Machine. Some optional features need an online service; you choose which ones to use.

## Online features

| Feature | What it uses the connection for |
| --- | --- |
| Weather and city search | Finding the place you enter and requesting its Open-Meteo forecast |
| Steam Players City | Requesting the running game's current Steam player count |
| SteamGridDB | Searching and downloading artwork with your personal API key |
| Updates | Automatic release checks when enabled; downloading and installation only after your explicit actions |

Weather uses a location you choose manually, without automatic geolocation. Player counts do not require your Steam account identifier. Sampling artwork already installed in Steam does not upload that image.

## Screen and audio

Screen Sync processes the picture locally without saving or uploading captured images. Audio Sync uses system playback for lighting without saving an audio recording.

Microphone listening and voice recognition belong to the separate DVA plugin. Opening GabeCubeAura does not turn them on. Review DVA's own controls when setting up voice activation.

## Your artwork key

The SteamGridDB key is stored locally and excluded from configuration exports. Use **Forget SteamGridDB key** if you want to remove it. Already prepared artwork remains available without it.

Do not include an API key or other personal access details in a public support message. See [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting) for the information that is useful to share.

## Lighting protection

GabeCubeAura yields the native bar to Steam if CPU or GPU temperature reaches 94°C. It only resumes after both readings stay below 90°C for thirty seconds. Changing an effect does not disable that protection.

The Faceplate brightness setting is separate from the native bar. Pay attention to the USB power notice at higher brightness and use a comfortable level for your setup. Avoid unnecessarily frequent content changes; an animated GIF keeps playing without needing to be uploaded for every frame.


## Local reports and exports

**Settings → Advanced → Diagnostics → Export a local diagnostic** creates a redacted report on this machine. Nothing is uploaded automatically and no private connection is required. For capture failures, enable **Capture diagnostics · 5 minutes**, reproduce the problem, then export; the extra detail expires automatically. Review a report before choosing to share it.

Configuration JSON and creation ZIP exports are separate backups, not support reports. A configuration can include your chosen city and other personal choices; a creation ZIP includes prepared artwork. Neither export completes setup or applies new defaults. API credentials are excluded. See [Backups and reset](https://github.com/Alyenax/GabeCubeAura/wiki/Backup-Reset-and-Uninstall).


## Standard clocks and local support exports

The nine standard clock faces are rendered locally from the machine’s time and the selected palette/date format. They do not need a SteamGridDB key or an online clock service.

Diagnostics remain local. Review the exported report before sharing it for support; no private GitHub connection is required.
