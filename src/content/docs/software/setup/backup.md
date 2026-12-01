---
title: 'Back up your data'
description: 'Back up your fields, profiles and settings, and know where AgOpenGPS and AgIO keep them.'
sidebar:
  order: 3
---

_Checked against AgOpenGPS and AgIO 6.8.6._

AgOpenGPS and AgIO keep your fields, profiles and settings outside the program
folder, in a folder called AgOpenGPS (see [below](#where-your-data-is)). To
back them up, close AgOpenGPS and AgIO and copy that folder to a USB stick or
another computer. Do this before a big update, and from time to time anyway:
it's the only copy of your fields.

## Where your data is

AgOpenGPS and AgIO keep everything you create in one folder. By default, that's
the AgOpenGPS folder in **Documents**, which you find on the left in File
Explorer. If you chose another folder with **Directories** (see
[below](#move-your-data-to-another-folder)), it's the AgOpenGPS folder inside
that one. It holds these folders:

| Folder          | Contents                                                             |
| --------------- | -------------------------------------------------------------------- |
| Fields          | Your fields, with boundaries, guidance lines and coverage            |
| VehicleProfiles | Vehicle profiles (dimensions, antenna, steering settings)            |
| ToolProfiles    | Tool profiles (width, sections, hitch)                               |
| Environment     | Settings that don't belong to a vehicle or tool, such as the display |
| AgIO            | AgIO profiles, with the connection and RTK settings                  |
| Logs            | Event logs of AgOpenGPS and AgIO, useful when you ask for help       |

:::note[Not in this folder]
The location of this folder, the names of your current profiles and the
language are stored in the Windows registry, under
`HKEY_CURRENT_USER\SOFTWARE\AgOpenGPS`.
:::

## Move your data to another folder

You can make AgOpenGPS and AgIO use another folder, for example on a second
drive. AgOpenGPS doesn't copy your data there; you do that yourself. The
numbers in the screenshot are the step numbers.

1. Close the field, if one is open.
2. In the [settings menu](/software/agopengps-orientation/#settings-menu), tap
   **Directories**. At the top, it shows the folder chosen so far; Default
   means Documents. To only check, tap **Cancel**.
3. Choose the new folder and tap **OK**. Confirm the message; AgOpenGPS closes.

   ![The Browse For Folder dialog of Directories, with Currently: Default marked for step 2 and OK marked for step 3](./img/agopengps-directories.png)

4. Close AgIO.
5. Copy the AgOpenGPS folder from its old place into the new folder.
6. Start AgOpenGPS. AgOpenGPS and AgIO now use the AgOpenGPS folder inside the
   new folder.
