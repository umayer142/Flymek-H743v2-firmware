# UmayerH743v2 firmware builder

Builds ArduPilot (Copter, Heli, Plane, Rover, Sub) for the UMAYER H743 AGRI FC v2 using GitHub Actions.

## Files
- `hwdef/UmayerH743v2/hwdef.dat`, `hwdef-bl.dat` — board pin map (do NOT change pins: the PCB is fixed)
- `defaults/common.parm` — defaults for every vehicle
- `defaults/<vehicle>.parm` — extra defaults per vehicle (copter, heli, plane, rover, sub)
- `.github/workflows/build.yml` — the build

## How to build
1. GitHub > Actions tab > "Build UmayerH743v2 firmware" > Run workflow.
2. ardupilot_ref: e.g. `Copter-4.7.3` or `ArduCopter-stable` (all vehicles share the same commit in a release).
3. vehicles: e.g. `copter plane`.
4. Wait ~30-40 min. Download from the Release page (or the run's Artifacts).

## Flashing
- Normal update: Mission Planner > Setup > Install Firmware > Load custom firmware > `.apj`.
- Blank board: ST-LINK, flash `*_with_bl.hex` with STM32CubeProgrammer.
- Changing vehicle type (Copter <-> Plane) resets parameters: redo all calibrations.

## Notes
- APJ_BOARD_ID 7191 is in a block reserved for another vendor in ArduPilot's board_types.txt. Request an own ID before any public release.
