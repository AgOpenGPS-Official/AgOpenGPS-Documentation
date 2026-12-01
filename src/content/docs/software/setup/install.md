---
title: 'Install AgOpenGPS and AgIO'
description: 'Download AgOpenGPS and AgIO, start them for the first time and try the simulator.'
sidebar:
  order: 1
---

_Checked against AgOpenGPS and AgIO 6.8.6._

AgOpenGPS comes as a zip file with two programs: AgOpenGPS, which does the
guidance, and AgIO, which talks to your hardware. There's no installer: you
extract the zip into a folder and start the programs from there. This page
takes you from the download to both programs running, with the simulator if
you just want to try it.

## What you need

A Windows 10 or 11 computer or tablet with an Intel or AMD processor. Android
and ARM tablets don't work. See
[Windows tablet](/hardware/other-components/tablet/).

:::note[Video]{icon="youtube"}
The first three minutes of a
[video on YouTube](https://www.youtube.com/watch?v=WiyDXU-lgrM) show the
install with an older version of AgOpenGPS. Some screens look different now;
the steps on this page are checked against AgOpenGPS and AgIO 6.8.6.
:::

## Install

The numbers in the screenshots are the step numbers.

1. Open the
   [latest release](https://github.com/AgOpenGPS-Official/AgOpenGPS/releases/latest)
   on GitHub and download the zip file under **Assets**, for example
   AgOpenGPS_6.8.6.zip. You don't need the **Source code** files below it.

   ![The Assets of the release on GitHub: AgOpenGPS_6.8.6.zip, marked for step 1, and below it the two Source code files](./img/github-release-assets.png)

2. Unblock the zip before you extract it: right-click it and choose
   **Properties**. At the bottom of the **General** tab, next to **Security**,
   tick **Unblock** and tap **OK**. If there's no **Unblock**, you can go on.

   ![The Properties of the downloaded zip, with the Unblock checkbox next to the Security note marked for step 2](./img/windows-zip-unblock.png)

   :::note[Why unblock?]
   Windows marks files downloaded from the internet and passes the mark on to
   every file you extract from the zip. Without unblocking, Windows stops
   AgOpenGPS at its first start and asks for confirmation every time AgIO or
   the updater starts.
   :::

3. Right-click the zip, choose **Extract All…** and enter a new folder for
   AgOpenGPS, for example `C:\AgOpenGPS`. Don't use Program Files: AgOpenGPS
   and its updater need to write to their folder.

4. Open the folder and double-click **AgOpenGPS.exe**. The folder holds many
   files; sort it by **Type** to get the programs, such as AgIO.exe and the
   updater, to the top. If Windows hides file extensions, the file is called
   AgOpenGPS, with the type Application. You can pin AgOpenGPS to the taskbar
   or create a desktop shortcut to it.

   ![The extracted folder sorted by type, with the programs at the top and AgOpenGPS.exe marked for step 4](./img/windows-extracted-folder.png)

5. Read the terms and conditions and tap **Agree**. AgOpenGPS shows them every
   time it starts. **Disagree** closes AgOpenGPS.

   ![The Terms and Conditions of AgOpenGPS 6.8.6, with Agree marked for step 5](./img/agopengps-terms.png)

6. On the first start, AgOpenGPS has no vehicle or tool profile yet and shows
   **No profiles found**. Confirm the message, then tap **Cancel** in the
   **Vehicle / Tool** dialog: AgOpenGPS creates the profiles DefaultVehicle
   and DefaultTool. You enter your tractor and implement later, in the
   [configuration](/software/agopengps-orientation/configuration/).

   ![The Vehicle / Tool dialog on the first start, with no vehicle or tool profile yet and Cancel marked for step 6](./img/agopengps-vehicle-tool-first-start.png)

7. If AgIO hasn't started by itself, tap the **AgIO** button on the left of
   the [main screen](/software/agopengps-orientation/#main-screen).

   ![The AgOpenGPS main screen with the simulator on and the profiles DefaultVehicle and DefaultTool, with the AgIO button at the bottom left marked for step 7](./img/agopengps-start-agio.png)

8. If AgIO shows **No Profile Open**, confirm it; AgIO then opens
   **AgIO: Manage Profiles**. Enter a name under **New:**, for example the name
   of your tractor, and tap the save button next to it. AgIO restarts with your
   new profile.

   ![AgIO: Manage Profiles, with the New field and the save button next to it marked for step 8](./img/agio-manage-profiles.png)

:::note[Keep AgIO running]
AgOpenGPS gets its position and talks to your boards only through AgIO. If you
close AgIO, AgOpenGPS gets no position and can't steer or switch sections.
Only the simulator works without AgIO.
:::

From now on, starting AgOpenGPS also starts AgIO. You can switch that off with
**Auto Start AgIO** under **Display** in the
[configuration](/software/agopengps-orientation/configuration/#display). AgIO
has a button that starts AgOpenGPS, or brings it to the front if it's already
running.

## Try it with the simulator

The simulator is on when you first start AgOpenGPS: a virtual tractor starts
in Alberta, Canada, and you drive it with the controls at the bottom of the
main screen. You don't need any hardware or AgIO for this. See the
[AgOpenGPS orientation](/software/agopengps-orientation/) to find your way
around, and **Enter Sim Coords** in the
[main menu](/software/agopengps-orientation/#main-menu) to move the start
position to your own area.

When you connect real hardware, you don't have to switch the simulator off:
AgOpenGPS switches it off as soon as AgIO delivers a position, and keeps it off
until AgOpenGPS restarts. While position data arrives, you can't switch the
simulator on.

## Check that it works

- AgOpenGPS shows the main screen with the simulated tractor.
- AgIO shows its main window, with your profile name in the title bar.
- After you close both and start AgOpenGPS again, AgIO starts as well.

Next, connect AgIO to your hardware: see
[Ethernet setup](/software/setup/ethernet/). Your fields, profiles and settings
are kept outside the program folder; see
[Back up your data](/software/setup/backup/) for where they are.

## If it doesn't work

- **Windows protected your PC** when you start AgOpenGPS, or **Open File -
  Security Warning** when AgIO or the updater starts: the zip wasn't unblocked
  before extracting. AgOpenGPS isn't signed with a certificate, so Windows
  doesn't know its publisher. Close AgOpenGPS and AgIO, delete the extracted
  folder, unblock the zip and extract it again (steps 2 and 3). Your data
  isn't in that folder. You could also tap **More info** and **Run anyway**,
  but then Windows keeps asking for AgIO and the updater.

  ![Windows protected your PC: Microsoft Defender SmartScreen prevented AgOpenGPS.exe from an unknown publisher from starting, with the buttons Run anyway and Don't run](./img/windows-smartscreen.png)

- **AgOpenGPS crashes at start, or shows Can't Find AgIO:** AgOpenGPS needs
  all the files from the zip next to it. Windows lets you start a program from
  inside a zip without extracting it, but then the other files are missing.
  Extract the complete zip into one folder (step 3) and start AgOpenGPS from
  there.
- **AgOpenGPS is Already Running:** AgOpenGPS can only run once. Look for it on
  the taskbar.
- **This app can't run on your PC:** AgOpenGPS needs 64-bit Windows. Check
  **System type** under Settings → System → About; some older tablets have
  32-bit Windows. On those, current versions of AgOpenGPS don't run; see
  [Windows tablet](/hardware/other-components/tablet/) for choosing another
  one.
- **AgOpenGPS doesn't start on an old Windows 10:** update Windows. AgOpenGPS
  needs .NET Framework 4.8, which is part of Windows 10 from version 1903.
