# Flying Pupper flight stack

The supervisor that turns Gemini's flight requests ("hop 0.5 m, hold 3 s") into bounded, pilot-supervised
actions on an ArduPilot flight controller over MAVLink. See `../context/DESIGN.md` for the design.

> **Nothing here has touched hardware.** Every test and demo runs against `flight/fake_vehicle.py`, a
> behavioural stand-in for ArduCopter. It is **not** a physics simulator and **not** ArduPilot SITL. It
> copies the ArduPilot behaviour listed in `../ASSUMPTIONS.md`, and every line of that list has to be
> checked in SITL and on the bench before a flight.

## Setup (once)
```sh
cd flight_stack
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt        # Windows: .venv\Scripts\pip install -r requirements.txt
```

## Tests
```sh
.venv/bin/python -m pytest -q flight/tests        # ~10 s, no hardware, no network beyond 127.0.0.1
.venv/bin/python -m flight.scenarios              # re-runs the end-to-end scenarios and rewrites RESULTS.md
```

## Demos
```sh
.venv/bin/python demo.py                     # normal hop: 0.5 m, hold 3 s, land, disarm
.venv/bin/python demo.py --authority-off     # the safety pilot switches authority off mid-hold → PASSIVE
.venv/bin/python demo.py --gps               # the same with a healthy (fake) GPS: drift check on
.venv/bin/python demo.py --real-time         # wall-clock pacing instead of instant simulated time
```
Each demo starts the fake vehicle, the supervisor and the local service. It then calls `FlightClient.hop()`
over HTTP and prints a timeline: supervisor state, flight mode, altitude, the throttle override it is
sending, armed state, and every decision. In the first demo you should see WAIT_AUTHORITY → ARMING (min
throttle 1000, arm) → CLIMB (1660) → HOLD (1500) → LANDING (LAND, 1000) → LANDED, disarmed. In the second,
HOLD → PASSIVE: from then on the supervisor sends nothing but heartbeats, and the pilot lands it.

## The service
```sh
.venv/bin/python -m flight.service --fake    # supervisor + fake vehicle, API on 127.0.0.1 (token in run/service.json)
```
`FlightClient()` (in `flight/service.py`) reads `run/service.json` and calls `status()`, `hop(h, hold)`,
`land()`, `report_pupper(ok, reason)`, and, for a person at the drone, `new_pack()` after fitting a fresh
pack (it resets the per-pack mAh and armed-time count). The Gemini tools in
`gemini_pupper_work/lab/part7_flight.py` use it.

Hardware (only with the student's OK right then; CONTEXT.md rule 2). Name the port; nothing scans for one.
Each command prints its checklist before opening the port:
```sh
.venv/bin/python -m flight.hw.inventory --port /dev/ttyACM0 --props-off-battery-unplugged     # read-only inventory
.venv/bin/python -m flight.hw.param_dump --port <port> --props-off-battery-unplugged --out live.parm   # read-only param dump
.venv/bin/python -m flight.hw.rc_listen --port <port> --props-off-battery-in --seconds 30   # read-only switch mapping
.venv/bin/python -m flight.service --serial /dev/ttyACM0 --props-off-battery-unplugged        # bench: props off, no battery
.venv/bin/python -m flight.service --serial /dev/ttyACM0 --supervised-flight-test             # only during a supervised flight test
.venv/bin/python -m flight.service --udp 14550                                                # ArduPilot SITL on localhost
```
`--serial` without one of the two flags is refused, and so is `SerialTransport(...)` without `hardware=`.

## Layout
| File | What |
|---|---|
| `flight/config.py` | every limit, timing and threshold (all proposals for the student) |
| `flight/envelope.py` | pure preflight / in-flight checks; each returns None or a reason with the limit's number |
| `flight/telemetry.py` | the snapshot the checks read |
| `flight/link.py` | MAVLink: GCS heartbeat, telemetry cache, altitude sources, throttle-only override, read-only params |
| `flight/transport.py` | in-process and UDP-on-localhost byte transports |
| `flight/supervisor.py` | the hop state machine, aborts, pilot-takeover latch, FAULT, cooldown |
| `flight/service.py` | local JSON API + `FlightClient` |
| `flight/fake_vehicle.py` | the ArduCopter stand-in (tests only) |
| `flight/sim.py`, `flight/scenarios.py` | simulated-time wiring and the end-to-end scenarios |
| `flight/params/` | `safety_params.yaml`, `check.py` (golden-file comparison, .param/.parm parsing) |
| `flight/hw/inventory.py` | read-only firmware/sensor inventory (never run against hardware by Claude) |
| `flight/hw/param_dump.py` | read-only parameter dump (PARAM_REQUEST_LIST/READ only) |
| `flight/hw/rc_listen.py` | read-only RC channel listener for mapping the transmitter switches |
| `flight/hw/serial_transport.py` | USB serial transport; refuses without an explicit hardware mode, prints the checklist |
| `integration/` | patches against the course repo, for TA review (order in integration/README.md) |
| `RESULTS.md` | end-to-end results table |

## Safety properties the code enforces (and tests check)
- The link refuses an override on any channel but 3 (4 only if `allow_yaw_override`), and refuses
  PWM outside min..max. It has no parameter-write function, and never sends forced arm/disarm.
- The supervisor's only flight inputs are channel-3 throttle and a mode change to LAND. It never selects
  ALT_HOLD; the pilot does.
- Every hop is bounded (height from a list, hold ≤ 5 s, timeouts on every phase) and ends in LAND or
  PASSIVE.
- Authority off, or a mode change it didn't make → PASSIVE: one release, then nothing more that flight.
- Flight termination exists only behind an explicit keyword argument, and nothing calls it.
