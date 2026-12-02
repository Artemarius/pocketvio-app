# Batch optimisation: the whole-scan solve

Status: Stage A of Phase 8 (ADR-0033). Built, measured, and running on the phone after every run (ADR-0051, on by default; two passes by default since 2026-11-30, ADR-0061). This page describes what the solve does and holds its gate measurements (ADR-0033 §6–7). The design questions and the experiments that shaped it are in the ADRs it names. Every number names its protocol, device, build and commit.

## What it does

The live filter (`docs/msckf.md`) is odometry. It keeps a short window of poses, forgets every feature that leaves it, and so its error grows with the path. The whole-scan solve runs once after Stop. It takes everything the run recorded and solves it as one problem:
- the filter's trajectory as the starting point;
- the IMU samples;
- the front-end's tracks;
- the keyframe images.

The solve re-recognises the places the run came back to, by aligning image patches of earlier landmarks in later keyframes. Those re-recognitions tie the end of a loop to its start. The result is a trajectory at the rate of the camera frames and a dense map of points triangulated on that trajectory.

The steps after Stop (`optim::ScanRecorder::solve`, the same code in the app and in `pocketvio_batch --revisit-from-filter`; ADR-0050, ADR-0051, ADR-0061):

**One pass** (`--scan-passes 1`):
1. **Landmarks from the filter's tracks**, triangulated and admitted against the filter's poses. No solver step is taken yet.
2. **Re-recognition search** on the keyframe images, predicted from the filter's poses: every landmark against every keyframe that should see it at least 2 s after its last sighting.
3. **The solve**, with the filter's tracks and the accepted re-recognitions, from the filter's trajectory.

**Two passes** (`--scan-passes 2`, the app's default since 2026-11-30, ADR-0061):
1. **A first solve** over the filter's tracks, from the filter's trajectory.
2. **Search and solve** as above, predicted from that first solve's poses.
3. **The second pass:** landmarks admitted and the search predicted again from the result of step 2, then the final solve. Every solve of the two-pass pipeline stops at a relative cost change of 1e-3 (1e-6 in one pass). On the ten Session 64 runs that gives the result of 1e-6 to 1 mm and 0.01° against the tags, in a third of the steps (ADR-0061, Session 66).

Why two passes: on a long walk the filter's poses at the end are off by the drift. One pass then predicts the start's landmarks tens to hundreds of pixels from where the end rest sees them, beyond what a patch alignment converges from, and the loop stays open (Protocol 54: four of 31 runs). The second pass predicts from a trajectory that is already nearly closed.

**After either:** the **dense map** (ADR-0059). Every track of every frame, not only the keyframes, is triangulated on the solved trajectory with the rolling-shutter pose per row, and gated by views, parallax, depth and reprojection.

## Formulation (ADR-0033 §3)

- **States per keyframe** (one every 0.4 s, plus the first and the last frame): `q_WI`, `p_WI`, `v_WI`, `b_g`, `b_a`. Landmarks are points in `W`. The camera–IMU extrinsics and `t_d` are global blocks, held at the filter's final online estimate.
- **IMU factors** between consecutive keyframes: `imu::Preintegrator` (second order since ADR-0008's amendment) with its bias Jacobians and covariance. They include the rate-dependent noise of ADR-0023/0025 and the IMU intrinsics of the profile. A bias random walk links the keyframes.
- **Rest factors** where the IMU says the phone was still: the velocity held at zero and the position held between consecutive keyframes (ADR-0033, Session 49).
- **Reprojection factors with a time per image row.** An observation at row `v` is taken at `t_frame + t_d + (v / H) · t_readout`. The pose at that time is the keyframe's pose moved by the measured rate and the state's velocity. The model is pinhole with radial-tangential distortion. The loss is Huber at 1.5 px on a 1 px sigma.
- **Landmark admission:** at least 3 keyframes, 1° parallax, and a first reprojection within 5 px of the poses the pass starts from. A re-recognised observation does not take part in that gate: after a lap the prediction is off by the drift.
- **Gauge:** a prior on the first keyframe's position and yaw. Roll and pitch are observable through gravity.
- **Tags are truth, never input.** No tag identity or geometry enters a solve that is scored against tags.

## Solver (ADR-0033 §4, ADR-0055, ADR-0057)

- **Levenberg–Marquardt** (Nielsen's damping update), written in `core/src/optim` on Eigen, with no Ceres, g2o or GTSAM. Every factor has an analytic Jacobian, tested against numerical differentiation.
- **Landmarks are eliminated** by the Schur complement: the 3×3 blocks are independent. The reduced system over the keyframe states is factorised by a blocked envelope Cholesky in double precision, in the keyframes' order in time. It runs on 6 threads (ADR-0055) and gives the same bits on any thread count. A reordering that shrinks the envelope (reverse Cuthill–McKee, ADR-0057) is an opt-in: it was not faster on the scans measured.
- **Determinism.** The same input gives the same bits on every run. With the same search the phone's arm64 build agrees with the desktop to 0.1 mm (Session 66). The app searches on the GPU in single precision, the desktop by default on the CPU. The two accept slightly different sets of re-recognitions, so the app and the desktop agree to the millimetre and 0.02° on the Session 68 runs, not to the bit.

## Re-recognition (ADR-0033 amendments of Sessions 46–49, ADR-0053)

- **The measurement.** Each landmark keeps the patch of the keyframe that first saw it. A later keyframe predicted to see it is searched by aligning that patch: an affine warp with a gain, Gauss–Newton, coarse to fine, starting from the warp the predicted relative pose gives. There is no descriptor: the prediction from the solved poses is good enough for a patch alignment to converge.
- **Acceptance:**
  - the zero-mean normalised correlation is at least 0.80;
  - the alignment run backward ends within 1 px of where it started;
  - the alignment converged.

  Against a reference built from the best poses there are, 98–99 % of the accepted patches are within 0.5 px of the true location (ADR-0033, Session 46). On a rendered lap over identical 5 cm tiles, the repeated texture made no false accepts: the prediction starts within 2.3 px at the 95th percentile, and the next tile is about 40 px away (ADR-0033, Session 61).
- **On the GPU.** The search runs as a Vulkan compute kernel (`revisit_align.comp`) in single precision, with a scalar C++ reference in the same module, as hard constraint 3 asks. On the Adreno 750 the search of a walk takes seconds per pass (stage times in Protocol 54).

## The gates of ADR-0033 §6

Each gate compares the solve with the live filter on the same logs and the same truth. The rows were measured at different commits, as the solve grew; each source names its build. Rows before Protocol 54 use `pocketvio_batch --revisit` (the solve from the filter's replay with one re-recognition search), not the app's two-pass pipeline.

| gate | measure | filter (desktop replay; the app's own for Protocol 54) | solve with re-recognition | source |
|---|---|---|---|---|
| Close-range laps: 12 table, 4 around an object (S24U); a sheet in view through most of the lap on 9 of them, near the start and end only on the other 7 | error across the viewing ray, first sheet, median of the laps | 5.35 mm (table), 8.45 mm (object) | 0.55 mm (table), 0.65 mm (object) | ADR-0039, Session 50 (with the birth-patch check, the front-end's default since; before it 10.1 / 11.05 and 0.75 / 0.80 mm) |
| Tagged loops, 6–9.5 m: 10 S24U (8 walked, 2 table loops), 10 S25U | end error against the tags, median / largest | 0.063 / 0.116 m (S24U), 0.062 / 0.116 m (S25U) | 0.004 / 0.008 m, 0.003 / 0.005 m | ADR-0033, Session 49 |
| Stairs loops, two floors, 43 m (S24U, S25U) | end error against the tags | 0.305 / 0.212 m | 0.008 / 0.008 m | ADR-0033, Session 49 |
| Every live run with a saved scan: 31 (S57–S68, both phones) | drift of the start sheet between its first and last visit, median (range) | 37 mm (6–214) | two passes 0 mm (0–1); one pass 1 mm (0–89) | Protocol 54 |
| EuRoC MH_01 | ATE, whole-run fit of yaw and translation / at the filter's initialisation | 0.132 / 0.214 m | two passes 0.015 / 0.138 m; one pass 0.017 / 0.132 m | Protocol 55 |
| The 27 reference replays | byte-identical before and after | Stage A does not change the filter. The replays moved only with filter changes under their own ADRs (the baseline history in `CLAUDE.md`) | | |

Rows 1–3 are `pocketvio_batch --revisit` from desktop replays of logged runs (the tool's form before the app's pipeline), rows 4–5 the app's pipeline. Not yet tabulated here: the stairs' vertical error per level and the laps' drift rate, which §6 also names.

Without re-recognition the solve is worse than the filter on MH_01 (0.202 against 0.132 m, Protocol 55). On the close-range laps it depends on the front-end: with the tracker of Session 47 the plain batch was no better than the filter (10.5 against 10.1 mm, table laps, median), with the birth-patch check of ADR-0039 it is closer (1.43 against 6.33 mm, table laps, mean; ADR-0049, Session 55). It improves the heading on the close-range laps (end yaw 0.41 to 0.19°, ADR-0033, Session 46).

### Targets (Artem, 2026-12-02)

Regression bars for any later change to the solve (a GPU solver, Stage C). A change that misses one is not adopted, or its miss is written up.
Each target is checked with the tool, starting replays and profiles its source used: for the laps and the tagged loops `pocketvio_batch --revisit` from the replays of ADR-0039 (Session 50) and ADR-0033 (Session 49), with the profiles of before ADR-0056, whose extrinsics those replays' `extrinsics.csv` refine (with today's profiles every variant reads worse, ADR-0061); the app's pipeline with two passes for Protocols 54 and 55.
- **Close-range laps:** error across the viewing ray ≤ 1.0 mm, median of the twelve table laps and of the four object laps (`tools/apriltag_eval.py`, first sheet).
- **Tagged walked loops and stairs loops:** every end error against the tags ≤ 10 mm (`tools/apriltag_eval.py`).
- **The 31 runs of Protocol 54:** start-sheet drift ≤ 2 mm on every run (`tools/tag_checkpoints.py`, saved scans).
- **EuRoC MH_01:** ≤ 0.03 m ATE after the whole-run fit, and ≤ 0.214 m (the filter) at its initialisation alignment (`tools/euroc_eval.py`).
- **Phone time:** two passes on the eight runs of Protocol 54's timing table no slower than there, with the same tool and conditions (`pocketvio_batch` arm64 `--revisit-gpu --imu-rate --scan-passes 2`, S24 Ultra at 35–39 °C). Repeated runs vary by 10–35 % with load and temperature (ADR-0061), so a slowdown counts beyond that.

## Where the measurements are

| What | Where |
|---|---|
| The solver core on synthetic problems: Jacobians, recovery under noise, determinism | ADR-0033 Stage A, A1 (Session 39) |
| The first tool on five scene laps: yaw 0.82 → 0.19° | ADR-0033, amendment of Session 41 |
| Sixteen close-range laps: the plain batch against re-recognition | ADR-0033, Session 46 |
| What the tag reference resolves on those laps | ADR-0033, Session 47 |
| Free calibration, the solve's run time | ADR-0033, Session 48 |
| Landmark admission against the batch's own solve | ADR-0033, Session 49 |
| Twenty tagged walked loops of both phones and the stairs | ADR-0033, Session 49 |
| No rotation at rest; re-recognition on a repeated texture | ADR-0033, Sessions 56 and 61 |
| Rendered laps with ground truth | ADR-0037 |
| The solve on the phone, first live runs | ADR-0050, ADR-0051 |
| GPU search, blocked Cholesky, envelope order | ADR-0053, ADR-0055, ADR-0057 |
| Dense map | ADR-0059 |
| Two passes | ADR-0061 |
| **All live runs with a saved scan, at one commit** | **Protocol 54 below** |
| **EuRoC MH_01 against its ground truth** | **Protocol 55 below** |

## Protocol 54 — The whole-scan solve on every live run with a saved scan (Session 69)

**Question.** On the runs people actually make with the app, how far do the live filter, the solve with one pass and the solve with two passes put the start of the run from its end?

**Runs.** Every live run of Sessions 57–68 (2026-11-23 to 2026-11-30) whose saved scan is still on the desktop: 31 runs, 27 on the S24 Ultra (SM-S928B) and 4 on the S25 Ultra (SM-S938B), both on Android 17, all hand-held, recorded by the app (`mode=vio`, "Optimise after the run" on). Kinds, from the frames and the session notes:
- **object scans:** around a few objects on a floor or a desk, 0.3–1 m from them;
- **desk loops:** around a desk and back;
- **walks:** through a flat, in places with 2 s stops at sheets on the way;
- **stairs walks:** out of the flat by the stairs, between floors and back (4–7 m of height over the run).

Each run starts and ends at rest, with a printed AprilTag sheet in view. The per-run list is `docs/showcase/data/live_scans.csv`.

**Data.** Only what the app saves beside a run (ADR-0051): the keyframe images (one per 0.4 s), the IMU, the live filter's state per frame with its final extrinsics and `t_d`, the tracks, and the profile the run used. No full log is needed. The S57 run `run_20261123_135217` saved an empty profile (it predates the profile copy); it uses `configs/s24u.yaml` as of before ADR-0056 (`git show c0d19f8^:configs/s24u.yaml`), the profile that run had.

**Results compared.**
- **live filter:** `scan/filter/trajectory.csv`, the app's own filter during the run.
- **solve, one pass / two passes:** `pocketvio_batch --dataset scan --config scan/profile.yaml --replay scan/filter --tracks scan/tracks.csv --revisit-from-filter --imu-rate --scan-passes 1|2`, the app's pipeline on the desktop. Release, GCC 13.3, WSL2, commit 5b56808 (`build/s69`). Search and factorisation on 3 threads (`--revisit-threads 3 --cholesky-threads 3`): on `run_20261130_213509` this gives the same bits as the single-threaded solve of Session 68. For the eight Session 68 runs the solves were first taken from Session 68 (`results/s68/walks`); `build/s69` solves all eight again with the same `trajectory.csv` byte for byte, one and two passes (`results/s69/check68`, with `--dense-map` on the two-pass solves for the figures).
- The app's own solve (`trajectory_opt.csv`) is scored as well. The app searches on the GPU, so its result differs from the desktop's by the re-recognitions the two accept (to the millimetre on the Session 68 runs).

**Score.** `tools/tag_checkpoints.py --every 1` on the saved keyframes: the still windows of 2 s or more from the IMU, the pose of every sheet seen in each window placed in each result's world, and the drift of the **start sheet** between its first and its last visit. A sheet does not move, so the drift is the result's error at the closure. The tool rounds to whole millimetres, so "0" means under 0.5 mm and "1" 0.5–1.5 mm. At rest within 0.35 m the sheet's pose scatters by under 0.5 mm (ADR-0033, Session 47). The drift is the error where the loop closes, at the start spot; it is not the error along the path, nor the scale (for those, the close-range laps of ADR-0033, Session 47). Most of a run's re-recognitions at its end rest lie on and around the start sheet, because that is where the end rest looks. Scripts: `results/s69/scanset/{solve.sh,tags.sh,runs.txt}` (not in the repository); table and figure: `tools/showcase_figures.py collect-scanset`, `table`, `plot`.

**Keyframes against the full log.** For the eight Session 68 runs the full logs had been scored in Session 68. On the keyframes alone the start-sheet drift of the app's result and of both desktop solves is the same to the millimetre on all eight runs (24 results). The yaw of the sheet is noisier from 10–13 keyframes per window than from 40–60 frames: the same to 0.02° on seven runs, 0.24° apart on one. This page reports the drift.

**Result.** Start-sheet drift between the first and the last visit (median and range per kind):

| runs | n | live filter | solve, one pass | solve, two passes | two passes ≤ 1 mm |
|---|---|---|---|---|---|
| object scans (S24U 9, S25U 1) | 10 | 20 mm (6–24) | 0 mm (0–1) | 0 mm (0–0) | 10 of 10 |
| desk loops (S24U 3) | 3 | 29 mm (15–61) | 1 mm (0–16) | 0 mm (0–0) | 3 of 3 |
| walks (S24U 10, S25U 3) | 13 | 57 mm (16–174) | 1 mm (0–89) | 0 mm (0–1) | 13 of 13 |
| stairs walks (S24U 5) | 5 | 183 mm (89–214) | 3 mm (2–86) | 0 mm (0–1) | 5 of 5 |
| all (S24U 27, S25U 4) | 31 | 37 mm (6–214) | 1 mm (0–89) | 0 mm (0–1) | 31 of 31 |

- **One pass leaves four runs open:** 75, 89, 86 and 81 mm on `run_20261126_083313` (S25U walk), `run_20261126_102227` (S24U walk), `run_20261127_184815` and `run_20261130_212008` (S24U stairs walks). The next largest is 16 mm (`run_20261130_213813`, a desk loop). These are ADR-0061's case: the search, predicted from the filter's poses, links none of the end rest's keyframes to the start's landmarks.
- **Two passes close all 31 to within 1 mm.** The end yaw against the start sheet is within ±0.25° on every run (median magnitude 0.06°).
- **The app's own result** (one pass on the build of its day, two passes on the two Session 66 runs) is within 1 mm of the desktop's one-pass drift on 29 runs, 2 mm apart on `run_20261123_141927` (1 against 3 mm). On `run_20261127_184815` the app ran two passes (1 mm) and the desktop's one pass leaves 86 mm.

**Time on the phone** (S24 Ultra, Session 68's eight runs; one pass: the app's own timing after the live run, release build of d584453; two passes: `pocketvio_batch` arm64 Release of 36a4634 with `--revisit-gpu --imu-rate --scan-passes 2` on the same saved scans, median of two runs, phone at 35–39 °C). Per-run figures: `docs/showcase/data/phone_solve_times.csv`.

| run | length | keyframes | one pass (app) | two passes (phone) | app stages: first solve / keyframe images / search / solve |
|---|---|---|---|---|---|
| desk loop `213509` | 80 s | 197 | 4.8 s | 9.9 s | 0.4 / 0.1 / 0.8 / 2.7 s |
| desk loop `213813` | 92 s | 220 | 7.1 s | 11.4 s | 0.5 / 0.2 / 1.2 / 4.3 s |
| walk `210102` | 81 s | 190 | 5.6 s | 11.1 s | 0.3 / 0.1 / 1.8 / 2.7 s |
| stairs walk `210543` | 142 s | 357 | 16.0 s | 31.1 s | 0.8 / 0.3 / 5.6 / 7.9 s |
| walk `211242` | 200 s | 482 | 32.1 s | 53.0 s | 1.1 / 0.4 / 10.2 / 19.0 s |
| stairs walk `212008` | 216 s | 530 | 35.2 s | 46.5 s | 1.1 / 0.4 / 7.3 / 24.7 s |
| object scan `214253` | 112 s | 284 | 52.7 s | 70.5 s | 0.6 / 0.2 / 19.9 / 31.0 s |
| object scan `220037` | 95 s | 243 | 59.0 s | 85.5 s | 0.5 / 0.2 / 26.9 / 30.5 s |

The app's stages do not add up to its total: the rest is the trajectory at every IMU sample, the dense map and the files.

On one live object scan since the Session 67 fix (`run_20261202_134329`, S24 Ultra, 92 s, 216 keyframes, the app installed on 2026-11-30 with two passes on by default) the app's own two-pass solve took 71.1 s: first solve 2.4 s, keyframe images 0.3 s, search 54.4 s (GPU), solve 13.2 s. One run; the phone's thermal headroom was 0.68–0.73 during the run and is not logged during the solve. That is within the range `pocketvio_batch` gave for the two object scans above (70.5 and 85.5 s).

**The release candidate on the phone** (Session 70, `pocketvio-1.1.0-rc1-arm64.apk` from the tag build of 6069a4a, S24 Ultra, `run_20261202_192606`): a 112 s stairs walk, 265 keyframes, two passes in the app in **16.8 s** (first solve 3.2, keyframe images 0.4, search 7.0 on the GPU, solve 5.2 s). Start-sheet drift (`tools/tag_checkpoints.py`, as above): live filter 70 mm, yaw −2.42°; the app's solve 0 mm, −0.05°. The progress line's estimate read about 40 s at the first solve and 26 s at the search: it overestimates short solves.

## Protocol 55 — EuRoC MH_01 through the solve (Session 70)

**Question.** The last gate of ADR-0033 §6 that had not been run: EuRoC MH_01, the one sequence of the project with ground truth from an external instrument. How far is the whole-run solve from the truth, against the live filter's 0.214 m?

**Run.** EuRoC MH_01 ("easy", machine hall, a MAV, 153 s after the filter's initialisation: on the ground for the first 13 s, then flying), left camera and IMU only. The profile is `configs/euroc_flight.yaml`. Its IMU noise densities were fitted on residuals against the truth of MH_01, MH_02 and V1_01 (Protocol 12), so this sequence helped set them. The comparison with the filter, which uses the same profile, is fair; the absolute numbers carry that advantage.

**Start.** The current reference replay of the filter, `results/s61/refb/mh01/zb3` (ADR-0058 baseline), with its tracks (`results/euroc_mh01_track/tracks.csv`). It was run after 587c7b7, so every row is in the truth's frame: yaw and position aligned at the filter's initialisation. `build/s70` reproduces that replay's `trajectory.csv` byte for byte.

**The tool.** `pocketvio_batch` had refused a log with ground truth; the refusal is lifted (ADR-0033, amendment of Session 70). The solve does not read the truth. Its gauge, the first keyframe's position and yaw, is the filter's at initialisation, so the solved trajectory stays in the replay's frame (first row identical to the replay's to 0.1 mm). Phone logs are unaffected: `run_20261130_213509` solves to the same `trajectory.csv` and `landmarks.csv` as in Protocol 54, one pass and two passes.

**Variants, fixed before any result was read:**
- **plain:** the batch without re-recognition, its defaults (keyframes every 0.2 s);
- **revisit:** `--revisit`, the form of the Session 49 gates;
- **one pass / two passes:** the app's pipeline, `--revisit-from-filter --imu-rate --scan-passes 1|2`.

All with `--revisit-threads 3 --cholesky-threads 3`. Release, GCC 13.3, WSL2, `build/s70` (474b531 plus the lifted refusal, committed as 766e4a2). Script `results/s70/mh01/run.sh` (not in the repository).

**Score.** `tools/euroc_eval.py`, two measures on the same 3033 frames:
- **at init:** the replay's own measure. Every frame against the nearest truth sample within 20 ms, with no further alignment. On the replay's trajectory the tool reproduces the replay's summary to the last printed digit (0.214 / 0.206 / 0.377 / 0.255 m, rotation 1.545°).
- **whole-run fit:** positions aligned by the rotation about gravity and the translation that minimise the squared error over the run (four degrees of freedom), then the RMSE.

**Result.**

| result | ATE at init: RMSE / median / max | ATE, whole-run fit: RMSE / 95 % / max | yaw of the fit | path scale | desktop time |
|---|---|---|---|---|---|
| live filter (replay) | 0.214 / 0.206 / 0.377 m | 0.132 / 0.228 / 0.313 m | 1.5° | 1.010 | 2.9 ms per frame (median) |
| plain batch | 0.300 / 0.301 / 0.457 m | 0.202 / 0.441 / 0.537 m | 2.3° | 1.025 | 96 s |
| `--revisit` | 0.144 / 0.143 / 0.237 m | 0.023 / 0.037 / 0.047 m | 1.0° | 1.003 | 293 s |
| one pass (app pipeline) | 0.132 / 0.126 / 0.231 m | 0.017 / 0.027 / 0.038 m | 1.0° | 1.002 | 238 s |
| two passes (app pipeline) | 0.138 / 0.131 / 0.237 m | 0.015 / 0.024 / 0.035 m | 1.0° | 1.002 | 492 s |

Path scale: least squares of the estimate's positions onto the truth's about their centroids. The table is `results/s70/mh01/eval.txt`. Desktop times are wall times on 3 threads with the search on the CPU.

**Reading.**
1. **Without re-recognition the batch is worse than the filter on MH_01** (0.300 against 0.214 m at init, 0.202 against 0.132 m fitted), with a 2.5 % longer path. Its tilt is better (0.16° RMS against 0.53°). On the close-range laps it depends on the front-end: with the tracker of Session 47 the plain batch was no better than the filter (10.5 against 10.1 mm, table laps, median), with the birth-patch check of ADR-0039 it is closer (1.43 against 6.33 mm, table laps, mean; ADR-0049, Session 55).
2. **With re-recognition every solve has the shape of the flight to 1.5–2.3 cm** after one rotation about gravity and a translation. The path scale is within 0.35 %. The MAV flies through the same hall several times, and the re-recognitions (21 700–34 600 accepted) tie those passes together. One sequence and one run each: the three re-recognition variants are not ranked by it.
3. **The measure at init is limited by its alignment.** It takes the yaw from one sample of the truth's attitude at the filter's initialisation. For the solves the whole-run fit needs a further 1.0° about gravity. Correcting only that angle, about the initialisation point, brings the measure at init from 0.132–0.144 to 0.026–0.043 m (the filter: 0.214 to 0.158 m; column 'init+fit yaw' of `eval.txt`). Both measures are reported; 0.214 m stays the filter's figure for continuity with §6. The small final errors at init (1.5–2.2 cm) come from the flight ending near its start, not from the closure.
4. **The attitude of the truth is not a measure on this sequence.** Against the truth's attitude all four results drift in yaw at the same rate, 3.4–3.9° at the end, even the solves whose positions follow the truth to 1.5 cm RMSE after the fit. A check of each attitude against the truth's positions, with the raw IMU: per 20 s window, the yaw that best turns the horizontal acceleration predicted from the IMU (attitude and accelerometer bias of the result) onto the second derivative of the truth's positions (`yaw_consistency.py`). Six windows starting at 50–150 s of the log are used. The first, on the ground and in the take-off (0.19 m/s² of horizontal acceleration), reads about 3° for both and is left out; the last runs past the end of the estimates. With the truth's own attitude and biases the angle goes from +0.8° to −1.1°: a line through the six windows falls by 1.9° per 100 s, with 0.36° of scatter about it (standard error of the slope about 0.4° per 100 s). With the two-pass solve's attitude it stays at 0.7–1.7° around the 1° of its position fit: +0.55° per 100 s, scatter 0.32°. Read: most of the yaw drift between the two attitudes is the truth's attitude turning against its own positions; six windows, one sequence. The cause is not resolved, and the orientation lines of the replay's summary on MH_01 should be read with this in mind.
5. **Rest.** The batch held 46 keyframe pairs (keyframes every 0.2 s) and 23 (every 0.4 s) at rest by still tracks. The truth is still for the first 13 s, the MAV on the ground before take-off, which holds 62 and 30 pairs. The counts are consistent with no pair held in flight; the tool does not list the pairs.

Scripts and outputs: `results/s70/mh01/` (not in the repository): `run.sh`, `eval.txt`, `yaw_consistency.py` and `.txt`, `still.py` (reading 5), `mh01_check.py`, `bias.py`.
