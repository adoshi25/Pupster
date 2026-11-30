# Flying Pupper handoff

Last updated 2026-11-29, late evening. This file is everything a new agent (or person) needs to pick the work up with no other context. Read it top to bottom once. Then `flight_stack/STATUS.md` has the hardware lab log, `DECISIONS.md` the reasoning behind every number, and `ASSUMPTIONS.md` what we believe about ArduPilot and how sure we are.

## 1. What the project is

Pupper is a small quadruped robot (Stanford CS 123, Raspberry Pi, Gemini Live voice agent). It is attached under a quad drone. Gemini can ask for one short hop: arm, climb to 0.5 m, hold up to 5 s, land, disarm.

A **supervisor** program on Pupper's Pi turns that request into MAVLink commands for the drone's ArduPilot flight controller (FC). It only ever:
- overrides the throttle channel (ch3);
- switches the FC to LAND;
- arms on the ground, and sends a backup disarm after landing.

A **human safety pilot** with a transmitter is always in charge:
- an **authority switch** (RC option 46, RC Override Enable) must be flipped on before the supervisor can do anything, and flipping it off takes control back at once;
- a **kill switch** (RC option 31, Motor Emergency Stop);
- the **mode switch**: if anyone moves it, the supervisor goes PASSIVE and sends nothing but heartbeats for the rest of the flight.

## 2. Where everything is

Local laptop (macOS, user `tamuraloaner`): `~/flying_pupper/` (call it ROOT). The home folder itself is a git repo: don't commit there.

| Path | What |
|---|---|
| `ROOT/flight_stack/` | Drone-side code, its own git repo (branch main) |
| `ROOT/gemini_pupper_work/` | Copy of the course repo with our Pupper-side changes, its own git repo |
| `ROOT/reference/gemini_pupper/` | Pristine course repo. Don't touch |
| `ROOT/ardupilot/` | ArduPilot Copter-4.7.3 shallow clone, SITL built at `build/sitl/bin/arducopter` (1.4 GB, not in git). Build venv: `ROOT/.venv-ardupilot` |
| `ROOT/DECISIONS.md`, `ASSUMPTIONS.md`, `PROGRESS.md`, `LAB_PLAN.md`, `context/` (CONTEXT, DESIGN, PLAN), `START_HERE*.md`, `MORNING_REPORT.md` | Planning and records (copied into the GitHub branch under `flight_stack/docs/project/`) |
| `ROOT/TRAIN_*`, `payload*.py`, `train_drone.py`, `runs_v2/`, `policies/`, `.wandb_key` | Someone else's training work. Not part of this project. Never commit or push `.wandb_key` |

GitHub: https://github.com/adoshi25/gemini_pupper, branch **`flying-pupper`** (not main). It is the course repo's main plus our commits, plus `flight_stack/` (merged with history), plus the docs. Push updates there. Opening a PR to main is the user's call.

Inside `flight_stack/`:

| Path | What |
|---|---|
| `flight/supervisor.py` | State machine: DISCONNECTED → CONNECTED → READY → WAIT_AUTHORITY → ARMING → CLIMB → HOLD → LANDING → LANDED, plus PASSIVE and FAULT |
| `flight/envelope.py` | Every preflight and in-flight check (pure functions) |
| `flight/link.py` | MAVLink link. Override whitelist is ch3 only; no parameter-write function at all |
| `flight/config.py` | Every limit (all marked PROPOSAL or "fixed:") |
| `flight/fake_vehicle.py`, `sim.py`, `scenarios.py` | Fake ArduPilot and 13 scenarios on simulated time (fast tests) |
| `flight/service.py` | Local HTTP API (127.0.0.1, bearer token in `run/service.json`) |
| `flight/hw/` | Hardware tools, all opt-in with a mode flag: `serial_transport.py`, `inventory.py` (read-only), `param_dump.py` (read-only), `rc_listen.py` (read-only, new) |
| `flight/sitl/` | SITL harness (new): `process.py` (starts/stops our own SITL), `params.py` (the ONLY parameter-write code, refuses anything but our SITL), `harness.py`, `scenarios.py`, `flying_pupper_6s.json` (6S frame model), `sitl_defaults_4.7.3.parm` |
| `flight/params/` | `safety_params.yaml` (the checklist, 42 entries), `check.py` (golden-file check), `propose.py`, `safety.py` |
| `params/live_lab1.parm` | All 1100 parameters read from the real board in lab 1 |
| `params/proposed.parm` | 25 proposed changes for the real board. NOT loaded yet |
| `docs/` | Test cards (lift, hover, hop), `flight_pose_options.md`, `prompt_flight_safety_points.md` (N8) |
| `integration/` | Patches against the course repo, with the apply order in `integration/README.md` |
| `RESULTS.md` / `RESULTS_SITL.md` | Scenario results: fake vehicle / real ArduPilot SITL |
| `STATUS.md` | Lab-session-1 log |

In `gemini_pupper_work/`:
- `lab/part7_flight.py`: Gemini tools `flight_status`, `hop`, `land`, plus the Pupper battery check;
- `robot/robot_api.py`: interlocks, FOR TA REVIEW;
- `robot/flight_guard.py` and `robot/stop.sh` (new): stop lands the drone first, or refuses while it's armed;
- tests: `robot/test_flight_tools.py`, `robot/test_flight_guard.py`.

## 3. Safety rules (never weaken these)

From CONTEXT.md, LAB_PLAN.md and the night-2 rules:
1. **Hardware state:** props off for all bench work. Confirm "props off" again before anything that powers the ESCs. Nothing with props on in the lab.
2. **Read-only commands** run on hardware only after the student OKs each one, and you say what it sends first. Examples: listing devices, inventory, param dump, RC listener.
3. **Board-changing actions are the student's.** Flashing, loading or writing parameters, calibrating, CLI, arming, motor tests: the student does them, or OKs that exact command. Claude never writes parameters to hardware.
4. **Parameter writes in code** go only to a SITL process our code started, through `flight/sitl/params.py`, which checks that.
5. **One program on the FC port at a time.** It's opened exclusively, never scanned for, and network URLs are refused.
6. **Hardware tools need an explicit mode flag:** `--props-off-battery-unplugged`, `--props-off-battery-in`, or `--supervised-flight-test` (only during a real supervised flight test).
7. **The supervisor only touches the throttle.** The pilot's switches always win. Never send forced arm (21196/2989). Flight termination needs an explicit keyword that nothing passes.
8. **Pupper's Pi:** work only in `~/flight_stack`, with a venv there. Don't start or stop the robot stack, move the legs, or change robot software unless asked. No sudo (the student runs it). SSH commands non-interactive only. Nothing left running.
9. **Secrets:** no secrets in files or commits. The Pi password was given once in chat; it is not stored anywhere and must never be written down. SSH uses the laptop's key.
10. **Limits:** never loosen a check or limit to make a test pass. If something real disagrees with the fake, fix the fake or the supervisor to match reality.
11. **Git:** commit only in `flight_stack/` and `gemini_pupper_work/`. Record lab work in `flight_stack/STATUS.md` and commit at each checkpoint.
12. **Replies:** the user wants plain, human replies. No em dashes, no bold-label bullet lists, no "let me know" closers.

## 4. Hardware facts (verified)

**Flight controller.**
- Radiolink F405 running ArduCopter **4.7.3** (board id 1417). It was already ArduPilot, not Betaflight, so the flash steps were skipped.
- USB on the Pi: `/dev/serial/by-id/usb-ArduPilot_RadiolinkF405_360034001151353235333332-if00` (ttyACM0).
- USB on the laptop: `/dev/cu.usbmodem101`.

**Drone battery.** 5200 mAh, 100C, 6S (22.2 V nominal, 25.2 V full). The board already had `BATT_CAPACITY` 5200 and `BATT_MONITOR` 4.

**Sensors.**
- Gyro, accelerometer and barometer: always present.
- GPS: on the GPS socket (UART5 = SERIAL5, `GPS1_TYPE` auto). Detected 2026-11-29 (light on, USB power), with no fix indoors.
- Compass: reported present in that run, but the live dump says `COMPASS_ENABLE` 0. It's probably inside the GPS module. Check in QGC.
- Receiver: SERIAL2 (RC input), powered only with the battery in. One reading: 16 channels `[1519, 1511, 1031, 1512, 1025, 1025, 1515, 1515]`, rssi 255 (unknown). Not known whether the transmitter was linked.

**Board settings as found.**
- Mode switch on **ch6** (`FLTMODE_CH` 6). Our code still assumes mode ch5, kill ch6, authority ch7: not settled.
- `FRAME_TYPE` 18 (BetaFlightX reversed), keep it. DShot300.
- Logging off. `ARMING_SKIPCHK` 1028.
- `FS_OPTIONS` 16 and `FENCE_MARGIN` 2. Both are dangerous with our setup (section 6).

**Pupper's Pi.**
- `pi@10.5.6.36` (hostname pupper7), Python 3.11, key-based SSH from the laptop.
- `~/flight_stack` is synced with rsync, excluding `.venv`, caches, logs, `run`, `*.token` and `.git`. It has a `.venv`.
- Late in the session the Pi stopped answering at that IP. Ask the user for the current address. Don't scan the network.
- ModemManager is active on the Pi; the student can disable it.

**Pupper battery.** Read by the monorepo's `check_batt_voltage.py`. Its percentage assumes 5 cells, so the code uses the voltage instead (minimum 17.5 V).

**New physical change (user, end of session): the drone battery is now under Pupper.**

The user's description, plus photos IMG_2904/2905/2906 (HEIC in the user's ~/Downloads):
- The 5200 mAh 6S pack (Ovonic 5200mAh 6S 100C, XT90) lies flat under Pupper's belly. It runs lengthwise from where the head starts to where the back starts to curve.
- It's held by two wraps of red 3M VHB tape around Pupper's body. No tray or case.
- The drone frame sits on four carbon standoffs on a 3D-printed plate, straight over the middle of Pupper. Props are well above Pupper.
- The XT90 lead and the balance lead come out at the rear, at ground level under Pupper's back. The lead runs up the left side to the drone, taped. The XT90 looks reachable from behind, low down.

What the photos show that matters:
- With Pupper sitting (legs folded), the bottom of the pack is at table level. In the back view it sits on the table. So when sitting, **the LiPo carries load and is the lowest point**, roughly level with the feet.
- So anything that lowers Pupper's body puts its weight, and the drone's, on the pack:
  - relaxing the legs;
  - `stop.sh`, the e-stop or the tilt e-stop;
  - a motor fault or a robot stack crash;
  - landing in a folded pose.

Pack specs (from the Ovonic product page, screenshot sent by the user):
- 6S 5200 mAh LiPo, 22.2 V nominal;
- 100C continuous, 150C burst;
- XT90 and AS150 plug;
- 140 × 55 × 43 mm (length ±5, width ±2, height ±2);
- **732 g** (±20 g).

What that means here:
- The pack hangs **43 mm** below Pupper's belly. In the standing flight pose, Pupper's feet need clearly more than 43 mm of room under the belly, plus leg flex on landing.
- The 732 g is a large share of the flying weight. Still needed: total flying weight (drone + Pupper + pack), to replace the 3 kg guess in the SITL model and re-check the flight-time estimate.

Software implications, none acted on yet (see step 1 in section 7):
- **Flight pose:** it must be a standing pose with the feet clearly below the pack, so the feet touch first and the legs can flex on landing without the pack hitting the ground.
- **Preflight altitude zero:** take off from the same pose the drone lands in. Otherwise the supervisor's altitude offset (preflight zero) is wrong by the difference.
- **Leg relax:** while a pack is fitted, any leg relax crushes the LiPo. Needs a TA or team decision, e.g. a rigid tray or skid that takes the weight, or stop and e-stop holding a standing pose instead of relaxing.
- **Mass and centre of gravity:** the low, spread mass changes hover throttle, the flight-time estimate, the SITL model mass (currently a 3 kg guess) and possibly attitude tuning. The tethered hover should check for oscillation.
- **Test cards:** need a clearance check and a pack inspection after every landing (no dents, no puffing, tape intact).

## 5. What has been done

**Night 1 (no hardware).**
- Supervisor, link, envelope, fake vehicle, local service, demos, read-only inventory, safety parameter list and checker, Gemini tools, robot interlocks.
- 13 failure scenarios, each with GPS off and on, on the fake.

**Night 2.**
- **N1:** baseline.
- **N2:** battery logic, later re-derived for the 5200 pack.
- **N3:** link liveness. ATTITUDE no older than 0.3 s; heartbeat limit 2.5 s in flight and 1.5 s preflight; PASSIVE on mode-switch movement.
- **N4:** serial transport.
- **N5:** Pupper battery check in `hop` (part 1); the `stop.sh` guard (part 2, this session).
- **N6:** flight pose research.
- **N7:** test cards.
- **N8:** Gemini prompt safety points (this session). `prompt.md` itself is the student's TODO; we didn't edit it.
- **N9:** SITL (this session, section 6).

**Battery numbers** (DECISIONS D-bat-6..9; all proposals):
- arm at 4.0 V/cell or more, resting;
- land at 70% used (3640 mAh), or under 3.5 V/cell for more than 1 s, or at 3.3 V/cell;
- at most 180 s armed per pack;
- a hop needs 200 mAh and 30 s left;
- ArduPilot backup: `BATT_LOW_MAH` 1300, `BATT_CRT_MAH` 780, `BATT_ARM_MAH` 1700, `BATT_ARM_VOLT` 24.0, `BATT_FS_VOLTSRC` 1;
- estimate: 4.9 to 5.5 min of hover. A 3 s hop is about 90 mAh. The estimate was made before the battery moved under Pupper.

**Lab session 1 (student present).**
- Code onto the Pi, tests pass there.
- FC identified.
- Inventory run three times.
- Full read-only parameter dump.
- `safety_params.yaml` fixed for 4.7.3 names and units.
- `propose.py` written, and `proposed.parm` produced.
- Nothing written to the board, ever.

**This session's other work.**
- Pushed the branch.
- Read-only RC listener `flight/hw/rc_listen.py`. It sends only RC_CHANNELS read requests, through the inventory's guarded writer.
- Patches regenerated: `pupper_battery.patch` and `stop_guard.patch`. All four apply cleanly to the reference repo in order.

**Tests now.**
- flight_stack: **367 pass** (`cd flight_stack && .venv/bin/python -m pytest -q flight/tests`, about 16 s).
- `gemini_pupper_work`: `python3 lab/test.py robot` 36/36, `python3 robot/test_flight_tools.py` 42/42, `python3 robot/test_flight_guard.py` 13/13.
- SITL: **21 of 26** runs pass (`RESULTS_SITL.md`).

## 6. SITL: what real ArduPilot code taught us

How to run: `cd flight_stack && PYTHONPATH=. .venv/bin/python -m flight.sitl.scenarios`. It runs all 26, four SITL instances in parallel, takes about 10 min, and rewrites `RESULTS_SITL.md`. Pass scenario names to run a subset, e.g. `... scenarios full_hop radio_loss`.

How the harness works:
- SITL runs from a temp dir with `--wipe`.
- Parameters come from defaults files: `copter.parm` plus the safety list mapped to SITL's names, plus `SITL_OVERRIDES` in `harness.py`.
- SERIAL0 goes to the supervisor over UDP; SERIAL1 goes to the observer/param helper.
- The pilot's transmitter feeds SITL's RC input on UDP 5501+10·instance (16 × uint16).
- Ground truth comes from SIM_STATE.

Bugs and wrong beliefs SITL found that the fake missed. Each would have hit the real board.
1. **Parameter names.** The supervisor asked only for old names (`SYSID_MYGCS`...). 4.7 answers only the new ones, so preflight could never pass. Fixed: `request_names()` asks for both.
2. **Lost parameter replies.** One burst of reads at connect lost replies, which blocked preflight forever. Fixed: bounded re-requests of the missing ones.
3. **Arming right after boot.** It fails ("Accels inconsistent"), and the supervisor went to FAULT. Fixed: preflight waits for ArduPilot's own pre-arm (SYS_STATUS PREARM_CHECK bit).
4. **Fence avoidance.** AC_Avoid stops climbs at `FENCE_ALT_MAX − FENCE_MARGIN`. With a 2 m fence and the default 2 m margin, ArduPilot **will not climb at all**. Fixed: `FENCE_MARGIN` 1.0 (the documented minimum), so the hard stop is at 1.0 m. The fake now models this.
5. **GCS failsafe.** `FS_OPTIONS` defaults to 16 ("continue in pilot-controlled modes on GCS failsafe"), so if the supervisor dies, ArduPilot **doesn't land**. Fixed: `FS_OPTIONS` 0. The fake models this. With it set, LAND comes 2.0 to 2.3 s after the supervisor dies.
6. **SITL physics.** Thrust scales with battery voltage over the model's maxVoltage. A 6S voltage on the default 3S model meant 4× thrust (it climbed to 25 m). Fixed with `flying_pupper_6s.json`. This is SITL-only, but it explains odd results if someone changes the model.

Fixes 4 and 5 are in `proposed.parm`. Fixes 1 to 3 are in the supervisor.

**Open safety item, top priority: radio loss is invisible while the supervisor overrides.**
- ArduPilot's `RC_Channels::read_input()` (libraries/RC_Channel/RC_Channels.cpp, about line 87) treats every new MAVLink override as fresh radio input (`has_new_overrides`). So `RC_FS_TIMEOUT` never runs out, ArduPilot's radio failsafe never fires, and SYS_STATUS keeps reporting the receiver healthy.
- RC_CHANNELS keeps arriving with frozen values, so the supervisor's own "RC link stale" check doesn't fire either.
- In SITL the hop just finished normally while the pilot had no radio. Assumption A25 is refuted, in the unsafe direction.
- Consequence: during a hop, if the pilot's radio dies, nobody can take over until the hop ends and LAND disarms it (about 10 s at most, since the supervisor still lands). And the supervisor can no longer see the authority or kill switches change.
- Ideas to evaluate:
  - detect "frozen" RC (no channel changes, but a real receiver jitters a microsecond or two; check on hardware);
  - RSSI or link-quality from the receiver, if its protocol reports it (rssi was 255 = unknown in lab 1);
  - a receiver that outputs failsafe values (e.g. throttle low or a channel to a set value) instead of holding last values, so a failsafe-value channel becomes the signal;
  - shorter hops, so the window stays small.
- The `radio_loss` SITL scenario is the test for any fix.

**Other SITL failures (scenario injection, not proven supervisor bugs).**
- `baro_bad`: disabling both SITL baros didn't make EKF or SYS_STATUS unhealthy within 5 s. Try `SIM_BARO_GLITCH` or a freeze, or check how EKF3 reports it.
- `wind_drift_uncorrected` (GPS on): 4 m/s SIM wind moved the 3 kg model only 0.3 m during a hop, so the 3 m GPS drift check had nothing to catch. Needs stronger wind or turbulence.

**Assumptions settled** (full table at the end of `ASSUMPTIONS.md`).
- Confirmed: A1, A2, A4, A5/A27 (pilot's throttle back 0.13 to 0.16 s after authority off), A8/A9 renames, A10 (with the fence catch), A11, A13, A26 (RC_CHANNELS shows the *overridden* value), A28 (4 Hz heartbeat honoured, 0.247 s period).
- Refuted: A7 (FS_OPTIONS), A25 (radio failsafe masked).
- Partly: A6, A12 (land-disarm with the stick centred and no override not tested), A20, A30.
- Not tested: A3, A23, A24.

## 7. Next steps, in order

1. **Battery-under-Pupper arrangement** (asked the user for specifics; waiting). Things that depend on it:
   - **The big one:** anything that relaxes Pupper's legs (`stop.sh`, e-stop, tilt e-stop, motor fault, robot stack crash) drops Pupper's body onto the LiPo, even when disarmed. Fire risk. Needs a team or TA decision, e.g. a rigid stand or case that takes the weight, or never relaxing the legs with a pack fitted.
   - Landing clearance under load, and which leg pose is used in flight. The `flight_pose_controller` choice is still open; sitting may be wrong.
   - Total mass and a lower centre of gravity. This changes hover throttle, the flight-time estimate, the SITL model mass (3 kg guess) and possibly the attitude tuning. The tethered hover should look for oscillation.
   - Whether someone can reach the battery connector to pull it at once (the test cards assume they can).
   - Known from the photos (section 4): flat under the belly, VHB tape, the pack touches the table when Pupper sits, XT90 at the rear near the ground.
   - Pack: 140 × 55 × 43 mm, 732 g (section 4).
   - Still needed from the user: total flying weight, clearance under the pack in Pupper's standing pose, and the TA decision on leg relax.
2. **Fix or mitigate the radio-loss masking** (section 6), and test with `radio_loss` in SITL.
3. **Map the transmitter switches.**
   - Setup: battery in, props off, transmitter on.
   - With the student's OK, run `.venv/bin/python -m flight.hw.rc_listen --port /dev/cu.usbmodem101 --props-off-battery-in --seconds 30` (or the Pi port), while the student flips one switch at a time.
   - Then set `RC6_OPTION`, `RC7_OPTION` and `FLTMODE_CH` in `safety_params.yaml`, and `mode_channel`, `kill_channel` and `authority_channel` in `flight/config.py`.
   - Regenerate with `python -m flight.params.propose params/live_lab1.parm params/proposed.parm`, keep the tests green, and re-run SITL.
4. **The student loads `proposed.parm`** in QGroundControl, reviewing every line, especially `FS_OPTIONS` 0, `FENCE_MARGIN` 1 and the channel lines. Reboot, export `golden.parm`, run a fresh `param_dump`, then `python -m flight.params.check golden.parm live.parm`.
5. **GPS outdoors:** confirm a 3D fix with 8 or more satellites. **Compass:** confirm whether there is one (probably in the GPS module), calibrate it, and consider turning its arming check back on.
6. **Student setup, props off:**
   - radio and accelerometer calibration;
   - a props-off motor test to confirm the frame 18 motor order and directions;
   - failsafe checks: authority off, kill, mode switch, radio off on the ground.
7. **Tethered manual hover** (`docs/TEST_CARD_hover.md`), after the lift check (`TEST_CARD_lift.md`).
8. **Before the first hop:**
   - TA review of the interlock patches (`integration/`) and the flight pose choice;
   - the leg-relax and battery issue from step 1 resolved;
   - bench test of the service on the Pi with props off: `python -m flight.service --serial <port> --props-off-battery-unplugged`;
   - then the first supervised 0.5 m hop (`docs/TEST_CARD_hop.md`).
9. **SITL follow-ups:** better baro and wind injections; an A12 test (LAND with the stick centred, no override); A23 (disarm refused in flight); A20 (no-GPS fence breach).
10. **`MORNING_REPORT_2.md`** from START_HERE_night2 was never written as a separate file. This handoff covers its content; write it only if the user wants that file.

## 8. Errors hit and how they were fixed

Kit assumptions that were wrong:
- **Betaflight:** the board was already ArduPilot, so flashing was skipped.
- **Battery size:** a 2200 mAh guess; the real pack is 5200 mAh, so everything was re-derived.
- **Mode channel:** the board uses ch6, not ch5. Channel lines are on hold until the switches are mapped.

4.7 renames and units, handled in `safety_params.yaml` with alt names:
- `ANGLE_MAX` → `ATC_ANGLE_MAX` (deg);
- `LAND_SPEED` → `LAND_SPD_MS` (m/s);
- `PILOT_SPEED_UP` → `PILOT_SPD_UP` (m/s);
- `ARMING_CHECK` → `ARMING_SKIPCHK` (inverted);
- `SYSID_MYGCS` → `MAV_GCS_SYSID`;
- `AFS_ENABLE` isn't in this build.

Floats in the battery checks:
- 19.8/6 came out just above 3.3, so pack volts are compared with an epsilon;
- 5200 × 0.7 came out as 3639.999…, so the land mark is rounded.

Tests:
- Tests were updated to the new numbers when limits changed by instruction, never loosened.
- Failsafe-only fake tests turn off the battery arming threshold for themselves only.
- The loop:// MAVLink test injects a heartbeat from sysid 1, because the link ignores its own sysid.
- A sed edit wrongly changed a decode test's firmware version; it was reverted.
- The fake lacked `LOG_BACKEND_TYPE`, so preflight refused; it was added.
- A YAML colon in a reason broke parsing; reworded.
- `propose.py` missed the last YAML entry; fixed.

SSH and the Pi:
- `ssh-copy-id` was run on the Pi itself, so the laptop key never got there. Fixed with a one-time askpass script, deleted at once.
- `pgrep` matched itself. Use `ps` or `fuser` to check the port.
- The Pi became unreachable: unresolved, ask for the IP.

GPS: not seen with the battery in at first. Seen once it was properly in the GPS socket with its light on.

SITL:
- Needed `robust_parsing` on the MAVLink parsers.
- The JSON frame model must be given relative to SITL's working directory; the absolute path panicked.
- `LOG_BACKEND_TYPE` 2 fails pre-arm in SITL (no flash chip), so SITL uses 1.
- Plus the six findings in section 6.

## 9. Open questions for the user or team

- **Battery under Pupper:** the details listed in step 1.
- **Transmitter:** was it linked in the battery-in run? What receiver protocol? Which switches are kill, authority and mode, and are they 2- or 3-position?
- **Kill switch option:** 31 (Motor Emergency Stop) or 165 (Arm/Emergency Stop)?
- **Compass:** present? Should the arming check come back on?
- **The Pi:** its current IP? Disable ModemManager?
- **Reviews:** DECISIONS entries marked "please review", every PROPOSAL value in `config.py`, and the TA review of the robot interlocks.

## 10. Commands

From `flight_stack/` (hardware commands only with the student's OK and props off):
```sh
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt   # pymavlink, pyserial, PyYAML, pytest
.venv/bin/python -m pytest -q flight/tests                           # 367 tests
.venv/bin/python -m flight.scenarios                                 # fake-vehicle scenarios -> RESULTS.md
PYTHONPATH=. .venv/bin/python -m flight.sitl.scenarios               # SITL scenarios -> RESULTS_SITL.md (~10 min)
.venv/bin/python -m flight.hw.inventory --port <port> --props-off-battery-unplugged    # or --props-off-battery-in
.venv/bin/python -m flight.hw.param_dump --port <port> --props-off-battery-unplugged --out live.parm
.venv/bin/python -m flight.hw.rc_listen --port <port> --props-off-battery-in --seconds 30
.venv/bin/python -m flight.params.propose params/live_lab1.parm params/proposed.parm
.venv/bin/python -m flight.params.check golden.parm live.parm
```
From `gemini_pupper_work/`:
```sh
python3 lab/test.py robot && python3 robot/test_flight_tools.py && python3 robot/test_flight_guard.py
```
Rebuild SITL elsewhere:
```sh
git clone --depth 1 --branch Copter-4.7.3 --recurse-submodules --shallow-submodules https://github.com/ArduPilot/ardupilot
./waf configure --board sitl && ./waf copter
```
Or set `$ARDUPILOT_SITL` to the binary.

Updating the GitHub branch from a scratch clone of `adoshi25/gemini_pupper` on branch `flying-pupper`:
1. Replay new `gemini_pupper_work` commits with `git format-patch` / `git am`.
2. Bring in `flight_stack` with `git fetch <ROOT/flight_stack> main && git merge -X subtree=flight_stack FETCH_HEAD`.
3. Copy `HANDOFF.md` and the docs.
4. Scan for secrets.
5. Push.
