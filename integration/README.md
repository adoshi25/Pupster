# Patches against the course repo (gemini_pupper), for TA review

Apply in this order from the course repo's root. Together they reproduce `gemini_pupper_work/` exactly (apart from its `.gitignore` lines for .venv and .pytest_cache).

```sh
git apply flight_stack/integration/gemini_pupper.patch        # lab/part7_flight.py, LAB_MODULES line, desk tests
git apply flight_stack/integration/robot_api_interlock.patch  # robot_api.py interlocks (FOR TA REVIEW)
git apply flight_stack/integration/pupper_battery.patch       # Pupper battery check in hop's preflight
git apply flight_stack/integration/stop_guard.patch           # stop.sh lands the drone first or refuses (robot/flight_guard.py)
git apply flight_stack/integration/pilot_action.patch         # flight_status reads out the supervisor's pilot_action (D-land-1)
```

Checks after applying: `python3 lab/test.py robot` (36), `python3 robot/test_flight_tools.py` (43),
`python3 robot/test_flight_guard.py` (13).
