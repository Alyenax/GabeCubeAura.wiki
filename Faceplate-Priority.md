# Faceplate Priority

Open **Settings → Faceplate Jsaux → Priority** to choose which application may use the matrix. Saved displays and brightness are preserved when you change the control mode.

| Faceplate control | Behaviour |
| --- | --- |
| **Automatic** | Follows your saved displays without reserving USB between transfers. |
| **GCA Priority** | Reserves the connection for GCA while active. |
| **Other app** | Stops GCA USB commands so another application can use the panel. The stored image may keep playing. |

Under **GCA Priority**, choose whether **Decky Animated Screensaver** and **Decky Vocal Assistant** may display their temporary content through GCA. These are separate plugins; their own settings remain in those plugins.

The current state is shown below the selector. A connection already opened by another application, or a privileged process, can still interfere; Priority is not a hardware repair. Explicit power off, sleep and protection rules remain in effect.

If control cannot be confirmed, read the current state and retry after the competing application has released the device. See [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting).
