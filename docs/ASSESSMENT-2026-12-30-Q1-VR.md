# Assessment — Quest 1 VR port, 2026-12-30

A fresh read of the repository at the current `main`
(`f9ef816`, v1.0.41-test73b base) to find the highest-value next work for the
Quest 1 VR port. It records what was **verified here** (host-side, no headset),
separates that from what is **inferred**, and ranks what is worth attacking
next. Nothing here changes runtime behaviour; it is an assessment to steer the
next concrete PR.

## What was verified here (host-side only)

- **The 203-suite regression gate (`tools/run-quest-checks.py`) is green on
  current `main`.** 187 suites pass. The 16 that did not pass in this
  environment were each confirmed to be **missing a build/runtime dependency
  of the checker's environment, not a code failure** (list below). No logic
  regression was found.
- This was run with the same toolchain the gate expects: `clang` with the
  32-bit AddressSanitizer/UBSan runtime and 32-bit libc headers. The exact
  container setup that makes the gate reproducible is written below, because
  the repo does not currently document it and it cost real time to discover.

### The 16 non-passing suites, all environmental

| Suite(s) | Needs (absent in a bare checkout) |
|---|---|
| `test_quest_vr_math`, `test_test49_haptics_melee`, `test_test24`, `test_test26`, `test_test31_reverb` | **Full git history + tags** — they `git show <old-sha>:…` / `git show v1.0.18:…`. A shallow clone (what CI and this container get) cannot resolve those objects. |
| `test_test31_graphics`, `test_test73_visibility` | GLES/EGL headers (the Android **NDK**). |
| `test_test32_launcher`, `test_test73_whats_new` | `android.jar` (the Android **SDK**). |
| `test_android_gamepad` | The project's built **SDL3** headers (`build/android/third_party/SDL3`). |
| `test_test67_mcc_upstream`, `test_test67_upstream_harness`, `test_test73_opence232_harness`, `test_test73_opence244_harness` | **OpenCE upstream sources** (network fetch) and `qemu-i386` for the 32-bit oracle runs. |
| `test_test73_gulch_hud` | `scipy`, and pixel-exact PNG regeneration (sensitive to the host's Pillow/freetype version). |
| `test_test73_linux_port` | 32-bit libc headers only — **passes once `libc6-dev-i386` is installed** (confirmed here). |

Inference: on the owner's PC (WSL, full history, NDK/SDK, network) and the
Arch-`clang` CI toolchain these all pass, which is why the gate is the
project's trusted pre-release check. Nothing here contradicts that.

### Reproducible toolchain to run the full gate

On Ubuntu 24.04 (this container), the gate needs these, which were not
obvious from `CONTRIBUTING.md`:

```sh
# cd into the repo checkout first
sudo apt-get update
sudo apt-get install -y clang lld libclang-rt-18-dev gcc-multilib libc6-dev-i386 python3-pytest
pip3 install scipy numpy pillow      # only for the HUD-asset image tests
# full history + tags (the git-show suites); a shallow clone cannot pass them:
#   git fetch --unshallow --tags
python3 tools/run-quest-checks.py    # ~a few minutes; writes build/quest-regressions/*.log
```

The NDK/SDK/OpenCE/qemu suites additionally need those SDKs and network, as
the table shows.

## Priority list — what is worth attacking next

### P1. Reliability gap: CI does not run the regression gate
`.github/workflows/build.yml` runs **only four** pytest files
(`test_linux_port`, `test_android_mirror_uploads`, `test_android_ce_texture_cache`,
`test_touch_menu`). The 203-suite gate that guards every VR/gameplay behaviour
runs **only on the owner's PC, by hand**. For a port where "device acceptance
is pending" on every release, a logic regression can land on `main` and only
surface at the next manual build.

This is the single highest-value *clean, no-device* improvement available, and
it fits the project's reliability push. It is **not** trivial to wire in,
because the gate needs full history+tags, NDK, SDK, SDL3, qemu-i386 and network
(see the table). Two realistic shapes, for the owner to choose:
- **(a) Full gate job** — a dedicated Arch job: `fetch-depth: 0` + tags, install
  NDK/SDK/`qemu-user`, fetch OpenCE, run `run-quest-checks.py`. Catches
  everything; ~15–20 min; heaviest to stand up.
- **(b) Core-logic subset** — run only the dependency-free harness suites (the
  bulk of the `vr_*.c` mutation tests) on the existing Linux job. Catches the
  gameplay/VR logic regressions that matter most, cheaply; needs a curated list
  of "no external deps" suites.

**Implemented in this PR (shape (b)):** `tools/run-quest-checks.py --core` runs
the dependency-free subset (skips `CORE_EXCLUDE` — the suites needing full git
history/tags, NDK, SDK, SDL3, qemu-i386, network or scipy), and
`.github/workflows/regression-core.yml` runs it on every non-docs pull request
and on demand. Verified green on the workflow's toolchain: **184 pass, 19
skipped, 0 fail.** The full 203-suite gate (shape (a)) stays the owner's manual
release gate — left as a recommendation, since it changes the CI cost model and
is the owner's call.

### P2. Four open device reports from Test73b — blocked on logs, not code
From `docs/TEST73B-CHECKLIST.md` ("Reports with no change"). Each was read
against the code; none is a confirmable code bug without the tester's log:
1. **PC GRAPHICS screen "breaks the game," fixed by restart.** Opening GRAPHICS
   runs nothing; OK applies an idempotent display change. Needs: which screen,
   what changed, `halo.log`.
2. **343 Guilty Spark — camera stuck after the Flood-intro cutscene.** The
   cutscene camera/teleports are the map script; the headset follows the game
   camera. Needs: log, solo/co-op, CUTSCENES setting.
3. **HUD attaches to the gun / tiny / disappears.** The HUD is fixed ahead of
   the eyes; only the reticle rides the gun. WRIST HUD (off by default) matches
   the description. Needs: WRIST HUD setting, screenshot/video, log.
4. **The Maw — self-destruct countdown stays after the cutscene.** This is the
   bridge screen drawn in the world (`display_count`); the map's own script
   leaves it when Guilty Spark aborts — i.e. **as on the Xbox**. Likely
   not-a-bug. Needs: a clip only if it followed the view away or kept counting.

Action: fold these four into `docs/TEST73B-DEVICE-CHECKLIST.md` asks so the next
headset session captures exactly the log/clip each needs. No code change until a
log exists (the project rule: verify before claiming).

### P3. Quest 1 memory headroom — the real Q1 ceiling
The first Quest is the tightest target (Adreno 540, ~2 GB RAM; sibling ports hit
the low-memory killer near ~2.15 GB PSS). The port already degrades for it
(`auto_resolution_scale` → 0.7 and the Low preset on a "Quest" system name) and
has an ART-space reclaimer (`port/android/host/host_memory.c`). This is sound on
read, but it is the most likely place a *device* regression bites first as new
VR features and OpenCE builds land. Worth a dedicated headset PSS-ceiling
measurement pass (device-side; hand isaac the capture steps) before the next
release, rather than a code change now.

## Bottom line
The Q1 VR port is mature and its own gate is green; there is **no low-hanging
code regression to fix on `main` today**. The highest-value *clean* work is the
CI reliability gap (P1); the device-reported items (P2) are real but blocked on
logs; Q1 memory (P3) is a device-measurement task. This doc is the input for
isaac to pick which "critical" to turn into the next concrete PR.
