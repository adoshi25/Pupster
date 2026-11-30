# ArduPilot behaviour the flight stack assumes

Every line here **must be verified in ArduPilot SITL and then on the bench (props off)** before the
supervisor flies. "Checked" means I read it in the docs or in ArduPilot master source on 2026-11-28.
It does not mean I tested it. Where docs and source disagree, I note both. The fake vehicle copies
these assumptions, so passing tests against it proves nothing about the real ArduPilot.

Sources: ardupilot.org/copter/docs, mavlink.io, github.com/ArduPilot/ardupilot (master).

## MAVLink and parameters
| # | Assumption | Status | Where |
|---|---|---|---|
| A1 | Copter modes: STABILIZE 0, ALT_HOLD 2, LAND 9 | checked in source | ArduCopter/mode.h |
| A2 | RC_CHANNELS_OVERRIDE ch1-8: 0 = release to RC, 65535 = ignore. ch9-18: 0/65535 = ignore, 65534 = release. ArduPilot reads only ch1-16. **The link sends ch3 = value, ch1,2,4-8 = 0 (release), ch9-18 = 0 (ignore).** | checked: spec + source | mavlink.io RC_CHANNELS_OVERRIDE; GCS_Common.cpp handle_rc_channels_override |
| A3 | ArduPilot drops RC_CHANNELS_OVERRIDE from any sysid other than the GCS sysid (`sysid_is_gcs`) | checked in source | GCS_Common.cpp |
| A4 | RC_OVERRIDE_TIME default 3 s; 0 disables overrides; -1 never times out. Proposal: 1 s | checked | common-joystick.html; RC_Channels_VarInfo.h |
| A5 | RCx_OPTION 46 RC Override Enable: high = overrides allowed, low = overrides off (ArduPilot ignores us), middle = no change | checked | common-auxiliary-functions.html; RC_Channel.cpp |
| A6 | RCx_OPTION 31 Motor Emergency Stop: high = e-stop on. 165 Arm/Emergency Stop: high = arm, middle = clear e-stop, low = e-stop | checked in source | RC_Channel.cpp |
| A7 | GCS failsafe: FS_GCS_ENABLE 5 = always Land; FS_GCS_TIMEOUT default 5 s (min 2 s); inactive until a GCS heartbeat has been seen; disarms instead if landed, or in Stabilize/Acro with throttle at minimum | checked | gcs-failsafe.html; ArduCopter/events.cpp |
| A8 | The GCS sysid parameter is **SYSID_MYGCS on 4.5/4.6** and **MAV_GCS_SYSID from 4.7** (conversion dated Mar-2025). The supervisor's sysid (255) must match | checked in source | ArduCopter/Parameters.cpp, GCS.cpp |
| A9 | Other 4.7 renames: PILOT_SPEED_UP/DN → PILOT_SPD_UP/DN (m/s); LAND_SPEED → LAND_SPD_MS; ARMING_CHECK → ARMING_SKIPCHK (inverted meaning). `safety_params.yaml` lists both names | checked in source | ArduCopter/Parameters.cpp, config.h |
| A10 | AltHold: inside mid ± THR_DZ (default 100 PWM) = hold; outside, climb/descent rate scales linearly to PILOT_SPEED_UP (default 2.5 m/s) at full stick. PILOT_SPEED_DN 0 = use UP | checked in source | Attitude.cpp get_pilot_desired_climb_rate |
| A11 | Arming over MAVLink in AltHold fails with "Throttle too high" if throttle is above the deadband top; in Stabilize, throttle must be at zero. param2 21196 forces; **the link never sends 21196 or 2989** | checked in source | AP_Arming_Copter.cpp; GCS.h |
| A12 | LAND: descends at LAND_SPD_MS (0.5 m/s default) below LAND_ALT_LOW; LAND_REPOSITION=1 lets the pilot steer; throttle stick has no effect by default. **Disarm on touchdown: the docs say "if the pilot's throttle is at minimum"; source (mode_land.cpp) disarms on land_complete + GROUND_IDLE without checking the stick.** The fake follows the stricter docs/START_HERE version, and the supervisor holds minimum throttle in LAND and sends a backup disarm, so both readings end disarmed | **docs and source disagree: settle in SITL** | land-mode.html; mode_land.cpp |
| A13 | Height above takeoff without GPS: **GLOBAL_POSITION_INT.relative_alt** comes from `get_relative_position_D_home()`, which falls back to barometric altitude when home or EKF origin isn't set. It is the preferred source | checked in source | AP_AHRS.cpp |
| A14 | VFR_HUD.alt is **AMSL** on Copter (relative only with a DEV_OPTIONS bit), so it is NOT used as height. VFR_HUD.climb is used for climb rate | checked in source | GCS_MAVLink_Copter.cpp |
| A15 | LOCAL_POSITION_NED isn't sent without an EKF origin (no GPS), so it's not used | checked in source | GCS_Common.cpp |
| A16 | Fallback height: SCALED_PRESSURE converted to height relative to the pressure recorded on the ground before takeoff (hypsometric formula). It is used as a second source to cross-check relative_alt, and as height only if relative_alt stops arriving | design choice | n/a |
| A17 | EKF_STATUS_REPORT.flags uses ardupilotmega EKF_STATUS_FLAGS: 1 attitude, 4 vel vert, 32 pos vert abs, 1024 UNINITIALIZED, 32768 GPS glitching. There is no accel-error bit | checked | mavlink.io ardupilotmega; AP_AHRS.cpp |
| A18 | EXTENDED_SYS_STATE.landed_state is sent by Copter but is not in a default stream; the link requests it with MAV_CMD_SET_MESSAGE_INTERVAL (a stream request, not a parameter write) | checked in source | GCS_MAVLink_Copter.cpp |
| A19 | MAV_CMD_DO_FLIGHTTERMINATION works only if Advanced Failsafe (AFS) is compiled in and set up; otherwise it is rejected. With AFS and AFS_TERM_ACTION not Land, it disarms at once, even in flight. The supervisor never calls it | checked in source | GCS_Common.cpp; afs_copter.cpp |
| A20 | Altitude fence: FENCE_TYPE bit 0 = max altitude, FENCE_ALT_MAX (m), FENCE_ACTION 2 = always Land. Source suggests the altitude fence works without GPS (baro fallback); the docs say the fence needs GPS | **docs and source disagree: settle in SITL** | AC_Fence.cpp; common-ac2_simple_geofence.html |
| A21 | Radio failsafe FS_THR_ENABLE 3 = always Land. Battery failsafe BATT_FS_LOW_ACT / BATT_FS_CRT_ACT 1 = Land; BATT_LOW_VOLT, BATT_CRT_VOLT in volts | checked | Parameters.cpp; parameters.html |
| A22 | GPS_RAW_INT fix_type 3 = 3D fix; satellites_visible 255 = unknown; eph = HDOP × 100 | checked (spec) | mavlink.io |
| A23 | MAVLink disarm while flying is refused unless forced (21196). The fake refuses it; the supervisor only disarms on the ground | **not checked: verify in SITL** | n/a |
| A24 | Motor Emergency Stop while airborne stops the motors (the drone falls). The fake disarms after the switch has been on for 5 s on the ground | **not checked: verify** | n/a |
| A25 | Whether radio failsafe still fires while MAVLink overrides are active is unknown. The supervisor lands on its own if RC_CHANNELS goes stale or SYS_STATUS reports the receiver unhealthy | **open: verify in SITL** | n/a |
| A26 | Whether RC_CHANNELS shows the pilot's stick or the overridden value on ch3 while overriding (open question from DESIGN §5). The supervisor never reads ch3, only the mode, kill and authority switches, which it never overrides | **open: verify in SITL** | n/a |
| A27 | When the authority switch (46) goes low, ArduPilot drops active overrides at once and goes back to the pilot's stick | **source suggests yes; verify** | RC_Channel.cpp |
| A28 | ArduPilot sends HEARTBEAT at 1 Hz by default. The link asks for 4 Hz with MAV_CMD_SET_MESSAGE_INTERVAL (msg 0), and the in-flight heartbeat limit is 0.6 s. **If ArduPilot ignores that request, the supervisor lands on every hop (fail-safe), and the bench test will show it.** Then choose: a higher limit (student decision) or another way to get mode/armed faster | **not checked: verify in SITL** | n/a |
| A29 | (night 2) The flight controller is powered over USB from the Pi as well as from the pack, so it may stay on through a pack swap, and its consumed-mAh counter then keeps counting the old pack. The supervisor counts per pack from `new_pack()` or an FC reboot; BATT_ARM_MAH/LOW_MAH would trip early (safe direction). Procedure: reboot the FC (unplug USB) on every swap | **not checked: verify on the bench** | n/a |
| A30 | (night 2) Battery failsafe: voltage failsafes need BATT_LOW_TIMER seconds below the threshold; capacity failsafes (remaining < BATT_LOW_MAH/CRT_MAH) are immediate; BATT_FS_VOLTSRC=1 judges voltage on V + I·R (ArduPilot's own R estimate); arming refused below BATT_ARM_VOLT (raw) or BATT_ARM_MAH remaining, or with a battery failsafe active | **read in Copter-4.7.3 source; verify in SITL** | AP_BattMonitor_Backend.cpp, AP_BattMonitor_Params.cpp |

## SITL review (night 2, N9): ArduCopter Copter-4.7.3 SITL, `flight_stack/RESULTS_SITL.md`

Evidence is a scenario in `flight_stack/flight/sitl/scenarios.py` (results table and measurements in RESULTS_SITL.md), the SITL parameter dump `flight_stack/flight/sitl/sitl_defaults_4.7.3.parm`, or a 4.7.3 source file.

| # | Verdict | Evidence |
|---|---|---|
| A1 | confirmed | modes 0/2/9 seen in HEARTBEAT.custom_mode in every run |
| A2 | confirmed | full_hop: ArduPilot took ch3 overrides, other channels stayed with the pilot (Sniffer: only ch3 ever set) |
| A3 | not tested (supervisor always sends as sysid 255 = MAV_GCS_SYSID) | |
| A4 | confirmed | supervisor_killed: pilot's throttle back 1.03-1.06 s after the last override (RC_OVERRIDE_TIME 1) |
| A5, A27 | confirmed | authority_off: pilot's throttle back 0.13-0.16 s after the switch went low |
| A6 | partly: "RC6: MotorEStop LOW" at boot; e-stop not exercised in flight | |
| A7 | REFUTED as written | FS_OPTIONS defaults to 16 in 4.7.3 ("continue if in pilot controlled modes on GCS failsafe"): the GCS failsafe did NOT land in AltHold ("GCS Failsafe - Continuing Pilot Control"). Fixed: FS_OPTIONS 0 in safety_params.yaml; fake models it. With 0: LAND 2.05-2.29 s after the supervisor died |
| A8, A9 | confirmed for 4.7.3 | SITL dump has MAV_GCS_SYSID, PILOT_SPD_UP, LAND_SPD_MS, ATC_ANGLE_MAX, ARMING_SKIPCHK and none of the old names. The supervisor only asked for the old names: fixed (`request_names`) |
| A10 | confirmed, with a catch | climb at 1660 µs ~0.37 m/s, BUT AC_Avoid caps climbs at FENCE_ALT_MAX - FENCE_MARGIN; default margin 2 with a 2 m fence = no climb at all. Fixed: FENCE_MARGIN 1.0 |
| A11 | confirmed | arming in AltHold worked with the supervisor's minimum-throttle override; also new: arming right after boot fails "Accels inconsistent" until ArduPilot's pre-arm passes (preflight now checks SYS_STATUS PREARM_CHECK) |
| A12 | partly | every LAND ended disarmed with throttle at minimum (supervisor override, or the scripted pilot lowering the stick on touchdown). LAND with the stick centred and no override was not tested: still open |
| A13 | confirmed | relative_alt tracked SIM_STATE true height within ~0.1 m with GPS off and on |
| A20 | partly | arming with FENCE_ENABLE 1 and no GPS worked, and the hop ran; a no-GPS fence breach was not provoked |
| A23, A24 | not tested | |
| A25 | REFUTED (the unsafe way), source-confirmed | radio_loss failed both GPS settings: with MAVLink overrides streaming, ArduPilot's radio failsafe never fired, and the supervisor didn't notice either. RC_Channels::read_input() treats new overrides as fresh input (has_new_overrides), so the RC_FS_TIMEOUT timer never runs out; RC_CHANNELS keeps coming with frozen values. OPEN SAFETY ITEM: see HANDOFF.md |
| A26 | confirmed: RC_CHANNELS shows the OVERRIDDEN value | trace during CLIMB: rc3 1660 (override) while the pilot's stick was 1500 |
| A28 | confirmed: 4 Hz honoured | full_hop: supervisor link heartbeat period 0.247 s |
| A30 | partly | low_battery: supervisor landed on 3.45 V/cell for 1 s before ArduPilot's 5 s voltage timer |
| others (A14-A19, A21, A22, A29) | unchanged: source/spec checks, not exercised by SITL | |

Not reproduced in SITL (scenario injection, not supervisor, needs work): barometer disable (SIM_BARO_DISABLE on both baros didn't make EKF or SYS_STATUS report unhealthy within 5 s, so the supervisor never saw a fault), and uncorrected wind (4 m/s SIM wind drifted the 3 kg model only 0.3 m during a hop, so the 3 m GPS drift check never had anything to catch).
