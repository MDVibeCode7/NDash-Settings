<h1 align="center"><img src="ndash/packaging/icon.png" width="40" height="40" alt="" valign="middle"> NDash Settings</h1>

<p align="center">
  <strong>Keep your NDash layout and preferences when you update the dashboard.</strong><br>
  Optional backup helper for Hyundai Standard Gen5W · Version 1.0.0<br>
  <sub>By TheStarLordz (<a href="https://github.com/MDVibeCode7">MDVibeCode7</a>) and NDash contributors · <a href="#copyright-and-forks">Copyright and forks</a> · <a href="VERIFY.md">Verify a download</a></sub>
</p>

<p align="center">
  <strong><a href="https://github.com/MDVibeCode7/NDash-Settings/releases/download/v1.0.0/one.ndash.settings-1.0.0-nemesis-usb.zip">Download for USB</a></strong> ·
  <a href="https://github.com/MDVibeCode7/NDash-Settings/releases/tag/v1.0.0">All downloads</a> ·
  <a href="https://github.com/MDVibeCode7/NDash">Get NDash</a>
</p>

NEMESIS Manager can remove an app’s data during an update. **NDash Settings** keeps a separate copy of your dashboard preferences on the same head unit. If you reinstall [NDash](https://github.com/MDVibeCode7/NDash) with no local preferences, it can restore that copy on first launch. The helper is optional and does not install the dashboard or change vehicle settings.

> **Already using NDash Settings 1.0.0?** Keep it installed. This is the same signed helper previously released alongside NDash. You don’t need to reinstall it. Removing the helper or clearing its data deletes the backup.

## Set it up once

Use the regular **NDash 0.4.1 or later** and a compatible Standard Gen5W head unit with **NEMESIS 1.17 or later** already installed. Set up while safely parked.

1. Extract the [USB installer](https://github.com/MDVibeCode7/NDash-Settings/releases/download/v1.0.0/one.ndash.settings-1.0.0-nemesis-usb.zip) to the root of a clean USB drive. You should see `NEMESIS.data` and a `packages/` folder. Leave the ZIP inside `packages/` compressed.
2. Install **NDash Settings** through NEMESIS Manager. Open the helper once, then close it. **Ready · no backup yet** is normal at this point.
3. Open **NDash**. Go to **Settings → General → Radio backup**. If you haven’t customized anything yet, change a supported setting, such as the theme.
4. Wait for **Saved on this radio**. Check this in NDash before updating or reinstalling the dashboard. Keep the helper installed throughout the update.

## What stays on the radio?

| Saved by supported NDash versions | Not saved by this helper |
| --- | --- |
| My Dash layout, dashboard order and start page | Saved drives, Drag runs and diagnostic reports |
| Themes, custom colors, units and Garage setups | Live readings, current drive mode and recording state |
| Displayed redline, Shift Lab settings and page button preferences | Consent choices and the 6MT editing opt-in |

**Export drives, runs and reports separately.** The helper is not a cloud backup and cannot move settings between radios or recover data already lost. NDash 0.4.0 cannot create a backup with this helper.

## Restore or check a backup

Open NDash after a clean reinstall. A successful restore shows **Restored from this radio**. Check your layout before driving.

- **Backup file present** in the helper only confirms that a file exists. Check **Radio backup** in NDash to confirm the save.
- **Backup unavailable** or **Backup found · reopen NDash to restore**: close and reopen NDash while parked. Wait for confirmation before updating.
- **Previous backup protected · current settings differ**: NDash has kept the older backup. Choose **Use current settings instead** only if you want to replace that backup with the settings now in NDash.

## Package and privacy

NDash Settings (`one.ndash.settings`) has no network or shared-storage permissions. The helper stores one local snapshot in its own app data. It checks the dashboard’s package name and signing certificate before allowing access. The dashboard also checks the helper. Use the official pair, not a Lab or test build.

For the NEMESIS Store, use the [application package](https://github.com/MDVibeCode7/NDash-Settings/releases/download/v1.0.0/one.ndash.settings-1.0.0-nemesis-package.zip) unchanged. For manual installation, use the USB installer above. [Verify the release checksums](https://github.com/MDVibeCode7/NDash-Settings/releases/download/v1.0.0/NDash-Settings-1.0.0.sha256).

## Source

This repository contains the [helper app](radio/), its icons and its [build scripts](scripts/). The `ndash/` directory contains only the shared artwork. The [dashboard](https://github.com/MDVibeCode7/NDash) manages saving and restoring preferences; see its [list of supported settings](https://github.com/MDVibeCode7/NDash/blob/v0.4.11/ndash/src/main/java/one/ndash/RadioSnapshot.java).

[Build instructions](BUILDING.md) · [GPL-3.0-only](LICENSE) · [Copyright notice](NOTICE)

## Copyright and forks

Copyright (C) 2026 TheStarLordz (MDVibeCode7) and NDash contributors.

You can copy, modify and redistribute NDash Settings, including commercially, under [GPL-3.0-only](LICENSE). See the [project notice](NOTICE) for the original credits and scope. If you distribute a copy:

- Preserve the required copyright, licence and no-warranty notices. Include the GPLv3 licence.
- For a modified version, clearly state that you changed it, give a relevant date and keep the covered work as a whole under GPLv3.
- For an APK or NEMESIS ZIP, provide the matching **Corresponding Source** under section 6. For a download, one option is to offer the complete source and build scripts alongside it at no extra charge. A link to unmodified upstream code doesn't cover your changes.

**Please label independent builds as unofficial.** Use a distinct name and icon so people can tell who published a build. A simple credit works: “Based on NDash Settings by TheStarLordz (MDVibeCode7) and NDash contributors. This is an unofficial fork.” These branding requests are not extra licence conditions. The [licence](LICENSE), especially sections 4–6, governs redistribution.
