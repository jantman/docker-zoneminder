# Feature: Update to ZoneMinder 1.38.6 and current dependencies

You must read, understand, and follow all instructions in `./README.md` when planning and implementing this feature.

## Overview

ZoneMinder 1.38.6 has been released. Update this image from 1.38.4 to 1.38.6, and bring every
other pinned dependency in the image and the repo to its latest version. Verify the result
locally (fresh install and an upgrade from the last released image), open a PR, and soak the
PR build on the real ZoneMinder deployment for a day or two before tagging a release.

1.38.5 is a security release (19 vulnerabilities, including an authenticated RCE and
cross-monitor authorization bypasses); 1.38.6 is 1.38.5 plus a Rocky 8 build fix.

### Changes

Versions looked up 2026-12-13.

| Dependency | Old | New | Notes |
|---|---|---|---|
| ZoneMinder (`ZM_VERSION`) | `1.38.4+trixie1` | `1.38.6+trixie1` | Security release. Depends unchanged except `libdata-entropy-perl` dropped; the polkit/syslog dummy package is still needed. |
| Debian base | 13.6 | 13.8 | Point release |
| zmeventnotificationNg (`ZMES_VERSION`) | v7.0.31 | v7.0.41 | Hook now requires `pyzm[ml]>=2.5.11` and `ruamel.yaml` |
| pyzmNg (`PYZM_VERSION`) | 2.5.3 | 2.5.11 | Must move together with ZMES. `[ml]` extra stays CPU-only; PyMySQL replaces mysql-connector |
| go2rtc (`GO2RTC_VERSION`) | v1.9.14 | v1.10.0 | No config or asset-name changes in the notes |
| imageio | 2.37.4 | 2.38.2 | Needs Python >= 3.11; image has 3.13 |
| newrelic | 13.4.0 | 14.4.0 | 14.0 only drops Python 3.9 |
| actions/checkout | v4 | v7 | Node 24; no inputs used |
| docker/setup-buildx-action | v3 | v4 | Node 24; no inputs used |
| docker/login-action | v3 | v4 | Inputs unchanged |
| docker/build-push-action | v6 | v7 | Inputs used here unchanged |
| softprops/action-gh-release | v2 | v3 | Node 24 only |
| docker-pyzm-serve (demo compose) | v0.1.0 | v0.3.0 | Ships pyzm 2.5.3; no newer gateway release exists |
| MariaDB (demo compose) | 11.8 | 12.3 | Latest LTS. ZM 1.38 on 12.x is undocumented, so Milestone 2 is the evidence |

### Behaviour changes that reach a running deployment

These come with the bumps and are not optional. They are what the soak is for.

- **Inactive and Privacy zones become holes** (ZMES 7.0.41 + pyzm 2.5.11). With
  `import_zm_zones: "yes"`, a detection inside a ZM zone of type Inactive or Privacy is now
  dropped. Before, those zone types were ignored by the hook.
- **`max_size` is no longer applied client-side for gateway models** (pyzm 2.5.9); it became
  a per-model downscale on the gateway. The deployed gateway (`docker-pyzm-serve` v0.3.0)
  still runs pyzm 2.5.3, so a 2.5.11 client talks to a 2.5.3 server. No wire-protocol change
  appears in the notes, but this mix is untested upstream and `max_size` handling across it
  must be checked (frame size sent, detection latency).
- **ZM API permissions tighten** (1.38.5): group membership changes and forcing, cancelling
  or disabling alarms now need edit permission on the monitor; unimplemented controller
  actions return 404. Anything scripted against the API with a view-only user will break.
- **`zmupdate.pl -f` replaces a default or empty `ZM_AUTH_HASH_SECRET`** with a random one,
  and token auth is refused while the secret is the shipped default. Existing API tokens are
  invalidated once if the deployment still had the default.
- **go2rtc no longer points at ZM's RTSP restream when `ZM_MIN_RTSP_PORT` is unset** (1.38.5);
  it uses the camera stream directly.
- **es_rules time windows crossing midnight are fixed** (ZMES 7.0.32, 7.0.38), and
  `daysofweek` now applies to the day the window starts.
- Schema: 1.38.5 adds an index on `Sessions.access` and renames the `onvif` control module to
  `ONVIF`. The entrypoint's existing `zmupdate.pl` call applies it.

### Known unfixed: GHSA-wgcm-2239-xjqc (Filter AutoExecute RCE)

Found 2026-12-13 while planning. **1.38.6 does not fix it.** The advisory
([GHSA-wgcm-2239-xjqc](https://github.com/ZoneMinder/zoneminder/security/advisories/GHSA-wgcm-2239-xjqc),
CVE-2026-72556, critical) lets any user with Events=View run OS commands as the web user, by
submitting a temporary filter with `AutoExecute=1`. The fix first shipped for it never took
effect (`Filter::canEdit()` called a `ZM\User::canEdit()` that did not exist and came back
truthy), so the advisory was updated on 2026-10-08 to "vulnerable <= 1.38.6, patched in
1.38.7". 1.38.7 is not released as of this writing; `release-1.38` is 219 commits past the
1.38.6 tag and zmrepo's newest package is `1.38.6+trixie1`.

1.38.6 is still worth shipping: 1.38.5 fixed the default-`ZM_AUTH_HASH_SECRET` and
low-privilege-token issues that would turn this into an unauthenticated RCE, plus 17 others.
What remains needs a valid login with Events=View. This image does not carry a backport; the
follow-up is a 1.38.7 bump when it is released.

## Implementation Plan

Commit prefix: `Update 1.38.6 - {Milestone}.{Task}`.

### Milestone 1: Version updates

- **1.1** `Dockerfile`: `FROM debian:13.8`; bump the six `ARG`s per the table; extend the
  `ZM_VERSION` comment's version list.
- **1.2** `.github/workflows/build.yml` and `release.yml`: bump the five actions, and
  give `release.yml`'s checkout `fetch-depth: 0`.
- **1.3** `docker-compose-pyzm-serve.yml`: `docker-pyzm-serve` v0.1.0 → v0.3.0. MariaDB 11.8 → 12.3 in both
  compose files.
- **1.4** Example configs, following upstream's own example changes:
  - `objectconfig.EXAMPLE.yml`: drop `max_size: 800` from the dlib face entry (upstream
    removed it in 7.0.39; downscaling shrinks faces below what dlib finds).
  - `zmeventnotification.EXAMPLE.yml`: add the new optional `hook.hook_timeout` key,
    commented, with a note on what a hung hook costs.
- **1.5** Build with buildx. The Dockerfile's build-time smoke test must pass unmodified,
  including the CPU-only assertions.

### Milestone 2: Local verification

- **2.1** Fresh install: `docker-compose up` on empty `db` and `cache`. Check the web UI
  loads, `zmpkg.pl`/`zmdc` daemons are up, ES listens on 9000, go2rtc answers on 1984,
  `zm_detect.py --bareversion` and `zmeventnotification.pl --version` report the new versions.
- **2.2** Upgrade, per the standing rule for this repo: start the **released**
  `1.38.4-jantman3` on a fresh bind mount and database, let it come up, then start the new
  image on the same mount and database. Check `zmupdate.pl` moves the schema to 1.38.6, and
  check the database `Logs` table for WRN/ERR rows as well as `/var/log/zm` and the container
  log.
- **2.3** Add a monitor (a test RTSP or file source) and confirm capture and a go2rtc live
  view in a browser, since go2rtc 1.10.0 rewrote its MSE player.
- **2.4** Confirm pyzm 2.5.11 does not warn about the now-optional `dateparser`, and that
  PyMySQL is what pyzm's DB features use.
- **2.5** Record the results in this document.

Not covered locally: real object detection through a gateway. That is the soak.

### Milestone 3: PR and soak

- **3.1** Commit, push, open the PR. All Actions checks must pass.
- **3.2** Publish a pinnable soak tag for the PR build, as was done for PR #19:
  `ghcr.io/jantman/docker-zoneminder:pr<N>-soak`, created with
  `docker buildx imagetools create` from the digest the PR build pushed.
- **3.3** Point the deployment's `zm_image` at the soak tag (in the Puppet repo, not here)
  and run for a day or two. Jason makes that change.
- **3.4** Soak checklist: events record; detections arrive with correct zone names; the
  hole-zone change does not drop wanted detections; detection latency against the 2.5.3
  gateway is unchanged; push notifications fire; es_rules windows behave; live view works;
  no new WRN/ERR in the `Logs` table.

### Milestone 4: Acceptance Criteria

- **4.1** `README.md` and `CLAUDE.md`: version references (ZM 1.38.6, Debian 13.8, ZMES
  7.0.41, pyzm 2.5.11, go2rtc v1.10.0), and CLAUDE.md's note on where zone filtering lives
  (`pyzm.ml.filters` now re-exports from `pyzm/ml/zone_filter.py`). The version floors in
  CLAUDE.md stay as they are; the hook itself now enforces `pyzm>=2.5.11`.
- **4.2** Move this document to `docs/features/completed/`.
- **4.3** After the soak passes and the PR merges: tag `main` as `1.38.6-jantman1`.

## Decisions (2026-12-13)

1. MariaDB in the demo compose files moves to 12.3.
2. `release.yml` gets `fetch-depth: 0` in this PR; its changelog step found no previous tag
   on a depth-1 checkout, and the `1.38.4-jantman3` release body reads "Initial release."
3. Jason changes `zm_image` in the Puppet repo himself for the soak.
4. `docker-pyzm-serve` is also Jason's project and can be updated if the 2.5.11-client /
   2.5.3-gateway mix turns out to matter.

## Progress

- [x] Milestone 1: Version updates (2026-12-13). `docker buildx build` on Debian 13.8 succeeded; the build-time smoke test passed unmodified and reported pyzm 2.5.11 and ES 7.0.41.
- [x] Milestone 2: Local verification (2026-12-13), `docker-zoneminder:dev` at commit `ef675c2`,
  MariaDB 12.3.4, with a synthetic RTSP camera (ffmpeg `testsrc2` behind a second go2rtc).
  - **2.1 Fresh install: pass.** Empty database and bind mount. Schema created at 1.38.6,
    `ZM_OPT_FFMPEG=1`, `/api/host/getVersion.json` reports 1.38.6, all `zmdc` daemons up,
    cache-busted assets served 200 from a `www-data`-owned `cache/`, go2rtc 1.10.0 answering
    on 1984. With `ZM_OPT_USE_EVENTNOTIFICATION=1`, ES 7.0.41 listened on 9000 and ran the
    hook on each motion event.
  - **2.2 Upgrade: pass.** The released `1.38.4-jantman3` was run first on a fresh bind mount
    and database, given the same monitor, zone and ES config, and left to record events. The
    new image was then started on the same mount and database. `zmupdate.pl` went 1.38.4 →
    1.38.5 → 1.38.6 (`Sessions_access_idx` present, Controls rows now `ONVIF`); capture
    resumed at 10 fps; a new event recorded; ES came back on 9000; go2rtc streams
    re-registered; console, watch, events, montage, options, filter and log views all
    returned 200. The `Logs` table was truncated before the swap and afterwards held only the
    rows the baseline also produced (below). Directory ownership under the mount was unchanged.
    `zmupdate.pl -f` printed "Generated a new ZM_AUTH_HASH_SECRET": the baseline still had
    the shipped default, so **a deployment on the default secret gets it rotated at first
    start**, as predicted above.
  - **2.3 Live view: pass.** In Chrome, the watch view of a Go2RTC-enabled monitor played
    through go2rtc's `<video-stream>` element: 640x360, `readyState` 4, `currentTime`
    advancing in real time, no console errors.
  - **2.4 pyzm: pass.** `dateparser` and `mysql.connector` are absent, PyMySQL is present,
    and nothing in the hook log mentions any of the three.
  - **Not a regression:** the hook logged "Error running YOLO ONNX" / "DLIB face recognition"
    on both images. `objectconfig.EXAMPLE.yml` as shipped asks for local models, and this
    image has none by design. The released image logs the same two errors, worded "Error
    loading model". Real detection through a gateway is untested locally; that is the soak.
  - **Test-setup notes, for next time:** the example `zmeventnotification.yml` cannot start
    the ES unmodified (SSL on with placeholder cert paths), on either image. And 1.38.5+
    validates `Monitor[Device]` on API create even for Ffmpeg monitors; a `/dev/video0`
    placeholder satisfies it.
- [x] Milestone 3: PR and soak (2026-12-24)
  - [x] 3.1 [PR #27](https://github.com/jantman/docker-zoneminder/pull/27) opened 2026-12-13;
    the `build` check passed on commit `3578593`.
  - [x] 3.2 Soak tag: not created; the deployment pinned the digest directly. The PR build is
    `ghcr.io/jantman/docker-zoneminder@sha256:338196af99171bbbe34c7b58e1291d9df49990969bdb42cbb95ffd88f0710315`
    (pulled by digest and confirmed: zoneminder 1.38.6+trixie1, pyzm 2.5.11, ES 7.0.41,
    go2rtc 1.10.0). Creating `pr27-soak` from the workstation failed with 401; the local
    Docker login has no package-write access to GHCR. Either pin the digest directly, or
    create the tag from a session that is logged in:
    `docker buildx imagetools create -t ghcr.io/jantman/docker-zoneminder:pr27-soak ghcr.io/jantman/docker-zoneminder@sha256:338196af99171bbbe34c7b58e1291d9df49990969bdb42cbb95ffd88f0710315`
  - [x] 3.3 Deployment pointed at the soak image by digest (Jason, 2026-12-13).
  - [x] 3.4 Soak checklist, checked 2026-12-24 after 11 days:
    - **Events and zone names: pass.** All 14 live monitors capturing and events recording.
      In sampled runs from all 6 detection monitors, zone names, order and patterns match the
      old image.
    - **Hole zones: pass.** All 31 zones are Active; no Inactive or Privacy zone appears in a
      `zone_summary:` line since the swap.
    - **Detection latency against the 2.5.3 gateway: pass.** Mean gateway call 0.90 s, against
      0.88 s over the 10 days before; daily means stay within the earlier range.
    - **Push notifications: pass.** About 1,189 sent, one Pushover read timeout.
    - **es_rules windows: not tested.** The deployment does not configure `es_rules`.
    - **Live view: pass.** go2rtc returned H.264 for all 14 streams, and Jason confirmed it
      plays in a browser.
    - **`Logs` table: one new warning, accepted by Jason.** `Zone X: N blobs in one frame.
      Zone settings may be too sensitive.` logs roughly 2,000-13,000 times a day across 6
      monitors. 1.38.5/1.38.6 rewrote blob labelling in `zm_zone.cpp` and now warns whenever
      a zone passes a fixed blob count. No other new recurring WRN/ERR was found.
    - **API users: pass for what was tested.** The Prometheus exporter works and the API
      endpoints queried respond. `ZM_OPT_USE_AUTH` is off there, so the auth-secret rotation
      and the tighter permissions were not exercised.
- [ ] Milestone 4: Acceptance Criteria (only the release tag remains)
  - [x] 4.1 `README.md` and `CLAUDE.md` updated (2026-12-13), including the README's go2rtc
    note: the `/api` suffix on `GO2RTC_PATH` is optional from 1.38.5.
  - [x] 4.2 Moved this document to `completed/` (2026-12-24)
  - [ ] 4.3 Tag `1.38.6-jantman1` (after merge)

Planning notes: a trial build with all six `ARG`s overridden on the command line (base still
13.6, no files changed) was run during planning to check the set resolves together. It built,
and the unmodified build-time smoke test passed, CPU-only assertions included. The image
reports `zoneminder 1.38.6+trixie1`, pyzm 2.5.11, ES 7.0.41, go2rtc 1.10.0, newrelic 14.4.0,
imageio 2.38.2; pip resolved PyMySQL 1.2.4, ruamel.yaml 0.19.1 and Pillow 13.0.0 (a new
major, pulled transitively). Nothing has been run against a database yet.
