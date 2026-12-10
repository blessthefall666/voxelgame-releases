# VoxelGame releases

Builds of VoxelGame for Windows, made automatically from every update.

## Getting the game

1. Open **[Releases](../../releases/latest)** and download **VoxelGameLauncher.exe**.
2. Put it in a folder of its own and run it. It shows the news, installs the game and keeps it up to date.
   After that, just run the launcher each time you play.

Prefer no launcher? Download **VoxelGame-windows.zip** from the same release, unzip it and run
`VoxelGame.exe`. You'll have to download new versions yourself.

## "Windows protected your PC"

The launcher and the game aren't signed with a paid code-signing certificate, so the first time you
run them Windows SmartScreen may show a blue **"Windows protected your PC"** box. To run it anyway:

1. Click **More info**.
2. Click **Run anyway**.

Windows remembers that choice for that file. Some antivirus programs are wary of new, unsigned
programs too; if yours quarantines the launcher, you can restore it and allow it there. Only do this
for files downloaded from this page.

## Test builds

Every update is published here first as a **test build** (marked *Pre-release*). Once one has been
tried and found good, it is promoted to a full release, which is what the launcher installs by default.
To get test builds as soon as they're out, tick **Test builds** in the launcher's News bar. Untick it
to go back to full releases at the next update.

## Where things are kept

- The launcher keeps the game in `%APPDATA%\VoxelGame Launcher\game`.
- Your worlds and settings are in `%APPDATA%\Godot\app_userdata\VoxelGame`. Updating, or deleting
  the launcher's game folder, never touches them.
