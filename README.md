# Dream Squad Editor v2 (Cricket X 26)

Android app for editing the Cricket X 26 squad files. Version 2 adds a Files screen with a
library of 348 team squads, a loading screen, a new app icon, a dark developer-style interface,
and support for Android 7.0 to Android 15.

No third-party libraries. Plain Java and XML, so it builds with the standard Android SDK and in AIDE.

## What's new in v2.2

- **Developer mode only:** **+ Add player** on a squad screen. Name the player, then choose an
  existing player to copy the attributes from. The new player gets the next free UID and opens
  for editing.
- **Developer mode only:** delete a player by long-pressing them on the squad screen, or with
  **Delete player** on the player screen. A squad must keep at least one player. Use Reset to
  original on the Files screen to get deleted players back.
- Version 2.2 (versionCode 4).

## What's new in v2.1

- **Settings screen** (gear icon on Files). Contains:
  - **Appearance**: System, Light or Dark. Dark is the default.
  - **Developer mode**: off by default, turned on with a confirmation.
  - **Dream Mods on YouTube**: opens https://www.youtube.com/@dreammods99
  - **About**: version and supported Android versions.
- **Developer mode off**: the player screen shows the everyday fields only (Name, Role, Jersey
  number, Bowling action, Wicketkeeper, Bowling type, Batsman type).
- **Developer mode on**: every field is editable. The Add squads menu also gets two options:
  copy a file into internal storage, and load a file from internal storage. A DEV badge shows on Files.
- **Make a copy** (long-press a squad): creates a new squad in Files from an existing one. Edits made
  so far are carried over, and Reset to original still returns to the source file.
- **Beginner start card** on Files, with four steps. Tap "Got it" to hide it.
- Version 2.1 (versionCode 3). Still supports Android 7.0 to Android 15 (minSdk 24, targetSdk 35).
