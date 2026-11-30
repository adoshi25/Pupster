# Flying Pupper handoff

Last updated 2026-11-29, at the end of lab session 1. This file is for whoever picks the work up next, human or Claude. Read it first, then `flight_stack/STATUS.md`, which has the full lab log.

## What this project is

Pupper (the quadruped robot) carries a small quad drone. Gemini on Pupper's Raspberry Pi can ask for a short hop ("climb 0.5 m, hold 3 s, land"). A supervisor program on the Pi turns that request into MAVLink commands for the drone's ArduPilot flight controller.

The supervisor only ever touches the throttle channel and the switch to LAND. A human safety pilot with a transmitter is always in charge. The pilot gives the supervisor authority with a switch, can take it back at any moment, and has a kill switch.

## Where things are on this branch (`flying-pupper`)

| Path | What it is |
|---|---|
| `lab/part7_flight.py` | Gemini tools `flight_status`, `hop` and `land`. Pupper readiness checks, including the Pupper battery check. |
| `robot/test_flight_tools.py` | Desk tests for the flight tools and interlocks (42 checks). |
| `robot/robot_api.py`, `robot/tool_registry.py` | Small interlock changes, marked FOR TA REVIEW: while a hop is under way, only the flight pose holds the legs and stop/e-stop land the drone first. |
| `flight_stack/` | The drone side, with its own git history merged in. |
| `flight_stack/flight/` | Supervisor, MAVLink link, envelope checks, config, fake vehicle, local HTTP service, scenarios. |
| `flight_stack/flight/hw/` | Hardware tools. `serial_transport.py`, `inventory.py` (read-only) and `param_dump.py` (read-only). |
| `flight_stack/flight/params/` | `safety_params.yaml` (the parameter checklist), `check.py` (golden-file check), `propose.py` (writes a proposed .parm). |
| `flight_stack/params/live_lab1.parm` | All 1100 parameters read from the real board in lab 1. |
| `flight_stack/params/proposed.parm` | 23 proposed changes against that dump. The board has NOT been changed. |
| `flight_stack/docs/TEST_CARD_*.md` | Test cards for the lift check, the first hover and the first hop (5200 mAh pack). |
| `flight_stack/docs/flight_pose_options.md` | Research on how Pupper should hold its legs while the drone flies. |
| `flight_stack/docs/project/` | Planning docs: CONTEXT (safety rules), DESIGN, PLAN, DECISIONS, ASSUMPTIONS, PROGRESS, LAB_PLAN, the two START_HERE files, and the night-1 MORNING_REPORT. |
| `flight_stack/integration/*.patch` | Older patches of the Pupper changes. The commits on this branch are newer, so use them. |
| `flight_stack/STATUS.md` | The current state and the lab-session-1 log. |

## Hardware facts (verified in lab 1)

- **Flight controller:** a Radiolink F405 already running ArduCopter 4.7.3 (board id 1417). CONTEXT.md said Betaflight, but it isn't, so the Betaflight backup and flashing steps don't apply.
- **USB ports for the FC:**
  - on the Pi: `/dev/serial/by-id/usb-ArduPilot_RadiolinkF405_360034001151353235333332-if00` (ttyACM0);
  - on the laptop: `/dev/cu.usbmodem101`.
- **Drone battery:** 5200 mAh, 100C, 6S (22.2 V). The board already had `BATT_CAPACITY` 5200 and `BATT_MONITOR` 4 (analog voltage and current).
- **Sensors:** gyro, accelerometer and barometer are always seen.
  - GPS: on the GPS socket (UART5, which ArduPilot calls SERIAL5; `GPS1_TYPE` auto). Detected on 2026-11-29 with the light on, but no fix indoors (fix type 1, 0 satellites). In the earlier battery-in run it wasn't detected, so it was probably not plugged in properly then.
  - Compass: the last inventory said one was found, but the parameter dump had `COMPASS_ENABLE` 0. It's probably in the GPS module. Check this in QGC before relying on it.
- **Receiver:** on SERIAL2 (RC input). Powered only when the battery is in. With the battery in it showed 16 channels, `[1519, 1511, 1031, 1512, 1025, 1025, 1515, 1515]` on channels 1 to 8, with rssi 255 (unknown). It isn't clear yet whether the transmitter was linked.
- **Board setup worth knowing:**
  - the mode switch is on channel 6 (`FLTMODE_CH` 6);
  - frame type 18 (BetaFlightX motor order);
  - DShot300 (`MOT_PWM_TYPE` 5);
  - logging is off;
  - `ARMING_SKIPCHK` 1028 skips the compass and logging checks;
  - SERIAL3 is ESC telemetry and SERIAL1 is DJI DisplayPort.
- **Pupper's Pi:** `pi@10.5.6.36`, hostname pupper7, Python 3.11.
  - `~/flight_stack` is there with a `.venv`. Copy it with rsync, excluding `.venv`, caches, logs, `run`, `*.token` and `.git`. The tests pass there too.
  - SSH works with a key from the laptop. The password is not stored anywhere and must not be committed.
  - At the end of the session the Pi stopped answering at that address. It may be off or on a new IP.
  - ModemManager is still running on the Pi and can probe `/dev/ttyACM*`. The student can run `sudo systemctl disable --now ModemManager`.
- **Pupper battery:** read by the monorepo script `check_batt_voltage.py` (I2C ADC). Its percentage assumes a 5-cell pack, so the flight tools use the voltage instead (minimum 17.5 V).

## Safety rules that stay in force

These come from CONTEXT.md and LAB_PLAN.md. Never weaken them.
1. Props stay off for all lab bench work. Confirm "props off" again before anything that powers the ESCs.
2. Only read-only tools run against the board, and only after the student OKs each command. The student does anything that changes the board (loading parameters, calibrating, arming, motor tests), or says yes to that exact command first.
3. Claude never writes parameters to hardware. The production MAVLink link has no parameter-write function. Parameter writes only go to a SITL process started by our own code.
4. One program on the flight controller port at a time. The serial transport opens it exclusively, never scans for ports, and refuses network URLs.
5. Hardware tools refuse to run without an explicit mode flag:
   - `--props-off-battery-unplugged`;
   - `--props-off-battery-in`;
   - `--supervised-flight-test`, only during a real supervised test.
6. The supervisor overrides only the throttle. The pilot's authority switch and mode switch always win. Any mode change by someone else makes the supervisor go PASSIVE.
7. No sudo from Claude. Nothing is left running on the Pi. No secrets in the repo.

## What has been done

Night 1 (no hardware): the supervisor state machine, the MAVLink link with an override whitelist (channel 3 only), envelope checks, a fake ArduPilot vehicle, an HTTP service bound to 127.0.0.1 with a token, demos, the read-only inventory, the safety parameter list and checker, the Gemini tools, and the robot interlocks.

The fake vehicle passes 13 end-to-end failure scenarios, each with GPS on and off:
- full hop;
- supervisor killed;
- telemetry freeze;
- authority off;
- mode changed;
- low battery;
- climb timeout;
- over altitude;
- radio lost;
- EKF bad;
- robot server gone;
- wind with the pilot correcting;
- wind without the pilot correcting.

Night 2:
- **N1:** baseline.
- **N2:** battery logic, later redone for the 5200 pack.
- **N3:** link liveness. Liveness is judged from ATTITUDE within 0.3 s, the heartbeat limit is 2.5 s in flight, and the supervisor goes PASSIVE on mode-switch movement. Everything also passes at 1 Hz heartbeats.
- **N4:** serial transport.
- **N5 part 1:** Pupper battery check in `hop`.
- **N6:** flight pose research.
- **N7:** test cards.
- **SITL:** ArduCopter 4.7.3 was built on the laptop but hasn't been used yet.

Battery change to 5200 mAh (all proposals, reasoning in DECISIONS D-bat-6..9):
- arm at 4.0 V/cell or more, resting;
- land at 70% used (3640 mAh), or under 3.5 V/cell for more than 1 s, or at 3.3 V/cell;
- at most 180 s armed per pack;
- a hop needs 200 mAh and 30 s left;
- ArduPilot backup: `BATT_LOW_MAH` 1300, `BATT_CRT_MAH` 780, `BATT_ARM_MAH` 1700, `BATT_ARM_VOLT` 24.0;
- estimate: 4.9 to 5.5 minutes of hover per pack. A 3 s hop costs about 90 mAh.

Lab session 1:
- code copied to the Pi, tests passing there;
- FC found and identified;
- read-only inventory three times (Pi with battery out, Pi with battery in, laptop with the GPS connected);
- read-only parameter dump;
- `safety_params.yaml` fixed for 4.7.3 names and units;
- new `propose.py`;
- `proposed.parm` written.

Tests: 355 flight_stack tests pass (`cd flight_stack && .venv/bin/python -m pytest -q flight/tests`). `lab/test.py robot` passes 36/36 and `robot/test_flight_tools.py` passes 42/42.

## Errors hit and how they were fixed

- **Wrong assumptions in the kit:**
  - it said the board ran Betaflight; it already runs ArduPilot 4.7.3, so the flash steps were skipped;
  - it assumed a 2200 mAh pack; the real pack is 5200 mAh, so every threshold was re-derived (the old 2200 entries are marked SUPERSEDED in DECISIONS);
  - it assumed mode on channel 5; the board uses 6, and the channel lines are held until the switches are mapped.
- **ArduPilot 4.7 renames and unit changes:**
  - `ANGLE_MAX` became `ATC_ANGLE_MAX` in degrees;
  - `LAND_SPEED` became `LAND_SPD_MS` in m/s;
  - `PILOT_SPD_UP` is in m/s;
  - `ARMING_CHECK` became `ARMING_SKIPCHK` with the meaning inverted;
  - `SYSID_MYGCS` became `MAV_GCS_SYSID`;
  - `AFS_ENABLE` is not in this build.
  All fixed in `safety_params.yaml`, checked against the 4.7.3 source.
- **Float edge cases in the battery checks:**
  - 19.8/6 came out just above 3.3, so the floor now compares pack volts with a small epsilon;
  - 5200 × 0.7 came out as 3639.999…, so the land mark is rounded.
- **Tests:**
  - Tests that relied on old thresholds were updated to the new numbers. No limit was loosened to make a test pass.
  - Fake-vehicle tests that only test failsafes were refused at arming by the new battery arming check, so those tests turn off the arming threshold for themselves only.
  - The loop:// MAVLink test got nothing because the link ignores its own sysid, so the test now injects a heartbeat from sysid 1.
  - A sed edit of the firmware version also changed a decode test. It was reverted to (4,6,2) there.
- **Fake vehicle and YAML:**
  - The fake vehicle lacked `LOG_BACKEND_TYPE`, so preflight refused. It was added to the fake's defaults.
  - A YAML parse error came from a colon inside a reason string; the reason was reworded.
  - The block finder in `propose.py` missed the last YAML entry; the end of file is now handled.
- **SSH and the Pi:**
  - `ssh-copy-id` was first run on the Pi itself, so the laptop key never got there. It was installed from the laptop with a one-time askpass script that was deleted right away.
  - `pgrep` matched itself and reported a process still running. Use `ps` or `fuser` to check the port is free.
- **GPS and network:**
  - The GPS wasn't seen with the battery in. Plugged into the GPS socket with its light on, the board detected it.
  - The Pi stopped answering at the end of the session; still open.

## Next steps, in order

1. **Map the transmitter switches.**
   - Battery in, props off, transmitter on and linked.
   - Write a small read-only RC listener in `flight/hw/` that sends nothing and prints RC_CHANNELS changes for about 30 s, with tests against the fake.
   - The student flips each switch one at a time. That settles which channel is mode, kill and authority.
2. **Fill in the channel lines.** Set `RC6_OPTION`, `RC7_OPTION` and `FLTMODE_CH` in `safety_params.yaml`, and the matching `mode_channel`, `kill_channel` and `authority_channel` in `flight/config.py`. Regenerate with `python -m flight.params.propose params/live_lab1.parm params/proposed.parm`. Keep the tests passing.
3. **Load the parameters (the student does this).** Load `proposed.parm` in QGroundControl, reboot, export it as `golden.parm`. Then dump again with `param_dump` and run `python -m flight.params.check golden.parm live.parm`.
   - If arming complains about the compass, use `ARMING_SKIPCHK` 4 and write it down.
   - Settle whether there is a compass (step 6).
4. **Check the GPS outdoors.** Take the drone outside or near a window and confirm a 3D fix with 8 or more satellites. The supervisor only uses GPS when it has a good fix.
5. **Set up and do the tethered work (the student does this, props off until the hover).** Radio calibration, accelerometer calibration, a motor test with props off to confirm the frame 18 motor order and directions, then the failsafe checks. After that, the lift check and the first tethered manual hover from `docs/TEST_CARD_lift.md` and `TEST_CARD_hover.md`.
6. **Compass decision.** If the GPS module has a compass, calibrate it and consider turning the compass check back on.
7. **Finish the paused night-2 items:**
   - N5 part 2: make `robot/stop.sh` land the drone first, or refuse while it is armed, through a small `robot/flight_guard.py` with an explicit `--drone-is-disarmed` escape;
   - N8: write `prompt_flight_safety_points.md`, the safety section for Gemini's prompt before it gets the flight tools;
   - N9: run every scenario against SITL and settle the open assumptions in ASSUMPTIONS.md, mainly A12 (LAND disarm), A20 (fence without GPS), A25 (radio failsafe with overrides) and A28 (heartbeat rate);
   - write MORNING_REPORT_2.
8. **Before the first hop:**
   - TA review of the robot interlocks and a chosen `flight_pose_controller` (see `flight_pose_options.md`);
   - bench tests of the supervisor on the Pi with props off (`python -m flight.service --serial <port> --props-off-battery-unplugged`);
   - then the first supervised 0.5 m hop from `docs/TEST_CARD_hop.md`.

## Open questions for the team

- Was the transmitter linked in the battery-in run (rssi 255)? What protocol is the receiver?
- Which switches are kill, authority and mode, and are they 2- or 3-position?
- Is there a compass in the GPS module, and should the compass check come back on?
- Kill switch option: 31 (Motor Emergency Stop) or 165 (Arm/Emergency Stop)?
- Disable ModemManager on the Pi?
- What is the Pi's address now?
- The DECISIONS entries marked "please review", and every value in `config.py` marked PROPOSAL.

## Useful commands

From `flight_stack/`. Hardware commands only with the student's OK and the props off.
```sh
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m pytest -q flight/tests                 # 355 tests
.venv/bin/python -m flight.scenarios                       # end-to-end scenarios, rewrites RESULTS.md
.venv/bin/python demo.py                                   # a hop against the fake drone
.venv/bin/python -m flight.hw.inventory --port <port> --props-off-battery-unplugged   # or --props-off-battery-in
.venv/bin/python -m flight.hw.param_dump --port <port> --props-off-battery-unplugged --out live.parm
.venv/bin/python -m flight.params.propose live.parm proposed.parm
.venv/bin/python -m flight.params.check golden.parm live.parm
```
From the repo root:
```sh
python lab/test.py robot
python robot/test_flight_tools.py
```

## Notes for a Claude session picking this up

- Ask for the student's OK before every hardware command, even a read-only one, and say what it sends.
- Commit to `flight_stack/STATUS.md` at each lab checkpoint.
- The user wants plain, human replies: no em dashes, no bold-label bullet lists, no closing offers.
- The SITL build and its virtualenv live on the original laptop (`~/flying_pupper/ardupilot`, `.venv-ardupilot`). They are not in this repo, because the build is 1.4 GB. To rebuild, clone ArduPilot `Copter-4.7.3` and run `./waf configure --board sitl && ./waf copter`.
