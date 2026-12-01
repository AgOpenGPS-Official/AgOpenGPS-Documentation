---
title: 'Update AgOpenGPS'
description: 'Update AgOpenGPS and AgIO with the built-in updater, from a USB stick or by hand.'
sidebar:
  order: 2
---

_Checked against AgOpenGPS and AgIO 6.8.6._

Since version 6.8.2, AgOpenGPS has a built-in updater: it downloads the new
version from GitHub, or takes it from a USB stick, and replaces the program
files. Your fields, profiles and settings aren't in the program folder, so an
update doesn't touch them; still,
[back them up](/software/setup/backup/) before a big update. This page shows
how to update with the updater, and how to update by hand, for example from a
version before 6.8.2.

## Update with the updater

You need an internet connection, or the new version on a USB stick (see
[From a USB stick](#from-a-usb-stick)). The numbers in the screenshots are the
step numbers.

1. Close the field, if one is open. The updater doesn't start while a field is
   open.
2. In the [main menu](/software/agopengps-orientation/#main-menu), tap
   **Check for Updates**. The **AgOpenGPS Updater** opens and shows your
   **Current Version**.

   ![The main menu of AgOpenGPS, with Check for Updates marked for step 2](./img/agopengps-main-menu-updates.png)

3. Tap **Check for Updates** in the updater. It asks GitHub for the latest
   release and shows it under **Latest Version**, or tells you that you're
   using the latest version. Leave **Include pre-release** unticked unless you
   want to help test the next version before it's released.

   ![The AgOpenGPS Updater with version 6.8.6 available, with Check for Updates, View Release Notes and Install Update marked for steps 3 to 5](./img/updater-update-available.png)

4. To see what's new, tap **View Release Notes**.
5. Tap **Install Update** and confirm with **Install**.

The updater then works on its own:

- It closes AgOpenGPS and AgIO. AgOpenGPS shows its exit countdown and closes.
- It downloads the new version.
- It copies the program folder into a backup folder inside it, named
  `.backup_` followed by the old version and the date. It keeps the last three
  backups.
- It copies the new files over the old ones. If this fails, it puts the
  backup back.
- It starts AgOpenGPS again, which starts AgIO.

Your fields, profiles and settings aren't touched.

:::note[Firmware]
The updater only updates AgOpenGPS and AgIO, not the firmware on your boards.
New releases sometimes need new firmware; the release notes say so. See
[Configuring the Teensy](/hardware/boards/configuring-boards/configuring-the-teensy/)
for how to load it.
:::

### From a USB stick

For a tablet without internet, download the zip of the new version on another
computer, for example AgOpenGPS_6.8.6.zip from the
[latest release](https://github.com/AgOpenGPS-Official/AgOpenGPS/releases/latest),
and copy it to a USB stick. Don't rename or extract it: the updater looks for
a zip whose name starts with AgOpenGPS and that contains AgOpenGPS.exe. It
only searches drives that Windows treats as removable, such as USB sticks, not
USB hard disks. Put only one version on the stick: the updater doesn't compare
versions and installs whatever zip it finds.

1. Plug the USB stick into the tablet.
2. Start the updater as in steps 1 and 2 above. If it finds the zip, it uses
   it straight away and shows its version under **Latest Version**. Otherwise
   tap **Use USB**.
3. Tap **Install Update** and confirm with **Install**.

## Update by hand

Versions before 6.8.2 don't have the updater, and you can always update by
hand instead:

1. Download and unblock the new version and extract it into a new folder, as
   in steps 1 to 3 of [Install](/software/setup/install/#install).
2. Close AgOpenGPS and AgIO, and start AgOpenGPS.exe from the new folder.
   Update any shortcuts to point to the new folder.
3. Once everything works, you can delete the old folder.

The new version finds your data in the same place, as long as you start it with
the same Windows user.

:::note[From a version before 6.8.2]
Version 6.8.2 split the vehicle profile into a vehicle and a tool profile. When
you update from an older version, AgOpenGPS shows **Old format profiles
detected** at the start. Tap **Convert Old profiles** in the
**Vehicle / Tool** dialog to import them. The old profiles stay in the
Vehicles folder of your [data folder](/software/setup/backup/#where-your-data-is).
:::

## Check that it works

- AgOpenGPS starts again after the update, and the terms and conditions show
  the new version.
- Your vehicle and tool profiles are loaded and your fields are in the field
  list.
- AgIO connects to your hardware as before.

## If it doesn't work

- **Close Field first to run Updater:** close the field, then try again.
- **The updater must be started from AgOpenGPS:** you started
  AgOpenGPS.Updater.exe directly. Start it from the main menu of AgOpenGPS
  with **Check for Updates**. (The message names a Tools menu; the entry is in
  the main menu.)
- **Updater not found:** AgOpenGPS.Updater.exe is missing from the program
  folder, or your version is older than 6.8.2. Update by hand.
- **Failed to check for updates:** the tablet can't reach GitHub. Check the
  internet connection, or use a USB stick.
- **No update file found** with **Use USB:** the zip isn't on the USB stick, it
  was renamed or extracted, or the USB stick isn't ready yet. Copy the zip from
  the release page again.
- **Installation failed … Backup was restored:** the old version is back in
  place. A program in the folder may still have been running; restart the
  tablet and try again, or update by hand.
- **Something is wrong after the update:** the previous version is in the
  newest `.backup_` folder in the program folder. Close AgOpenGPS and AgIO and
  copy the contents of that folder back into the program folder.
