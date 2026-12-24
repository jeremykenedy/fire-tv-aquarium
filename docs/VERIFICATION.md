# Device verification

Aquarium 4K 1.4.0, verified December 24, 2026.

## Release identity

The tested signed APK uses version code 11 and package
`com.jeremykenedy.firetv.aquarium`.

- Release APK SHA-256: `e47f8fb4d5922cfa4d44bfd412a106e523cdb8bb4324bbf4d4e534057cd64674`.
- Signing certificate SHA-256: `719244d625fa38f30d48e1a14aedfe18ce2d97183743046cceeb2ee04555859a`.
- Stable package, certificate and all 16 stored preferences survive in-place upgrades.
- No requested Android permissions, network access or third-party runtime libraries.

## Physical Fire TV

We upgraded Fire OS 7 from 1.3.6 and Fire OS 8 from an earlier signed 1.4.0 build.
Both installed APK hashes matched the release. The Fire OS 8 upgrade preserved
all 16 saved choices. Preview, Menu and Back left the aquarium settings, selected
screensaver and idle timers unchanged on both TVs.

| System | App surface | Presented frames sampled | FPS | Median interval |
| --- | --- | ---: | ---: | ---: |
| Fire OS 7 | 1920x1080 | 126 | 30.12 | 33.333 ms |
| Fire OS 8 | 1920x1080 | 126 | 30.12 | 33.335 ms |

These are SurfaceFlinger presentation timestamps during preview. The samples
describe the saved profiles on those TVs. They do not cover every combination
of fish, background and visitor settings. Automatic idle activation on Fire OS
was not tested in this release pass.

## Swimming

The renderer uses an orthographic camera. Fish can pass close together on
screen even when they are far apart in depth. Swimmers now anticipate their
projected positions as well as their distance in the tank. The clearance
decreases as the tank fills so the group still has room to move.

The regression test samples eight seeded 16-fish runs once per second for two
minutes. It counts pairs whose centers are less than 1.5 tank units apart
horizontally and one unit vertically. The previous motion exceeded an average
of one such pair per sample. The release stays below that average. Brief
crossings remain possible.

## Native gallery and settings

On the Google TV 14 emulator, a signed in-place update retained the 16 saved
options. All six appearances and both footage modes were [captured](GALLERY.md)
at 1920 by 1080. The display, appearance and marine material instrumentation
checks passed. They cover remote navigation, lighting, opaque bodies,
transparent fins and feeding contact. The capture run restored the original
aquarium options. After the idle timeout, the emulator started the installed
AquariumDreamService with preview disabled. A remote key returned to the
previous screen.

A second Google TV 14 emulator with a 3840x2160 display also reported a
1920x1080 app window. The signed app logged a 1920x1080 surface and its
screen capture had those dimensions.

## Source checks

- Host swimming/settings suite: 1,524,931 checks passed.
- Python installer and tooling tests passed.
- Java coverage: 1,448 lines and 752 branches, zero missed.
- Python coverage: 211 statements and 100 branches, zero missed.
- Style, documentation, Android build, APK policy and signing checks passed.
- Native sunlight comparison covers multiple timestamps, lighting and ray settings.
- The specialized opaque background matched the original GPU pixels in 108 cases.
- Native body and fin tests distinguish opaque body surfaces from transparent fin membranes.

Coverage does not establish physical visual quality or automatic idle behavior.
CI builds use temporary signing keys; the public upgrade uses the tested stable
certificate above.

## Platform limits

Android API 23 and OpenGL ES 2.0 remain the minimum. Android TV API 31 emulator
checks from earlier releases are historical; the final 1.4.0 APK was not retested
on that platform. Physical Android TV and Google TV models still need their own
validation. Native 3840x2160 window and display composition remain unverified.
A panel mode or oversized render buffer alone does not prove that capability.

Previous release results remain in their tagged source history. In particular,
[1.3.6 verification](https://github.com/jeremykenedy/fire-tv-aquarium/blob/v1.3.6/docs/VERIFICATION.md)
also recorded a physical 1920x1080 surface. Earlier claims based on a 3840x2160
buffer should not be read as fresh confirmation of end-to-end native 4K output.
