# Updates and recovery

Open **Settings → Updates** to check for a new version, review its changes and install it. Opening the page does not download or install an update by itself.

**Current stable: 1.6.0.** Read [what’s new](https://github.com/Alyenax/GabeCubeAura/wiki/Release-1.6.0).

## Update manually

1. Select **Check for updates**.
2. Use **View release notes** to see what changed.
3. Select **Download update** and wait while the package is checked.
4. Select **Install [version]** and confirm. Decky restarts briefly.

Downloading only prepares the update. You can cancel preparation before installation begins; the installed version is kept. Let installation finish before restarting the machine or changing plugin files.

## Automatic checks

In **Preferences**, **Automatically check for updates** is enabled by default on a fresh installation and after resetting settings, with an initial interval of **24 hours**. A saved choice to disable checks is preserved when updating. You can choose one, three, six, twelve or 24 hours. The public version has no five- or fifteen-minute option; inherited values at those intervals move to 24 hours. You can also enable a Decky notification when an update becomes available.

**Stable** provides normal public releases. **Beta** also offers published prereleases. Use Stable unless you want to try upcoming changes. Changing back from Beta can offer the current stable version even if its number is lower.

## Installation choices

The public settings page does not offer automatic downloading and installation. Use the update actions above to download and install a release. An earlier automatic-install choice is not carried over when this build starts.

## Package limits

The current updater accepts packages up to **1 GiB compressed**, **4 GiB extracted** and **32,768 entries**, with checksum, safe-path, space and staging checks. These are software limits, not a recommendation to download a large package. Public 1.4.0 still applies its older **5 MiB / 20 MiB / 512-entry** limits to its first upgrade, so that initial package must remain compatible.

## Your settings and artwork

Updates preserve saved settings and prepared artwork. The downloaded package is checked before installation. [Export configuration](https://github.com/Alyenax/GabeCubeAura/wiki/Backup-Reset-and-Uninstall) before an important change if you want your own settings copy too.

## Return to a previous version

Open **Return to the previous version**. If a local backup is available, use **Verify backup**, read the confirmation and restore it. The page says when no backup exists.

Restoring a version also restores its saved settings and artwork selections. Changes made after that backup may no longer be selected. If an update fails, follow the message on screen or see [Troubleshooting](https://github.com/Alyenax/GabeCubeAura/wiki/Troubleshooting); resetting all content should not be the first step.


Setup completion is not required to open Updates. If the guide has an old recovery warning, update access remains available. Restarting the guide keeps active settings and can proceed even when the old attempt cannot be archived. A guide restart and a rollback are different operations; see [First-time setup](https://github.com/Alyenax/GabeCubeAura/wiki/First-Setup) before resetting data.
