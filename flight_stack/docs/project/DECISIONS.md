# Decisions made overnight (for the student to review)

Every one of these is a proposal. Numbers live in `flight_stack/flight/config.py`.

## Setup
- D-setup-1: Python 3.9.6 (macOS system `/usr/bin/python3`) is the only Python found. Everything targets 3.9
  (`from __future__ import annotations`, no `match`, no `X | Y` at runtime).
- D-setup-2: The home folder is itself a git repository. I ran `git init` only inside `flight_stack/` and
  `gemini_pupper_work/`, as START_HERE says, and committed nothing to the home repo.
- D-setup-3: `gemini_pupper_work/.gitignore` got three extra lines (`.venv/`, `.pytest_cache/`). The patch
  files only cover `lab/` and `robot/`, so this doesn't show up in them.

## Config (M1)
- D-cfg-1: Channel map proposal: 1-4 sticks (AETR, ArduPilot default RCMAP), 5 flight mode, 6 kill switch
  (RC6_OPTION 31), 7 authority switch (RC7_OPTION 46). Change in config if the transmitter differs.
- D-cfg-2: Climb step = centre + 160 PWM: 60 PWM past the default 100 PWM deadzone, which is about
  60/400 × PILOT_SPEED_UP. At the 250 cm/s default that's ~0.37 m/s, so 0.5 m takes ~1.5 s.
- D-cfg-3: Test ceiling 1.5 m, altitude margin 0.5 m (target + 0.5 m → LAND). The config refuses any
  allowed height whose height + margin is above the ceiling.
- D-cfg-4: Battery: 6S, arm only at ≥ 3.9 V/cell at rest, LAND at 3.5 V/cell under load or 70% of a
  4000 mAh pack used. Capacity is a placeholder until the pack is known.
- D-cfg-5: GPS counts as healthy only with a 3D fix, ≥ 8 satellites, HDOP ≤ 2.0 and data < 1 s old. Drift
  radius 3 m.
- D-cfg-6: Cooldown between hops 120 s.
- D-cfg-7: Supervisor loop 20 Hz; a gap over 0.15 s counts as an overrun and lands.

## Link (M3)
- D-link-1: Override message = ch3 value, ch1/2/4-8 = 0 (release), ch9-18 = 0 (ignore). So every message
  also hands back any channel that might ever have been held by mistake.
- D-link-2: Height source order: GLOBAL_POSITION_INT.relative_alt first (baro-backed without GPS), then a
  barometric height from SCALED_PRESSURE relative to the ground pressure the link averages while disarmed
  (frozen at arming). The second source cross-checks the first: more than 1 m apart → LAND.
- D-link-3: VFR_HUD.alt isn't used (it's AMSL on Copter); VFR_HUD.climb is the climb rate.
- D-link-4: The link ignores every message whose sysid isn't the configured flight controller, and
  heartbeats from other components.
- D-link-5: An override with a PWM outside throttle_min..throttle_max is refused, not clamped.
- D-link-6: `flight_termination()` needs the keyword `i_understand_the_drone_will_fall=True`; nothing calls it.

## Fake vehicle (M4)
- D-fake-1: In LAND the fake disarms on touchdown only with throttle at minimum (docs/START_HERE). ArduPilot
  source doesn't check the stick (A12). The supervisor holds minimum throttle in LAND either way. Pass
  `land_disarm_needs_min_throttle=False` to model the source reading.
- D-fake-2: RC_CHANNELS reports the pilot's sticks, not overridden values (open question A26). The supervisor
  never reads channel 3, so either answer works.
- D-fake-3: Heartbeats default to 1 Hz like ArduPilot. The fake honours SET_MESSAGE_INTERVAL; real ArduPilot
  may not for HEARTBEAT (A28).
- D-fake-4: Stand-in numbers: hover 40 A, pack resistance 0.05 Ω, baro noise 3 cm (1σ), drift 2 mm/s,
  vertical-speed lag 0.3 s, LAND 0.35 m/s.

## Supervisor (M5): please review these
- D-sup-1 **PASSIVE sends exactly one "release all channels" override, then nothing.** START_HERE says "never
  send another command that flight". A release isn't a flight command: it gives throttle back to the pilot
  straight away instead of after RC_OVERRIDE_TIME. If you want the strict reading, delete the
  `release_overrides()` call in `_to_passive`; the test then needs changing too.
- D-sup-2 **Heartbeats continue in PASSIVE and FAULT.** Stopping them would set off ArduPilot's GCS failsafe
  (LAND) while the pilot is flying.
- D-sup-3 **ArduPilot's own failsafes switching to LAND (battery, fence, GCS, radio) count as "mode changed
  by someone else" → PASSIVE.** That's the literal rule. The other option is to adopt ArduPilot's LAND as
  supervisor LANDING and keep throttle at minimum so it disarms by itself. Under the docs reading of A12, the
  pilot then has to lower the throttle at touchdown. Brief the pilot on this.
- D-sup-4 After every hop ArduPilot is left in LAND. The pilot's mode switch already sits at ALT_HOLD, so they
  have to flick it to get ALT_HOLD back before the next hop. Preflight refuses until they do.
- D-sup-5 `land()` while PASSIVE returns ok=false ("the safety pilot has control"). The latch outranks
  "always accepted". In FAULT it also returns ok=false.
- D-sup-6 Cancelling during ARMING goes to LANDING (LAND mode, minimum throttle, disarm), not straight to READY.
  That way an arm command already on its way can't leave an armed drone that nobody is supervising.
- D-sup-7 Landing timeout (40 s from LAND to disarmed): release throttle to the pilot and FAULT.
- D-sup-8 Arm timeout: send disarm and release, then FAULT, quoting ArduPilot's last "Arm:" status text.
- D-sup-9 In flight, a stale or missing Pupper report doesn't land (the robot server may restart, §9); an
  explicit fault report does. To arm, a fresh "ready" report (< 2 s) is required.
- D-sup-10 The supervisor also lands when the RC link is in doubt (RC_CHANNELS > 0.5 s old or receiver
  unhealthy). DESIGN §6 doesn't list it, but it covers open question A25.
- D-sup-11 An exception inside the loop: airborne → LANDING; on the ground → FAULT.
- D-sup-12 If a disarm happens in flight that the supervisor didn't send (kill switch, crash), it goes straight
  to LANDED and sends nothing more.

## End-to-end (M6)
- D-e2e-1: Stream requests raised to 10 Hz for SYS_STATUS, BATTERY_STATUS and EKF_STATUS_REPORT (DESIGN §10).
  At 5 Hz the 0.3 s freshness limit left only 0.1 s of margin for serial jitter.
- D-e2e-2: The scenarios use the fake's own parameters as the golden file. On hardware the golden file is the
  student's exported `golden.parm`.
- D-e2e-3: Known limit: an updraft stronger than the LAND descent speed (0.35 m/s proposed) keeps lifting the
  drone while it lands. Software can't beat that; the tether length is the real ceiling.
- D-e2e-4: With no GPS, nothing in software notices drift: 17 m in the fake in a 2.5 m/s wind with no pilot
  correction. The pilot and the tether are the only protection, as the design says.

## Service (M7)
- D-svc-1: HTTP on 127.0.0.1 instead of DESIGN's Unix socket, because START_HERE needs Windows too. A random
  32-byte token is written to `flight_stack/run/service.json` (mode 0600) with the port; the service picks
  a free port each start.
- D-svc-2: Every link call (supervisor ticks and HTTP-triggered commands) is serialised under the supervisor's
  lock, because pymavlink's encoder isn't thread-safe.
- D-svc-3: `/reset_fault` exists for a person at the drone. No Gemini tool calls it.
- D-svc-4: `python -m flight.service --udp PORT` exists for SITL later. Real hardware needs a serial transport
  in `flight/hw/`, which deliberately doesn't exist yet.

## Inventory (M9)
- D-inv-1: For ArduPilot it first listens without writing anything, then sends only REQUEST_MESSAGE for
  AUTOPILOT_VERSION / SYS_STATUS / GPS_RAW_INT / RC_CHANNELS, from sysid 254 (not the GCS id 255) and
  **without a heartbeat**, so ArduPilot's GCS failsafe never starts watching it.
- D-inv-2: For Betaflight, only empty MSP v1 read requests (API version, variant, version, board info,
  build info, status, RC, RX config, status ex). It never enters the CLI.
- D-inv-3: The CLI needs an explicit `--port` (no port listing or scanning) and the flag
  `--props-off-battery-unplugged`. It needs pyserial, which isn't installed tonight (no hardware).

## Gemini tools (M11): wording and checks for you to review
- D-gem-1: `hop` doesn't go through `robot.queue`. The supervisor is the flight queue: it owns the timing and
  keeps going if the robot server restarts. It also refuses unless Pupper's queue is empty.
- D-gem-2: Pupper readiness = queue empty and nothing running, not following, not fallen, `upright()` true,
  and **`flight_pose_controller` active**. That controller doesn't exist yet: the name is a placeholder until
  the TAs pick one (DESIGN §8), so `hop` refuses on the real robot today. Ears and Pupper's battery aren't
  checked (no API for them in this repo).
- D-gem-3: `hop` reports Pupper's readiness to the supervisor right before asking. The supervisor refuses
  without a "ready" report under 2 s old.
- D-gem-4: `height` is a string enum (`["0.5"]`) so Gemini can only pick listed heights; `hold_seconds` is a
  number, 0–5 s, checked both in the tool and in the supervisor.
- D-gem-5: With no flight service, or no flight code installed, every tool refuses and says why. `land` adds
  "if the drone is flying, the safety pilot must land it".
- D-gem-6: The client is found through `FLIGHT_STACK_DIR`, the repo root (`flight/` at the root, the target
  layout) or `../flight_stack` (tonight's layout). The service file can be overridden with `FLIGHT_SERVICE_FILE`.
- D-gem-7: `prompt.md` is untouched (it's the student's TODO 1/6/11). Its Safety section should mention flying
  before Gemini is given these tools. That's your call.

## Robot interlocks (M12, TA review)
- D-int-1: "A hop is under way" = the supervisor reports armed, or state WAIT_AUTHORITY / ARMING / CLIMB /
  HOLD / LANDING / PASSIVE. Leg motion is blocked from the moment a hop is accepted, not only once armed,
  so Pupper can't start walking while the pilot reaches for the switch.
- D-int-2: Service file present but not answering → treated as flying (no leg motion). No service file →
  not flying (normal lab use is unaffected).
- D-int-3: While flying: `switch_to` refuses everything except `flight_pose_controller` (relaxing the legs
  included); `queue()` refuses all motion up front; `immediate_stop` (the stop tool) and the gamepad
  e-stop ask the supervisor to land; the gamepad e-stop does **not** relax the legs; the tilt e-stop
  reaction is ignored (airborne tilt is the supervisor's job). The controller's own internal tilt latch
  (inside the ROS controller, not robot_api) still exists: a TA question for the flight pose controller.
- D-int-4: `flight_pose_controller` is added to LEG_CONTROLLERS so switching to it deactivates the walking
  policies. It doesn't exist yet.
- D-int-5: Not done: `robot/stop.sh` landing first (it's a shell script that kills the server; DESIGN §8).
  Ears aren't handled (the ear node is unknown in this repo).
- D-int-6: Each interlock check is a blocking local HTTP call (2 s timeout) inside the async server. That's
  fine while the service is healthy. A hung service stalls motion requests for up to 2 s each, which is
  also the fail-safe direction.

# Night 2 decisions

- D-n2-0: The night 2 kit's `START_HERE.md` would overwrite last night's (which START_HERE says not to touch), so it is saved as `START_HERE_night2.md`. Its `README.txt` is identical to the existing one and was not copied. PROGRESS/DECISIONS/ASSUMPTIONS live in ROOT, not `flight_stack/`; night 2 keeps them there.

## N2 battery (2200 mAh 6S): SUPERSEDED by D-bat-6..9 below (the pack is 5200 mAh 100C)
- D-bat-1, the rules. The old ones (instant land at 3.5 V/cell loaded, 70% of 4000 mAh) don't fit a small pack at ~17C: a fresh pack can sag to ~3.8 V/cell at climb current and a tired one well under 3.5, so the instant voltage rule would cause nuisance landings and the mAh rule pointed at the wrong pack. The new ones (all PROPOSAL, `config.py`):
  - primary: LAND once 65% of capacity (1430 mAh) is used from this pack;
  - sag-aware voltage: LAND if the loaded voltage stays under 3.4 V/cell for more than 1 s (a climb's dip doesn't count). I chose a sustained loaded threshold over a V + I·R resting estimate because it doesn't depend on a guessed internal resistance or an uncalibrated current sensor; ArduPilot's own failsafe uses its R estimate (BATT_FS_VOLTSRC 1) as the second opinion;
  - hard floor: LAND at once on any reading at or under 3.2 V/cell;
  - pack time: at most 90 s armed per pack for early tests; a hop needs 30 s left;
  - before a hop: resting at 4.0 V/cell or more (up from 3.9), and this pack's used mAh + a 160 mAh hop reserve must fit under the 1430 mAh mark.
  - `config.validate()` refuses floor ≥ sag ≥ arm orderings and a land mark above 80%.
- D-bat-2, ArduPilot backup (safety_params.yaml): BATT_CAPACITY 2200, BATT_FS_VOLTSRC 1, LOW_VOLT 21.0 / CRT_VOLT 20.4 (3.5 / 3.4 V/cell resting estimate), LOW_TIMER 5, LOW_MAH 660 / CRT_MAH 440 (remaining), both actions Land, ARM_VOLT 24.0, ARM_MAH 880. Names are the same in Copter-4.7.3 (checked in its source). The capacity failsafe is immediate; voltage ones wait LOW_TIMER (A30).
- D-bat-3, per-pack counting. USB from the Pi may keep the FC powered across a swap, so its mAh counter can carry over (A29). The supervisor counts from a person's `POST /new_pack` (ground only) or from an FC reboot (its counter drops by > 50 mAh). Until someone says "new pack", it counts everything the FC counted, which errs towards landing early. Recommended routine: on every swap, unplug the FC's USB (reboot) and call new_pack.
- D-bat-4, flight-time estimate. 1430 usable mAh at 35–40 A hover is 2.1–2.5 min of hover to the land mark. One 0.5 m hop with a 3 s hold used 80 mAh and 8.2 s armed in the fake (arming, ~2 s climb, hold, ~2 s LAND), so a fresh pack has room for about 15 hops by mAh; the 90 s pack-time cap allows about 7 (each needs 30 s left, so it stops after ~60 s armed). Expect 5–7 hops per pack in early tests, with the 2 min cooldown between them. The fake's current model is a guess, so measure real mAh per hop on the first hops. Sag is the unknown: measure loaded V/cell at hover on the first tethered hover (TEST_CARD_hover) and revisit 3.4 V/cell and 1 s then.
- D-bat-5, fake pack: LiPo resting curve (4.20 V full, 3.84 V at 50%, 3.68 V at 10%), internal resistance a parameter (0.06 Ω healthy, 0.12 Ω tired), current reported in SYS_STATUS/BATTERY_STATUS, ArduPilot's battery failsafe and arming checks as in 4.7.3. The "Low battery" scenario now uses a 0.12 Ω tired pack and lands on sustained sag (it used to rely on the instant 3.5 V rule).

## N3 link liveness (A28)
- D-link-1: "link alive" now means ATTITUDE (asked for at 20 Hz; DESIGN wants ≥ 10 Hz) is younger than 0.3 s; older lands, and arming aborts. The heartbeat keeps its job for mode and armed state, with its own limits: 2.5 s in flight (1 Hz default plus one lost message, with margin) and 1.5 s before a hop. The link still asks for 4 Hz heartbeats; nothing depends on getting them. `validate()` keeps the liveness limit ≤ 0.5 s and the heartbeat limit in (1, 3] s.
- D-link-2: with 1 Hz heartbeats, news of a mode change can take up to ~1 s. In STABILIZE the supervisor's 1660 µs climb throttle would mean ~66% raw throttle, so that second matters. The supervisor now also watches the pilot's mode switch (channel 5 in RC_CHANNELS, 10 Hz, never overridden) and goes PASSIVE as soon as it leaves the position it was in at authority-on. That's stricter than before, and `watch_mode_switch` turns it off if the student prefers. The pilot is still briefed that the authority switch is the takeover.
- D-link-3: all 13 scenarios also run with the fake at 1 Hz heartbeats (26 more runs, all pass).

## N4 serial transport
- D-ser-1: two explicit hardware modes, not one flag. `bench` (props off, battery unplugged) for the inventory and parameter reads; `supervised-flight-test` only when the student says one is under way (CONTEXT rule 2's exception). Each prints its own checklist before the port opens. `flight.service --serial` refuses without one of `--props-off-battery-unplugged` / `--supervised-flight-test`.
- D-ser-2: the port is always named by the caller; nothing lists or scans ports. Network-style pyserial URLs (socket://, rfc2217://, hwgrep:// …) are refused; `loop://` is allowed for tests. Real ports open with `exclusive=True` so a second process can't share the FC port (D4).

## Battery update: the pack is 5200 mAh 100C 6S (student, 2026-11-28)
The student confirmed the drone pack: 5200 mAh, 100C, 6S (22.2 V nominal). D-bat-1, 2 and 4 above were for a 2200 mAh guess; their structure stays (mAh first, then sustained sag, then a floor, plus a pack-time cap and per-pack counting, D-bat-3), and the numbers change as below. All still PROPOSALS except capacity and cell count, which are now marked fixed in `config.py`.
- D-bat-6, why the numbers move. A 5200 mAh pack weighs ~0.8 kg, so hover goes up to ~45 A (fake model; CONTEXT estimated 37–45 A). That's only ~9C on a 100C pack. Internal resistance is ~4 mΩ/cell (~0.025 Ω pack), so sag at hover is ~0.2 V/cell, against ~0.4–0.8 on the 2200. A fresh pack loads to ~4.0 V/cell at climb current (fake). Sag no longer causes nuisance landings, so the voltage rules can sit higher and still mean "nearly empty".
- D-bat-7, supervisor rules:
  - land at 70% used (3640 mAh), up from 65%; 70–80% is the usual LiPo limit, and 70% keeps margin;
  - sustained sag: under 3.5 V/cell loaded for more than 1 s (≈3.7 V resting with this little sag, ~10–15% left), up from 3.4; it backs up a wrong mAh count;
  - hard floor: 3.3 V/cell, up from 3.2;
  - hop reserve: 200 mAh (15 s at ~45 A ≈ 190 mAh), up from 160;
  - pack time: 180 s armed per pack for early tests, up from 90; still a cap well under the ~5 min available;
  - arm at 4.0 V/cell resting, unchanged.
  - Exact-threshold readings now compare in pack volts and a rounded mAh mark (19.80 V lands at the 3.3 V floor; 70% of 5200 is exactly 3640). This makes the limits act exactly as written; nothing got looser.
- D-bat-8, ArduPilot backup (safety_params.yaml, fake DEFAULT_PARAMS): BATT_CAPACITY 5200; LOW_MAH 1300 (25% left, i.e. 75% used); CRT_MAH 780 (15% left); ARM_MAH 1700 (the supervisor itself needs 1760 = 1560 left at the mark + 200 for a hop); FS_VOLTSRC 1, LOW_VOLT 21.0, CRT_VOLT 20.4, LOW_TIMER 5, ARM_VOLT 24.0 and both actions Land are unchanged.
- D-bat-9, flight-time estimate. 3640 usable mAh at 40–45 A hover is 4.9–5.5 min of hover to the land mark, matching CONTEXT's 4–6 min. One 0.5 m / 3 s hop used 89 mAh and 8.2 s armed in the fake, so by mAh a pack covers ~40 hops. The 180 s cap (each hop needs 30 s left, so it stops after ~150 s armed) allows ~18, and the 2 min cooldown makes that ~40 min of wall time. The test cards cap the first day at 5 hops per pack. The current model is a guess: measure hover current, mAh per minute and sag on the first tethered hover (TEST_CARD_hover) and revisit the reserve and the 3.5 V/cell threshold then.
- Fake vehicle: BATT_CAPACITY 5200, r_internal 0.025 Ω healthy (tests use 0.06–0.12 for tired or cold), hover 45 A. The "Low battery" scenario's 0.12 Ω pack now lands on the hard floor at climb current (it used to land on sustained sag). Either is a battery landing, and the scenario checks for that.
- Test cards (`flight_stack/docs/TEST_CARD_{lift,hover,hop}.md`) are written for this pack.
