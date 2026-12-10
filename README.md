# Colossus Recomp(AKA SOTC Handheld Edition) — Android

<p align="center"><img src="assets/colossus-wander-agro-icon.png" alt="Wander and Agro silhouette app icon" width="180"></p>

An unofficial Android port of **Shadow of the Colossus**, with USA and PAL support, customizable controls, touch controls, local trophies, and optional USA and PAL HD textures.

> This project is not affiliated with or endorsed by Sony or Team Ico. You must supply your own supported PS2 game dump. No game ISO is included.

## Download

Download **Colossus-Recomp-V16.2.5.apk** from the [Releases page](https://github.com/GhostScitSMT/Shadow-of-the-Colossus-Android-Port/releases).

## Requirements

- Android 9 or newer.
- A compatible 64-bit ARM Android device.
- Your own supported PS2 game dump:
  - **USA:** SCUS-97472
  - **PAL:** SCES-53326, version 1.00
- Enough free storage for the APK, imported game data, and extracted texture pack.

Development testing has primarily used the AYN Thor. Performance and compatibility vary by device.

## Getting started

1. Install the APK.
2. Open **Colossus Recomp**.
3. Open **Manage game data** and choose **Import USA ISO** or **Import PAL ISO**.
4. Select your matching game dump and wait for import to finish.
5. Select the imported region and press **Play**.

Keep your original dump backed up. Do not delete it while an import is running or incomplete.

## Features

### USA and PAL support

Separate import paths, game data, cheat lists, and texture-pack sections keep region-specific content separate.

### Controls

- Physical controller support.
- Customizable controller assignments.
- PlayStation and Switch button presentation.
- PS2-style touch controls with adjustable layout.
- Roll shortcut.
- Improved left touch-stick response and reduced effective deadzone.

### Graphics

- Selectable rendering resolution, including 1080p.
- Fixes for missing PAL scenery, colossus eyes, weak-point symbols, and several effects.
- Optional distant-scenery blur for USA gameplay.
- Bundled USA HD texture pack with an on/off switch.
- Optional PAL HD texture pack with a separate importer and on/off switch.
- Custom Wander and Agro silhouette app icon.

**1080p is available, but a stable frame rate is not guaranteed.**

### HD textures

The prepared **USA HD pack is included in the APK** and can be enabled or disabled in the texture settings.

USA and PAL packs use separate import sections and storage. **Both USA and PAL support HD texture replacements.** The USA pack is included in the APK; the optional PAL pack is imported separately.

For PAL SCES-53326, open **Graphics → HD textures → PAL**, choose **Import PAL HD pack ZIP**, then enable **Use PAL HD textures**. The prepared PAL pack contains 2,175 replacements.

Texture changes apply the next time you launch the game. Unmatched textures retain their original appearance.

### Cheats

USA and PAL have separate cheat lists and selections.

PAL currently includes functional **Infinite Health** and **Infinite Grip** cheats. Availability differs between regions.

### Trophies

Local trophy tracking supports USA and PAL, with PlayStation-inspired notifications.

Loading an older save can recover eligible colossus-defeat trophies from existing progress. Trophy tracking remains a preview and needs further full-game testing.


### In-app updates

Open **Updates** in the launcher to check this repository’s latest stable release and read its release notes.

For newer releases, the updater can download the complete APK and open Android’s installation confirmation. It checks the APK’s package, build number, and signing key before offering installation.

Android may require you to enable **Allow from this source**. The complete update flow still needs testing with a newer published release.

## Updating from an older version

**Back up your saves first. Do not uninstall your existing app.**

1. Open **Save backups → Export backup ZIP**.
2. Save the ZIP somewhere outside the app’s storage.
3. Install the new APK over the existing installation.
4. Launch the app and load your save.

The current public APK is packaged to update the public **0.15.8** installation in place. The separate Lab app is a different installation.

To restore a backup, use **Save backups → Import backup ZIP**. Importing replaces matching save and settings files.

## Known issues

- Frame rates fluctuate at 1080p, especially in demanding scenes.
- Weaker devices need further optimization.
- Mali GPU compatibility remains unverified.
- PAL HD textures have been tested in a limited Thor session; full-game coverage remains unverified.
- Some graphics, effects, and button prompts may still have issues.
- Intermittent whistle/audio glitches remain under investigation.
- Touch controls and mobile usability need further refinement.

If performance is poor, try a lower rendering resolution.

## Reporting problems

Open an [issue](https://github.com/GhostScitSMT/Shadow-of-the-Colossus-Android-Port/issues) and include:

- Device model, Android version, and GPU.
- App version and USA/PAL disc region.
- Rendering resolution and HD texture setting.
- Steps to reproduce the problem.
- A screenshot or short recording, if possible.

Do not upload game ISOs, BIOS files, or other copyrighted game data.

## Credits

- **GhostScitSMT** — Android integration, launcher, controls, and handheld features.
- **Team Ico / Sony Computer Entertainment** — Original game.
- **HenryKun55 and Celosia contributors** — Upstream port and renderer work.
- **ran-j and PS2Recomp contributors** — Recompilation tools and runtime.
- **Sad Origami** — HD texture pack.
- **Txori** — EU-to-USA texture conversion tool.
- **Nomad Colossus and the other contributors named in the included texture-pack credits.**

Original texture-pack credits are preserved. Third-party code and assets remain subject to their respective licenses and permissions.
