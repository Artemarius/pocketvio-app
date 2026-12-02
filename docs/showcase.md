# pocketvio: what it does, and how well

pocketvio is visual-inertial odometry for an Android phone, written from the papers. It runs:
- a multi-state constraint Kalman filter on the CPU;
- a Vulkan compute front-end on the GPU;
- after every run, a batch optimisation of the whole run, with re-recognition of places it has seen before.

It runs on the Galaxy S24 Ultra (the target) and the S25 Ultra (validation). Every algorithm also builds and is tested on a Linux desktop with no phone. Every number on this page names its protocol. The protocols, in `docs/`, give the device, the build, the commit, the logs and the tool behind each number.

<p align="center">
  <img src="media/showcase_stairs_walk.gif" alt="A stairs walk on the S24 Ultra: the keyframes, the solved trajectory over the live filter's, and the dense map" width="800">
</p>

<p align="center"><sub>
A 216 s walk on the S24 Ultra, from a flat down one floor by the stairs and back, drawn from what the app saves after a run. Left: the keyframes. Right: the solved trajectory (blue) over the live filter's (orange), and the dense map in grey. At the end the inset shows a 30 cm box around the start spot from the side. Against the tag sheet at the start, the live filter comes back 89 mm off, the solve with two passes under 1 mm (§3.1). People in the frames are blurred.
</sub></p>

| | |
|---|---|
| **31 of 31** | live runs on two phones close to within 1 mm at their start sheet after the whole-scan solve (desktop re-solves of the scans the phones saved, with the app's two-pass pipeline; Protocol 54, §3.3) |
| **0.63 ms** | of GPU time per frame on the Adreno 750 for the tracking kernels: image pyramid, FAST-9 corners, forward and backward KLT of 150 tracks at 640×480 (Protocol 45). The birth-patch check added since takes 3.96 ms more (§5) |
| **0 of 12** | runs with a single-frame jump in the pose, against ARCore's 10 of 12 on the same paths (Protocol 37, §4) |

## Contents

1. [The pipeline](#1-the-pipeline)
2. [Truth on a phone](#2-truth-on-a-phone)
3. [The whole-scan solve: closing the loop after the run](#3-the-whole-scan-solve-closing-the-loop-after-the-run)
4. [The live filter](#4-the-live-filter)
5. [On the phone: time and the GPU](#5-on-the-phone-time-and-the-gpu)
6. [Sensors and calibration](#6-sensors-and-calibration)
7. [Engineering](#7-engineering)
8. [What did not work](#8-what-did-not-work)
9. [Limitations and what comes next](#9-limitations-and-what-comes-next)

## 1. The pipeline

```mermaid
flowchart LR
  subgraph phone["On the phone, while the run goes (30 fps)"]
    cam["Ultrawide camera<br/>640×480, OIS/EIS off,<br/>focus locked"] --> fe["GPU front-end (Vulkan)<br/>pyramid, FAST-9, KLT,<br/>birth-patch check"]
    imu["IMU, 475 Hz<br/>uncalibrated gyro + accel"] --> filt
    fe --> filt["MSCKF filter (CPU)<br/>online t_d and extrinsics,<br/>zero-velocity updates"]
    filt --> live["live pose"]
    filt --> rec["scan recorder<br/>keyframe images, tracks,<br/>filter states"]
  end
  subgraph after["After Stop, on the phone (10–86 s on the runs measured)"]
    rec --> s1["first solve<br/>from the filter's poses"] --> srch["re-recognition search<br/>(GPU)"] --> s2["solve"]
    s2 --> pass2["second pass: landmarks and search<br/>from the solved poses, solve"] --> out["solved trajectory<br/>+ dense map"]
  end
```

One frame's path through the live part, with the time each step takes on the phone, is in [docs/pipeline.md](pipeline.md).

## 2. Truth on a phone

There is no motion capture. Each run starts and ends with the phone on the same spot, with a printed AprilTag sheet in view. A sheet does not move. So the pose of the sheet that a trajectory computes at the start and at the end should be the same, and the difference between the two is that trajectory's drift over the run: its error at closing the loop. `tools/tag_checkpoints.py` finds the still windows, solves the sheet's pose in each, and places it in each result's world.

- **What the tags resolve.** With the phone at rest 0.2–0.35 m from the sheet, the sheet's pose scatters by under 0.5 mm (ADR-0033, Session 47). The tool rounds to whole millimetres, so "0 mm" on this page means under 0.5 mm and "1 mm" means 0.5–1.5 mm, not exact values. In motion and farther away the reference is coarser, which is why the score is taken at rest.
- **What the end drift measures.** It is the error where the loop closes, at the start spot. It does not say how good the path was in between, nor its scale. §3.6 reads the error along the whole lap where a sheet stays in view.
- **The tags are truth, never input.** No tag enters the filter or the solve.
- **EuRoC MAV** (MH_01) is the external ground truth on the desktop: the same C++ core runs there.

## 3. The whole-scan solve: closing the loop after the run

The live filter keeps a few seconds of history and forgets the rest, so its error grows with the path. When the run stops, the phone solves the whole run again as one problem:
- every IMU sample;
- every track;
- a keyframe every 0.4 s;
- re-recognitions of the places the run came back to, found by aligning image patches.

How it works is in [docs/optim.md](optim.md). With two passes, the default, it takes 10–86 s on the phone for runs of 1–4 minutes (§3.4).

### 3.1 One walk, three answers

![Stairs walk: top view, height, and the last 12 s](img/showcase/stairs_walk.png)

*A 216 s walk on the S24 Ultra, from a flat down one floor by the stairs and back to the same spot. Seen from above, the three trajectories lie on top of each other. The difference is in the height at the end: the live filter puts the phone back down 70 mm too low, the solve with one pass 80 mm. With two passes the solve ends where it started. Against the tag sheet at both ends, the start sheet moves by 89 mm in the live filter's world, 81 mm in one pass and under 1 mm in two (Protocol 54).*

The animation at the top of this page is the same walk, drawn from what the app saves: the keyframes, the solved trajectory over the live filter's, and the dense map in grey as its points are first seen.

### 3.2 How it finds the start again: re-recognition by patch

![Re-recognition across 201 s](img/showcase/stairs_revisit.png)

*One keyframe pair of the same walk, 201 s apart: 106 landmarks first seen at t = 9.9 s are found again at t = 211.7 s. A landmark keeps the image patch of the keyframe that first saw it. The solved poses predict where the landmark should be in a later keyframe, and an affine alignment with a gain finds it there. A match is accepted at a correlation of 0.80 or more, with the alignment run backward ending within 1 px of its start. Most matches here are on the tag sheet, because that is where the texture is. The solve does not know it is a tag sheet: no tag identity or geometry enters it. Over the whole walk 10 942 re-recognitions are accepted, on 1898 landmarks.*

### 3.3 Every live run, not a selection

One walk proves little. These are all 31 live runs of the last week of November 2026 that kept their saved scan: 27 on the S24 Ultra, 4 on the S25 Ultra, all hand-held. The live filter is what the phone ran during the run. The one-pass and two-pass columns are the app's solve re-run on the desktop, at one commit, on what the phone saved with each run. The app ran one pass on 29 of these runs (two passes were an option until 2026-11-30) and agrees with the desktop's one pass to 2 mm on all of them. Each run is scored on the sheet it started from (Protocol 54).

![End drift of 31 live runs](img/showcase/live_scans_drift.png)

| runs | n | live filter, median (range) | solve, one pass | solve, two passes | two passes ≤ 1 mm |
|---|---|---|---|---|---|
| object scans (S24U 9, S25U 1) | 10 | 20 mm (6–24) | 0 mm (0–1) | 0 mm (0–0) | 10 of 10 |
| desk loops (S24U 3) | 3 | 29 mm (15–61) | 1 mm (0–16) | 0 mm (0–0) | 3 of 3 |
| walks through a flat (S24U 10, S25U 3) | 13 | 57 mm (16–174) | 1 mm (0–89) | 0 mm (0–1) | 13 of 13 |
| stairs walks between floors, 4–7 m of height (S24U 5) | 5 | 183 mm (89–214) | 3 mm (2–86) | 0 mm (0–1) | 5 of 5 |
| **all** | **31** | **37 mm (6–214)** | **1 mm (0–89)** | **0 mm (0–1)** | **31 of 31** |

*Desktop re-solves (Release, WSL2, commit 5b56808) of the scans the phones saved. "0 mm" means under 0.5 mm. Per-run numbers, the app's own result included: [docs/showcase/data/live_scans.csv](showcase/data/live_scans.csv).*

Reading:
- **The live filter's error grows with the path:** about 2 cm around an object, 6 cm through a flat, 18 cm on the stairs.
- **One pass closes 27 of the 31 runs to within 16 mm.** The four it leaves open (75–89 mm) are walks, two of them on the stairs. One pass predicts its search from the filter's poses. At the end of a long walk those poses are off by the drift, so the search predicts the start's landmarks 57–210 px from where they are, and finds none (ADR-0061).
- **Two passes close every run to 1 mm.** The second pass searches from poses that are already nearly closed, finds the start, and solves again. This is closure at the start spot, where the loop is tied (and where most of the re-recognitions at the end lie, §3.2); §3.6 is the evidence for the path in between. This is why two passes are the app's default since 2026-11-30.

### 3.4 Time on the phone

<p align="center">
  <img src="media/showcase_phone_run.gif" alt="The app on the S24 Ultra: a live stairs walk, the solve after Stop with its progress line, then the run viewer" width="288">
</p>

<p align="center"><sub>
The release candidate on the S24 Ultra (1.1.0-rc1, 2026-12-02): a 112 s walk down the stairs and back, live, with the camera's tracks, the trajectory and the map as they are built. After Stop, the two-pass solve with its progress line (done in 16.8 s), then the run viewer with the solved trajectory. Against the tag sheet at the start, the live filter comes back 70 mm off and the solve under 0.5 mm. Screen recording at 5× speed, the phone's status and navigation bars cropped.
</sub></p>

The solve runs on the phone after Stop, while the user waits. On the S24 Ultra (Session 68's runs, Protocol 54):

| run | length | keyframes | one pass, in the app | two passes, on the phone |
|---|---|---|---|---|
| desk loop | 80 s | 197 | 4.8 s | 9.9 s |
| desk loop | 92 s | 220 | 7.1 s | 11.4 s |
| walk | 81 s | 190 | 5.6 s | 11.1 s |
| stairs walk | 142 s | 357 | 16.0 s | 31.1 s |
| walk | 200 s | 482 | 32.1 s | 53.0 s |
| stairs walk | 216 s | 530 | 35.2 s | 46.5 s |
| object scan | 112 s | 284 | 52.7 s | 70.5 s |
| object scan | 95 s | 243 | 59.0 s | 85.5 s |

*One pass: the app's own timing after the live run, release build of d584453. Two passes: `pocketvio_batch` built for arm64 with the GPU search, from the same saved scans, 36a4634, median of two runs. On the phone the search runs on the Adreno 750 (ADR-0053) and the factorisation on 6 threads (ADR-0055).*

Object scans cost the most for their length. Around an object every keyframe sees the same landmarks again. The two object scans above align 260 000–340 000 candidates and accept 46 000–51 000 re-recognitions, against 100 000–130 000 and 5 000–13 000 on the two longest walks. Each accepted re-recognition couples keyframes far apart in time, which fills in the reduced system the solver factorises.

### 3.5 The dense map

After the solve, every track of every frame (not only the keyframes) is triangulated on the solved trajectory, with the rolling shutter's pose per image row, and kept only if its views agree (ADR-0059). The app draws it in its run viewer.

![The apartment walk's dense map from above](img/showcase/apartment_map.png)

*The 200 s apartment walk of §3.3, from above: the points 0.4 to 2.2 m above the start spot, which is on the floor, shaded with the grey of the keyframe that first saw them, with the two-pass trajectory (`pocketvio_batch --scan-passes 2 --dense-map` on the run's saved scan, Protocol 54). The walls and furniture of the flat appear as lines. The map is a by-product of the solve; it is not a reconstruction method of its own.*

![The apartment walk](media/showcase_apartment_walk.gif)

### 3.6 Along the whole lap, not only at its end

The end drift says how well a loop closes, not how good the path was in between. On the close-range laps of Session 46, a tag sheet is in view through most of the lap, so the error can be read frame by frame. Across the viewing ray, where the tags resolve a millimetre, it is the RMS over the whole lap (ADR-0033, Session 47; S24 Ultra; the desktop tool of that session, `pocketvio_batch --revisit`):

| | live filter (replay) | batch, no re-recognition | batch with re-recognition |
|---|---|---|---|
| table laps, median of 12 | 10.1 mm | 10.5 mm | **0.65 mm** |
| laps around an object, median of 4 | 11.1 mm | 8.0 mm | **0.95 mm** |

*Thirteen of the sixteen solves agree with the sheet to 0.5–1.0 mm over the whole lap. With the tracker of that session a batch solve without re-recognition was no better than the filter; with the birth-patch check adopted since (ADR-0039) it is closer than the filter (1.43 against 6.33 mm, mean of the table laps; ADR-0049), and re-recognition still takes most of the rest (0.50 mm).*

### 3.7 Against external ground truth: EuRoC MH_01

The phones have no ground truth along the path. EuRoC's MH_01 does: a MAV flown through a machine hall, its position measured by a laser tracker. The same core runs the filter and the solve on it, on the desktop (Protocol 55; Release, GCC 13.3, WSL2, 766e4a2).

| | ATE after a whole-run fit of yaw and translation: RMSE / max | path scale |
|---|---|---|
| live filter | 0.132 / 0.313 m | 1.010 |
| batch without re-recognition | 0.202 / 0.537 m | 1.025 |
| solve, one pass | 0.017 / 0.038 m | 1.002 |
| solve, two passes | **0.015** / 0.035 m | 1.002 |

*One sequence, one run each. The profile's IMU noise was fitted on residuals against the truth of MH_01 and two other sequences (Protocol 12), which flatters every row equally. Aligned only at the filter's initialisation, the measure the project has used since Phase 4, the filter reads 0.214 m and the solves 0.13–0.14 m: almost all of the solves' figure there is a single angle of 1° taken from one sample of the truth's attitude.*

Without re-recognition the batch is worse than the filter here. With it, the solve follows the flight to 1.5 cm RMSE. Against the truth's attitude every result, the solves too, drifts 3.4–3.9° in yaw over the flight. A check of each attitude against the truth's positions (the IMU's acceleration turned by the attitude, against the positions' second derivative) suggests that most of this is the truth's attitude turning against its own positions. Six windows on one sequence, and the cause is not resolved; yaw is not judged on this sequence (Protocol 55, reading 4).

## 4. The live filter

During the run, the pose comes from a multi-state constraint Kalman filter (MSCKF): the IMU drives the state at 475 Hz, and each camera frame updates it with the tracks that have ended, over a sliding window of eleven past poses. It is odometry. It keeps no map, so its error grows with the path, and it cannot jump. Its results, against the tags at the ends of each run unless the row says otherwise. The first and the last row are the current filter; the others were measured on builds up to 1.0.0, before the filter changes listed in the changelog (desktop replays of logged runs, or live runs; each row's protocol is in [results.md](results.md)).

| run | result | protocol |
|---|---|---|
| the 20 reference loops of both phones (walked loops, and two table loops on the S24 Ultra), desktop replays at the current baseline | 0.065 m (S24 Ultra) and 0.062 m (S25 Ultra) median end error | ADR-0058 |
| stairs loop, two floors up and down, 117 s, 43 m (S24 Ultra) | 0.29 m at the end (0.68 % of the path), 0.23° attitude | 43 |
| the same stairs, 85 s, 44 m (S25 Ultra) | 0.22 m (0.49 %) | 46 |
| walked room loops of 6.5 m (S24 Ultra, 6 live runs, replayed on the desktop) | 0.058 m median | 31 |
| ten logged loops (S25 Ultra), desktop replay | 0.055 m median | 34 |
| ten minutes at rest, zero-flow anchor (against the start spot) | 1.0 cm (S24 Ultra), 1.3 cm (S25 Ultra) | 14, 17 |
| EuRoC MH_01 (against its ground truth) | ATE 0.214 m at initialisation (0.132 m after a whole-run fit) | 55 |

<p align="center">
  <img src="media/phone_live.gif" alt="The live run screen on the S24 Ultra on the stairs" width="300">
  &nbsp;
  <img src="media/phone_viewer.gif" alt="The run viewer on the S24 Ultra: trajectory and map of the stairs loop coloured by height" width="300">
</p>

<p align="center"><sub>The S24 Ultra on the stairs loop of Protocol 43: the run screen live (camera with tracks, trajectory, map) and the run viewer afterwards. Screen recordings, cropped.</sub></p>

**Against ARCore** (Protocol 37, S24 Ultra, the same paths and spot, interleaved, 24 runs):

| | ARCore | pocketvio |
|---|---|---|
| walked loops (6 pairs), end error median | **0.004 m / 0.2°** | 0.116 m / 0.4° |
| fast hand spins, 10–17 rad/s (5 pairs) | 0.459 m / 93.1° | **0.048 m / 1.1°** |
| runs with a single-frame jump (a step implying > 3 m/s) | 10 of 12 | **0 of 12** |

ARCore wins the loops through its map: it relocalises onto its start, and its pose steps 12–27 cm in one frame doing so. On fast spins it snaps onto a wrong place in its map and reports tracking throughout. The live filter cannot jump, and ends at 1–1.5 % of the path. The whole-scan solve of §3 is how pocketvio closes a loop, after the run.

**Fast rotation.** A hand spin used to make the filter run away: 38.8 m after one spin of the S24 Ultra. The fix was to model the gyroscope's noise as growing with the rotation rate, its coefficient chosen by replaying the spins and loops (ADR-0023). The story, for a reader new to the field: [case-study-spin-runaway.md](case-study-spin-runaway.md).

**Where it is weakest.**
- **Height on stairs:** on the S24 Ultra stairs runs the filter under-read the climbs by 3.5–5.3 % against a tape and a laser rangefinder (Protocol 43 reading 6). The cause is open; on the lower flight of both phones it may be the reference as much as the filter (Protocol 46).
- **Consistency:** its covariance is too small, position NEES 4–7 times the expected value on EuRoC. The accuracy holds; the uncertainty it reports does not.

## 5. On the phone: time and the GPU

Every Vulkan compute stage has a scalar C++ reference in the same module and a test that compares the two. The GPU path is an optimisation, never the only path.

| stage (S24 Ultra unless named) | time | protocol |
|---|---|---|
| front-end kernels per 640×480 frame: pyramid, FAST-9, KLT forward and backward of 150 tracks | **0.63 ms** of GPU time (Adreno 750), **0.53 ms** (Adreno 830, S25 Ultra) | 45 |
| the same tracks against the CPU reference, 3504 frames | within 0.014 px until frame 154, where one track is kept by one and dropped by the other; the end error against the tags is then 0.295 against 0.293 m, the two end positions 6.1 cm apart. Byte-identical tracks on the two GPUs | 45 |
| birth-patch check of every track, per frame | 3.96 ms median, 5.18 ms p99 (Adreno 750) | ADR-0053 |
| filter per frame | 1.2 ms of arithmetic on either phone; 3.7–5.4 ms median live (two stairs runs) | 45 |
| frame time to pose available, live | about 55–60 ms, of which 44 ms is the camera pipeline before the image reaches the app | [pipeline](pipeline.md) |
| re-recognition search of one scan, GPU against CPU | 7.1 s wall (6.6 s of GPU) against 55 s on one CPU thread and 20 s on eight | ADR-0053 |
| second solve of one scan, blocked Cholesky on 6 threads against row by row | 35.4 s against 71.4 s, the same bits on every thread count | ADR-0055 |
| the whole solve, eight runs of 80–216 s: one pass in the app after Stop / two passes by `pocketvio_batch` on the phone | 4.8–59 s / 9.9–86 s | 54 |

The page [pipeline.md](pipeline.md) follows one frame from exposure to the pose on the screen, with the cost of every step.

**Two lessons from the Adreno 750.**
- **SPIR-V is pinned to 1.5.** With glslc's default SPIR-V 1.6 the driver ran the 2-D kernels wrongly, finding 24 instead of about 1900 corners per frame; the trigger is `LocalSizeId`, as far as a disassembly diff can show (ADR-0054).
- **Scratch memory.** A small solve unrolled in registers spilled to scratch memory. Rewriting it to keep its triangle in shared memory took the re-recognition search from 23.4 to 6.6 s and the birth-patch check from 5.6 to 4.0 ms, with byte-identical outputs (ADR-0053).

## 6. Sensors and calibration

pocketvio reads the phone's raw sensors and calibrates them itself; Android's fused outputs never enter the filter.

- **The IMU.** Both phones carry an STM LSM6DSV, delivered at 475 Hz (S24 Ultra) and 471.7 Hz (S25 Ultra) over the event queue, with no drops; neither phone offers the direct-report channel (Protocol 1). Noise from multi-hour Allan variance: gyro 5.2e-5 rad/s/√Hz, accelerometer 4.7e-4 m/s²/√Hz on the S24 Ultra (sensor_characterization.md).
- **Time.** The camera–IMU time offset is +0.5 to +0.9 ms on the S24 Ultra and +0.26 ms on the S25 Ultra (Protocol 3), and the filter keeps estimating it.
- **The accelerometer against the gyroscope.** A six-position fit found the accelerometer's axes rotated by 5–8 mrad against the gyroscope's. Corrected at the boundary, the S25 Ultra's six Session 25 loops end 0.071 m from the tags, against 0.095 m with the accelerometer-bias model it replaced; on its ten older loops the median moved from 0.046 to 0.055 m and the mean from 0.065 to 0.053 m (ADR-0026, Protocol 34).
- **On the phone, with no OpenCV.** The six-position IMU fit and the camera calibration run in C++ in the core and in a guided on-device wizard. On identical corners the solver matches OpenCV's; end to end the focal lengths differ by 0.2–0.3 % (Protocols 38–39). The S24 Ultra's shipped camera profile comes from the wizard (Protocol 42).
- **Raw streams, fixed optics.** OIS and EIS are off in every capture request, the focus is locked, and the camera is the ultrawide, which has no OIS. A frame's time is the middle of its exposure at the centre row, and the rolling shutter's 11.1 ms readout is modelled per row in the solve.

## 7. Engineering

- **Desktop first.** One C++20 core for desktop and phone. Every algorithm builds and is tested on Linux with no phone, Vulkan or Android: 312 unit tests, 328 with the Vulkan kernels (on the desktop's software Vulkan).
- **Deterministic.** Given the same log, the filter and the solve give the same bits on every run. No wall-clock reads inside the estimator; time comes from the data. The arm64 build on the phone reproduces the desktop replay of MH_01 to the last printed digit (Protocol 14). The solve gives the same bits on any number of threads (ADR-0055).
- **Reference replays.** 27 logged runs are replayed before and after every estimator change. A change is adopted with a new named baseline, kept as an option, or written up as a negative result; bug fixes are adopted regardless.
- **Its own code in production.** The solver (Levenberg–Marquardt, Schur complement, blocked envelope Cholesky), the feature detector and tracker, the patch re-recognition and both calibrations are written in the project, on Eigen. No Ceres, no OpenCV, no third-party feature code on the phone. Permissive licences only, with one documented exception: ARCore, in a separate comparison build (ADR-0028).
- **A library for other apps.** The live pipeline and the solve are an Android library with a Kotlin and a C API (ADR-0052, `android/runtime`).
- **Measured, not asserted.** Every number names its protocol, and the protocols name the device, the build and the commit. The results that did not hold are written up, as below.

## 8. What did not work

Each of these was measured, and kept as an option or dropped. The decision records hold the numbers.

| tried | result | where |
|---|---|---|
| the batch solve without re-recognition | worse than the filter on MH_01 (0.202 against 0.132 m); on the close-range laps no better with the older tracker, closer with the birth-patch check (§3.6) | Protocol 55, ADR-0049 |
| a gyro-bias model against the phone's temperature | the bias does follow the skin temperature, but compensating it did not improve the end yaw on four laps | ADR-0035 |
| a second solve that only corrects the first | not adopted; the full second solve stays | ADR-0045 |
| the birth-patch check's warp as a depth factor in the solve | the warps do not tell a wrong scale from the right one; the solve did not converge on real logs | ADR-0046 |
| a stack of reference patches per track, one per octave of scale | longer tracks, but not better overall, and worse on the rendered lap with truth; opt-in | ADR-0047 |
| a chained 15 s smoother, a candidate for a live optimiser | beats the filter on every log and reads the stairs' height best, but loses heading at its handovers, and no marginalisation prior was best everywhere; opt-in, a 2.0 design question | ADR-0048, ADR-0049 |
| holding the rotation at rest in the solve | fixed the S25 Ultra's heading but broke S24 Ultra walks, where a phone held still in the hand turns slowly; gated, then opt-in | ADR-0033, Session 56 |
| a looser gyro bias random walk (×10–×100) | the reference loops' end yaw improves, but not on held-out S24 Ultra loops (0.38 → 0.39° at ×30); on the S25 Ultra's held-out loops the yaw improves and the end error gets worse on all six; MH_01 0.214 → 0.338 m | ADR-0058 (Session 63) |
| reordering the solve's matrix to shrink its envelope | not faster on the scans measured; opt-in | ADR-0057 |
| one pass of the solve on walks | four of 31 runs (walks, two of them on the stairs) left 75–89 mm open; hence two passes | ADR-0061, Protocol 54 |

## 9. Limitations and what comes next

- **The live pose is the filter's.** Loops close after the run (on the S24 Ultra 4.8–59 s for one pass in the app, 9.9–86 s for two passes measured with `pocketvio_batch` on the phone); while the run goes, the error grows with the path. No map is kept from one run to the next.
- **The middle of a phone run has no reference.** The tags see the start and the end. Along the path the measurements are the close-range laps with a sheet in view (§3.6), the rendered laps with known truth (ADR-0037), and MH_01 (§3.7).
- **Two phones, one IMU.** Both phones carry the same IMU and Samsung's camera stack. Another phone gets a generated profile (ADR-0032); a third phone has not been tried.
- **Monocular, static start.** The filter initialises at rest. Seconds of fast rotation with no usable features are carried by the IMU alone.
- **The filter's uncertainty is too small** (§4).

**Next: 2.0.0, the online version** (ADR-0033 Stage C): a map kept between runs, with re-recognition and relocalisation while the run goes. Its design is not decided yet; it gets its own decision record. ADR-0033 also plans a second linear solver behind the same interface, a matrix-free preconditioned conjugate gradient, as the CPU reference of a possible Vulkan solver.
