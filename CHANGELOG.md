
## [Unreleased]

### Added
- Hardware-accelerated fan-out transcode engine (`ng-s4-transcode.sh`) with per-platform profiles, NVENC/V4L2 M2M/software auto-detection, HDR passthrough and HDR to SDR tone mapping.
- Capability and configuration checker (`ng-s4-doctor.sh`) for verifying each host.
- LAN publish/play control, HLS preview and a health endpoint in the ingest configuration.

### Changed
- Rewrite `nginx.conf` around a single ingest application that triggers the transcoder; port, LAN range and HLS path are rendered from `master.env` at setup.
- Restructure `master.env` into core settings plus per-target HDR/SDR restream profiles.
- `setup-restream.sh` now installs the engine, renders the config, detects encode hardware and validates nginx before starting.
- `generate-stunnel-cert.sh` requires root and uses temporary files for key material.
- `stream-gphoto2-webcam.sh` selects the best hardware encoder and targets the ingest app.
- Make log directories host agnostic (`/var/log/ng-s4`).

### Fixed
- Invalid `//` comments in `nginx.conf` that prevented nginx from parsing the configuration.

## [0.1.0] - 2026-12-14 (re-release)

### Added
- cap target bitrates at the global MAX_VIDEO_BITRATE
- add global MAX_VIDEO_BITRATE cap and default fps to passthrough
- probe source to keep native res/fps and never upscale
- analyse and confirm before freeing held stunnel ports
- add host end-to-end encode test
- add keyless local test profile
- add local HLS sink and honour explicit NG_S4_MASTER_ENV
- add stunnel HLS path test with Host header assertion
- add commented YouTube HLS and Twitch RTMPS entries
- add optional YT_STUNNEL_PORT and Twitch stunnel note
- add stunnel path for HLS ingest with Host header
- add HLS PUT output path for YouTube HDR ingest
- add test suite covering RTMP, HLS, HDR/SDR and video probe
- add HTTPS and RTMP protocol availability checks
- select hardware encoder and target ingest app
- require root and use temporary key material
- remove installed engine and use host-agnostic logs
- install engine, render config and detect encode hardware
- add encode capability and configuration checker
- add cross-platform hardware-accelerated transcode engine
- align RTMPS tunnel ports with transcode profiles
- rewrite ingest and HLS config, fix invalid // comments
- restructure config with per-platform HDR/SDR restream profiles

### Fixed
- apply ShellCheck, shfmt and CodeQL remediation
- use per-user temp paths to avoid root-owned leftovers
- show profile and require a valid non-empty playlist
- fall back to a writable log dir and write local HLS atomically
- assert specific tokens so the token comment does not false-fail
- append missing PATH dirs so caller PATH wins
- correct stunnel assertion and add local sink test
- free stunnel accept ports before start
- remove YouTube entry, stunnel is now Kick-only
- switch YouTube to HLS ingest, rename TRANSPORT to INGEST
- set a sane PATH for daemon-invoked runs

### Changed
- chore(dc-init): load workflows,actions,docs
- chore(workflows): update source-resolved action dependencies
- chore: fix SPDX-License-Identifier and README hrefs and badge
- chore: humanise hard-wrapped comments and prose
- chore(dc-init): update workflows,actions,docs
- chore: convert American spellings to British English
- test(run-tests): verify global bitrate cap applies to YouTube but not Twitch
- test(run-tests): assert downscale-only scale for capped targets
- docs(README): document keyless testing and stunnel robustness
- docs(README): correct YouTube HLS ingest, remove SRT note, fix architecture diagram
- chore(dc-init): update workflows,actions
- chore(env): update LAN CIDR
- docs(CHANGELOG): record restream transcode engine refactor
- docs(README): document transcode profiles and cross-platform setup
- chore(dc-init): load workflows,actions
- chore(dc-init): recover interrupted update
- chore(dc-init): update workflows and actions
- chore: replace text across repository
- dc-init update
- gc-init
- Replace Unlicense with GNU General Public License
- Add contribution guidelines to CONTRIBUTING.md
- Add LICENSE file for public domain dedication

## [0.1.0] - 2026-04-06 (re-release)

### Changed
- Merge pull request #4 from XAOSTECH/anglicise/20260401-033418
- chore: convert American spellings to British English
- chore: update git tree visualisation
- chore(dc-init): load workflows,actions
- chore(dc-init): recover interrupted update
- chore: update CHANGELOG for v0.1.0 (re-release)
- chore(dc-init): update workflows and actions
- Merge pull request #3 from XAOSTECH/anglicise/20260301-031812
- chore: convert American spellings to British English
- Merge pull request #2 from XAOSTECH:replace/20260228-164051

chore: Replace text - automated update
- chore: replace text across repository
- dc-init update
- gc-init
- Replace Unlicense with GNU General Public Licence
- Add contribution guidelines to CONTRIBUTING.md
- Add LICENSE file for public domain dedication

## [0.1.0] - 2026-03-09 (re-release)

### Changed
- chore(dc-init): update workflows and actions
- Merge pull request #3 from XAOSTECH/anglicise/20260301-031812
- chore: convert American spellings to British English
- Merge pull request #2 from XAOSTECH:replace/20260228-164051

chore: Replace text - automated update
- chore: replace text across repository
- dc-init update
- gc-init
- Replace Unlicense with GNU General Public Licence
- Add contribution guidelines to CONTRIBUTING.md
- Add LICENSE file for public domain dedication

