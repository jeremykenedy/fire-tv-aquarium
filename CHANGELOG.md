# Changelog

## 1.4.0 - 2026-12-24

- Fish anticipate crossings at different depths and adjust their course to spend less time hiding one another. Dense groups retain closer spacing.
- Replace flat fish cards with six distinct textured fish meshes and natural or painted skins across all six looks.
- Give sharks, humpbacks and dolphins real volume, larger species-appropriate proportions, and measured mouth positions.
- Replace synchronized swimming rails with independent wandering, depth changes, gradual turns, pauses and loose schooling.
- Add non-graphic pursuit, escape, feeding contact and gradual offscreen population replenishment.
- Use illustrated scenery and painted fish for the Cartoon look while retaining all five backgrounds and existing controls.
- Preserve actual-window sizing instead of forcing an unused supported 4K mode; measured all six maximum-load looks at about 30 FPS on the tested 1080p Fire TV composition.
- Add an atomic typed settings interface that exports and restores all 16 stored choices, including latent Random values.
- Retain the original offline Day and Night footage and hardware-decoder fallback.
- Preserve the Android package, signing certificate and saved options for in-place upgrades from 1.3.x.
- No breaking settings changes, new runtime dependencies, permissions, commands or flags.

## 1.3.6 - 2026-10-10

- Let Android size the animated OpenGL surface to the app view instead of forcing a 4K buffer that blacked out on Fire TV.
- Keep the aquarium animation running at the TV's native output through platform composition.
- No breaking changes, major feature changes, new commands, or new flags.
- Upgrade in place from 1.3.5 with the same package and signing key; saved preferences and screensaver state are preserved.

## 1.3.5 - 2026-10-09

- Stop forcing a preferred display mode when Fire TV starts the screensaver preview.
- Keep the platform-selected display mode for both the idle screensaver and UI preview.
- Keep Fire TV UI's protected screensaver preference in sync during install and restore.

## 1.3.4 - 2026-10-09

- Keep the physical display awake during full-screen aquarium preview.
- Release the display wake lock when returning to settings or leaving the activity.

## 1.3.3 - 2026-10-09

- Keep aquarium rendering stopped and hidden while settings are open; start it
  only when Preview is selected.
- Keep settings in the TV's normal display mode instead of requesting immersive
  fullscreen 4K output.
- Use the aquarium's dark background while the settings Activity initializes.
- No breaking changes, major feature changes, new commands, or new flags.
- Upgrade in place from 1.3.2 with the same package and signing key; saved
  preferences and screensaver backups are preserved.

## 1.3.2 - 2026-10-09

- Keep one resolved set of Random options for the complete screensaver session.
- Prevent a second renderer configuration during dream startup, avoiding a
  renderer switch while the TV is opening the aquarium.
- No breaking changes, major feature changes, new commands, or new flags.
- Upgrade in place from 1.3.1 with the same package and signing key; saved
  preferences and screensaver backups are preserved.

## 1.3.1 - 2026-10-08

- Add explicit cleartext blocking and system-only certificate trust to the APK.
- Harden installer device validation, remote-shell quoting, and APK verification.
- Preserve rendering behavior while simplifying environment drawing and safely
  publishing settings snapshots to the renderers.
- Enforce 100% Java and Python line and branch coverage across application source.
- Complete applicable quality checks, documentation, and release badges.
- Omit paid-plan features and skip Scrutinizer while repository import is unavailable.
- No breaking changes, major feature changes, or new commands or flags.
- Upgrade in place from earlier releases with the same package and signing key;
  saved preferences and screensaver backups are preserved.

## 1.3.0 - 2026-10-08

- Support Fire TV, Android TV, and Google TV with one offline APK.
- Target Android SDK 36 while retaining Android API 23 compatibility.
- Use physical display resolution and a local 1080p video fallback where needed.
- Add Random to every aquarium setting, resolved once per showing.
- Add Random version with switches to include or exclude each look and footage.
- Keep fixed choices, saved Random preferences, and existing settings during upgrades.
- Add --state-file for independent screensaver restore backups on multiple TVs.
- Preserve the application package and signing key; no breaking setting changes.
- Upgrade by installing the signed APK with adb install -r or install.py.

## 1.2.0

- Preserve the first installed aquarium video as Original 4K footage.
- Add saved Day / Night brightness for every animated look and original footage.
- Add Follow and Star badges and explicit tracking-free wording to both banners.

- Add six selectable aquarium appearances with Realistic as the default.
- Add realistic, cinematic, and classic drawn fish, sea life, and five matching
  underwater backgrounds for each artwork family.
- Retain the original Cartoon appearance and all independent aquarium controls.
- Animate transparent fish artwork with tail, fin, and tentacle movement.
- Save appearance preferences and retain older settings during upgrades.
- Add appearance screenshots and native Fire TV verification.

## 1.1.0 - 2026-10-08

- Add the original native 4K animated aquarium and remote-operated settings.
- Add five environments, population presets, exact count, six fish species,
  coordinated schools, seven optional sea-life groups, sunlight shimmer,
  bubbles, lighting, size, speed, and clock options.
- Retain the bundled real 4K aquarium footage mode.
- Save preferences across app restarts and upgrades.
- Move the app into its own repository with installation and restore tools,
  documentation, light/dark banners, automated checks, and MIT software license.

## 1.0.0 - 2026-10-08

- Create and device-test the offline 4K video screensaver prototype.
- Add signed builds, checksum verification, and reversible screensaver selection.
