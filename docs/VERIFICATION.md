# Verification notes

## Unity edition — 26 December 2026

The latest source-level .NET regression suite completed successfully before Android
build validation. Verification included 1,323 match-presentation assertions,
24,384 story-specific checks, 33,227 training-facility checks, 247,092 sponsorship
checks, 70 full career lifecycle checks and 11,101 general checks. The catalogue
contains 151 playable countries, 8,822 clubs and 66 firstTrial variants in each language.

The match-speed test covers the nine quarter-step settings from 1× to 3×, the
four-minute active-play half at 1×, stoppages and the official game-minute mapping.
These are source-level results, not Unity Editor compilation or physical Android
performance reports. The APK and gameplay captures need separate device validation.

## Historical Godot edition and standalone editor

## Standalone editor 1.2.26: British English — 2 November 2026

The separate Windows editor now defaults to British English, with English (UK)
and Romanian in independent selectable catalogues. Its six category pages,
project/pack messages, stadium controls and league descriptions have English
display text. All 241 distinct league-format descriptions were manually revised
for football terminology. Conventional English team names are display aliases;
untouched editable name fields retain their original database values.

| Focused check | Assertions | Failures |
| --- | ---: | ---: |
| Localisation, formatted messages, names, persistence, third-language discovery and isolation | 21 | 0 |
| Editor kit schedules, forms, model galleries and previews | 122 | 0 |
| Fonts and editor sections | 33 | 0 |
| All editable package categories, save/export and career application | 23 | 0 |

The catalogue validator checked 31,215 entries per language for locale uniqueness,
placeholders, formatting tags and unresolved import markers, with zero failures.
The count includes proper-name aliases rather than only interface sentences.
The exported application loaded all six editor categories and collected 11,629
text observations with zero functional failures. A residual scan for the Romanian
descriptive words found during QA returned zero matches. English-name search,
language switching and original-value retention were checked.

The final Windows build embeds the original football-and-pencil application icon
at seven sizes from 16 to 256 px. Windows extracted the expected icon from the
installed executable, and the desktop shortcut points to its embedded resource.
The kit capture checks every thumbnail, its 72×72 bound and selection-close
behaviour for clubs and federations, with front/back font previews.

All verification used isolated storage and the Dummy audio driver. The
all-category capture reported two unreleased GL textures at shutdown, after
successful assertions and captures; the kit capture's error output was empty.
This is Windows desktop evidence, without Android/iOS device validation.

Installed/exported SHA-256:
`94dbc37880e91e6b372ff70a892832e30fc7815f5c7c0d56d2a6d154b99f059c`.
The [release](https://github.com/florinhangu/Footballer/releases/tag/no9editor-v1.2.26)
provides the executable and checksum. The wider game's dialogue/prose review
continues separately from this editor release.

Source: [editor audit](https://github.com/florinhangu/no9dayone/blob/2f93ecd04be196ffd289210279fe29b0a7306503/docs/audits/editor-english-2026-11-01.md).

## Standalone editor 1.2.25: thumbnail popups, colors and typography

The exported standalone editor now uses a model button that opens only its garment category, followed by selection and popup close. Model thumbnails are unnamed, no larger than 72×72, sorted numerically and exclude UV guides. They use the current club-kit colors for each piece, refresh when those colors change and keep other garment choices independent. The back preview uses the independently selected name and number fonts.

Focused checks passed: **122** editor scheduling/form/gallery/preview checks, **62** independent KitPreview choice checks and **33** font/section checks. The actual exported 1.2.25 executable was captured with audio driver Dummy, checking every thumbnail, tile dimensions and popup selection/close for clubs and federations. Its error output was empty. The installed single executable matches the tested export by SHA-256. Older test results below retain their original scopes. [Current source audit](https://github.com/florinhangu/no9dayone/blob/fa41dedaf2bde9fd19ec510f15496ab751a9fe99/docs/audits/editor-kit-gallery-colors-2026-11-01.md).


## Kit and standalone editor update — 1 November 2026

Source snapshot: [`01d3dc3da5c6`](https://github.com/florinhangu/no9dayone/commit/01d3dc3da5c6dfc63580d97309b0c22c12b41376). [Detailed audit](https://github.com/florinhangu/no9dayone/blob/01d3dc3da5c6dfc63580d97309b0c22c12b41376/docs/audits/editor-season-kits-2026-11-01.md), [texture/UV parity report](https://github.com/florinhangu/no9dayone/blob/01d3dc3da5c6dfc63580d97309b0c22c12b41376/docs/audits/editor-kit-parity-2026-11-01.json).

This update was checked locally in Windows Godot 4.7.2 Compatibility. It covers the current OCTO match character, shared seasonal 2D/3D kit selection and the **separate No9Editor 1.2.23 executable**. New captures were taken from the actual friendly renderer and from the exported standalone editor pack. The editor's installed executable matches the tested export by SHA-256. Tests use isolated career/editor storage; audio is disabled for verification.

| Current check | Checks | Failures |
| --- | ---: | ---: |
| Editor kit scheduling, save/reload, package rollover and club/federation forms | 68 | 0 |
| Existing team/stadium kit form | 22 | 0 |
| Portable editor data packages | 23 | 0 |
| Seasonal 3D kit integration | 739 | 0 |
| 2D shirt preview | 82 | 0 |
| PNG shorts/socks discovery and mapping | 101 | 0 |
| Offline career creation, saves and season rollover | 136 | 0 |
| Official 3D career integration, controlled fast completion | 46 | 0 |
| Phone settings and navigation | 22 | 0 |
| Match presentation fixes | 25 | 0 |
| Stadium defaults | 177 | 0 |
| OCTO appearance | 56 | 0 |
| Independent KitPreview garment choices | 62 | 0 |
| Exact shirt models and real sleeve variants | 289 | 0 |
| Match presentation scene | 44 | 0 |
| Rendered season-five friendly, Chelsea / Pacífico FC | 139 | 0 |

The friendly checks the selected PNG and primary color on all three garments for all 22 actors, plus the corresponding 2D shirt images. The official fast test uses a controlled final whistle and verifies result persistence; it does not stand for a continuously played full match. The friendly's shutdown reported two unreleased GL textures after the assertions and captures completed.

All **145 loaded kit PNGs** matched between the source project and exported editor, including UV guide files. SS/LS garment vertices, indices and UV coordinates also matched. This comparison is of the garment asset data, not a claim that every skin, hair or interface pixel in two complete screenshots is identical. Team selectors exclude the guides.

No APK was built or published and no Android/iOS device was tested in this update. The older sections below retain their original dates and verification scope.

Original verification: 13 October 2026; supplementary source review: **28 October 2026**. Historical source baseline: f7e6b4bcc785e967677dd2d4d3a15ebc0e5fc0d5. The earlier presentation review used b52aeca28f3a7ac83cf2ed1a32a8393217d53d18.

The original presentation used a read-only source/history review. On 13 October, the sprint implementation was validated in focused desktop runs with Godot 4.7.2 and isolated test storage. The HUD was rendered and visually inspected in an isolated test project, without running the complete game. No APK was built or tested on an Android device. Earlier simulation/performance results remain historical documentation, separate from the new focused checks.

## New official 3D evidence · source commit 1b6d67459ae5

The newer game-source documentation reports game version **0.A1.19** (27 October). Its official 3D career fixture uses the shared AuthorityEngine and saves results, ratings and minutes; 2D remains the default and trials use 2D. The portrait HUD update covers 9:16 alignment, overlays and the official (nine) vs friendly (fifteen) reserve limits.

- [Career integration audit](https://github.com/florinhangu/no9dayone/blob/1b6d67459ae5bcaf5bb0f587e9131839c0a642cb/docs/audits/career-3d-integration-2026-10-27.md): two-half official match and isolated navigation, persistence and regression checks.
- [Portrait and reserve audit](https://github.com/florinhangu/no9dayone/blob/1b6d67459ae5bcaf5bb0f587e9131839c0a642cb/docs/audits/game-portrait-reserves-2026-10-27.md): 439 focused checks, zero failures across the described scopes.
- [Official 3D match audit](https://github.com/florinhangu/no9dayone/blob/1b6d67459ae5bcaf5bb0f587e9131839c0a642cb/docs/audits/official-3d-match-2026-10-27.md): separate engine, scene and rendering tests.
- [Solv3 authored actions](https://github.com/florinhangu/no9dayone/blob/1b6d67459ae5bcaf5bb0f587e9131839c0a642cb/docs/audits/solv3-actions-2026-10-27.md): 130 clips in the combined library, source-backed animations, contacts and goalkeeper/referree behavior.
- [No9Editor documentation](https://github.com/florinhangu/no9dayone/blob/1b6d67459ae5bcaf5bb0f587e9131839c0a642cb/docs/no9editor.md): independent editor, stadiums, sponsorship, packages and compatibility rules.

The public Footballer README uses eleven new media files sourced directly from the same commit. They were checked in the repository and representative images were visually inspected, but **the current review did not personally run a local Godot copy or test Android/iOS devices**. Source-reported automated checks are not independent reproduction of those tests. A desktop 720/1080 portrait window is not proof of native 3D render resolution or mobile FPS.

## Sprint update — executed desktop checks

| Test | Checks | Failures |
| --- | ---: | ---: |
| player_sprint_regression | 39 | 0 |
| player_sprint_input_regression | 9 | 0 |
| football_gestures_regression | 13 | 0 |
| match_integrity_regression | 129 | 0 |
| Total | 190 | 0 |

The checks cover gesture recognition, immediate first-tap movement, possession-only sprint, off-ball AI, opponent-tap tackling, canceled/multiple pointers, resource exhaustion/recovery, speed/acceleration/stamina effects, pause and stationary-possession freeze, real-second rates at 1.75× and 2.75× tempo, exact HUD values, narrow-screen layout and the sprint gear in the 3D history buffer. These checks do not constitute a full native 3D scene run or Android acceptance test.

The source audit inventoried all 10,739 tracked files in the pre-sprint baseline, inspected 485 GDScript files and checked external references in 152 text scenes. Binary assets were inventoried rather than individually rendered. The audit identified local sky/water/ground resources excluded from Git; full native 3D verification requires the complete local asset installation.

The HUD was rendered in an isolated desktop test harness. That capture is excluded from the public presentation because it does not show the complete game's actual layout. The sprint update has not been verified in a played match in the complete game.

## Evidence and scope

| Existing source document | What it records |
| --- | --- |
| docs/model25d/player-showcase/demo-match.md | 10–11 October desktop simulations, native animation checks and explicit historical failures |
| docs/model25d/basic-stadium.md | Shared-authority integration, referee/substitution/loading checks and desktop rendering measurements |
| docs/model25d/official-3d-match-adapter.md | Authoritative fixture interface, presentation responsibilities and remaining career integration work |
| project.godot / export_presets.cfg | Compatibility renderer, portrait Android target and conflicting application/export version strings |

These paths identify documents in the development source; they are not public download links.

The current source uses Humanizer-based actors. Historical Lunin/exported-male GLBs, their old character controller and the old model3d/football_motion smoke scripts are absent from the reviewed tree. Their old screenshots and test results do not establish current model quality.

## Earlier reported results

- 10 October autonomous demo: 90 seconds, 31 passes, 15 shots, eight ground goalkeeper distributions, score 1–1.
- 11 October official-AI demo: 90 seconds, 11 passes, seven crosses, four shots, 14 headers, 12 received passes, seven goalkeeper distributions, score 1–0.
- Native library comparison: 7,685 checks, zero failures.
- Focused shared-authority/presentation integration: 684 checks, zero failures.
- Wider tactical suite: 25 failures in 58 checks.
- Wider world-state suite: two failures in 58 checks.
- Earlier documentation also records goal-kick suite failures, 192/288, against its corresponding baseline.

Different test suites and snapshots cannot be added into one universal pass rate. Controlled scenarios deliberately exercise rare actions; one autonomous match is not statistical evidence of balance.

## Performance limits

A documented Godot 4.7.2 Compatibility run on GTX 1050, 696 × 900, 22 players plus native referee and 1.75× tempo measured 33.553 ms median and 65.757 ms p95. A later run concurrent with GPU loading measured 49.176 ms median and 68.904 ms p95. Loading documentation reports a longest frame around 883 ms.

These are source-reported measurements, not fresh benchmarks. They do not prove Android frame rate or a continuously smooth loading animation.

## Smallest next verification plan

1. Keep the current source baseline fixed. Verify walk → run → idle transitions and soles on the pitch, including the live actor and baked showcase.
2. Run the existing gait-floor, animation-form, Humanizer geometry/render and jersey-print checks. Confirm left/right limbs, skin bindings, body/clothes masking and both boots visually.
3. Run the authoritative-match and loading-render checks. Inspect walk-in, line-up, half-time, second-half entry, substitution and both cameras.
4. Test one Android device with the actual release APK; record device, renderer, frame times, loading and save compatibility.
5. Reconcile version metadata and publish only the APK that passed those checks.

The transition change introduced by commit 8fada4279e660b2c8dd5dfac5a7dc9f0994c3418 remains in the reviewed player controller after the camera restoration. This is a candidate for focused verification, not a confirmed runtime defect.

The old boot-replacement report preserved length but increased width by about 6.1% and height by about 10.5%; the corresponding old asset is no longer current. Restoring it globally would reintroduce obsolete rig assumptions.

The sprint implementation is in the private game source. This public repository contains the presentation, documentation and screenshots.

## Public presentation boundaries

The working career features are presented as available. Native 3D test pages, players, facilities and stadium demonstrations are presented as future development. Match input is exclusively tap and swipe, with rapid double-tap sprint only in possession. Off-ball positioning stays under AI and opponent taps request a tackle; physical controls and action buttons belong only to developer test pages.
