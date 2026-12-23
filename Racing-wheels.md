From v0.1.20 a racing wheel steers by its angle, with its pedals, paddles and force feedback (road feel, soft lock,
bumps and the game's rumble). It works with any wheel SDL sees as a joystick (Logitech, Thrustmaster, Fanatec, MOZA,
PXN...); force feedback needs a wheel whose driver offers it.

## Set it up

1. Connect the wheel before starting. Set its rotation in the maker's software (Logitech G HUB, Thrustmaster Control
   Panel, Fanatec, MOZA Pit House) and the same **Wheel rotation** here.
2. Open **Controls** (F1 in game, or **Settings → Controls** on the classic start screen). With a wheel connected, the
   **Racing wheel** rows appear: what the wheel reads now, then the settings below.
3. Press **Calibrate pedals, paddles and buttons** and follow it: press each pedal all the way and let it up, pull
   each paddle, then press the buttons you want for accept, back and pause. **Skip** leaves a step out (a wheel with
   no clutch). Until the calibration runs the pedals do nothing, so a wrong guess can never hold the accelerator down.
4. Race. **Steering lock** is how far you turn for the game's full steering; lower is quicker.

A `gamecontrollerdb.txt` in the game folder is only needed for a custom SDL mapping of the wheel's buttons. **Steer
with the wheel** off makes the wheel a plain controller (a stick and buttons), as its mapping says; from v0.1.27 this
page stays there with it off, so it can be turned back on.

The first-person camera (**P**, or a wheel button set in Controls) suits a wheel: see
[Settings](Settings-and-mkw.ini#screen).

## Settings

All in `[input]` of `mkw.ini`, live.

| Key | Default | Values | What it does |
|---|---|---|---|
| `WHEEL` | 1 | 0, 1 | **Steer with the wheel**; 0 uses its controller mapping instead |
| `WHEEL_RANGE` | 900 | 90–2520 | **Wheel rotation**, lock to lock, as set in the wheel's driver |
| `WHEEL_LOCK` | 180 | 40–1080 | **Steering lock**: the turn, lock to lock, for the game's full steering |
| `WHEEL_DZ_IN` / `WHEEL_DZ_OUT` | 0 / 0 | 0–30 % | Dead zone around the centre / before the lock |
| `WHEEL_LINEARITY` | 1 | 0.3–3 | 1 is straight; higher is finer around the centre and quicker towards the lock |
| `WHEEL_INVERT` | 0 | 0, 1 | For a wheel that reads left as right |
| `WHEEL_THROTTLE_ON` / `WHEEL_BRAKE_ON` | 25 / 40 | 5–95 % | How far the pedal goes down before the kart accelerates / brakes (the game's pedals are on or off) |
| `WHEEL_THROTTLE_PULSE` | 0 | 0, 1 | **Partial throttle**: half travel gives about half the acceleration, by pressing for part of the time |
| `WHEEL_CLUTCH` | none | none, drift, item, brake, accelerate | What the clutch pedal does; drift makes a clutch kick start a drift |
| `WHEEL_PADDLE_LEFT_ACTION` / `WHEEL_PADDLE_RIGHT_ACTION` | item / drift | none, drift, item, brake, accelerate | What each paddle does |
| `WHEEL_PEDAL_DZ_IN` / `WHEEL_PEDAL_DZ_OUT` | 5 / 5 | 0–30 % | Pedal travel ignored at rest / at the end |
| `WHEEL_FFB_ON` | 1 | 0, 1 | Force feedback |
| `WHEEL_FFB` | 100 | 0–200 % | **Overall strength**; lower it if the wheel clips (its strongest forces all feel the same) |
| `WHEEL_FFB_SPRING` | 100 | 0–200 % | **Centring**: light when slow, strong at speed, almost gone in the air (`WHEEL_FFB_AIR`, 15 %) |
| `WHEEL_FFB_ROAD` | 100 | 0–200 % | **Road feel**: the slide's pull through corners and drifts |
| `WHEEL_FFB_BUMPS` | 100 | 0–200 % | **Bumps and hits**: landings, walls, karts and items |
| `WHEEL_FFB_RUMBLE` | 100 | 0–200 % | **Game rumble** played on the wheel |
| `WHEEL_FFB_SOFTLOCK` | 100 | 0–200 % | **Soft lock**: a wall at the steering lock, for a wheel set to a wider rotation |
| `WHEEL_FFB_DAMPER` / `WHEEL_FFB_FRICTION` / `WHEEL_FFB_MIN` | 60 / 30 / 0 | 0–200 / 0–200 / 0–30 % | Weight of the wheel (damper, friction), and the smallest force sent, for belt and gear wheels whose small forces only rattle |
| `WHEEL_FFB_INVERT` | 0 | 0, 1 | **Reverse force**: the game finds the direction by itself with a short nudge in the menus; turn on only if the soft lock pushes past the lock |

The calibration writes the rest: each pedal's axis and travel (`WHEEL_STEER_AXIS`, `WHEEL_THROTTLE_AXIS`,
`WHEEL_THROTTLE_REST`, `WHEEL_THROTTLE_FULL`, `WHEEL_BRAKE_AXIS`, `WHEEL_BRAKE_REST`, `WHEEL_BRAKE_FULL`,
`WHEEL_CLUTCH_AXIS`, `WHEEL_CLUTCH_REST`, `WHEEL_CLUTCH_FULL`), the paddles' buttons
(`WHEEL_PADDLE_LEFT`, `WHEEL_PADDLE_RIGHT`) and the accept, back and pause buttons (`WHEEL_BTN_A`, `WHEEL_BTN_B`,
`WHEEL_BTN_PLUS`). Run it again rather than editing them.

## When it does not work

- **The pedals do nothing**: run the calibration (above).
- **The wheel turns the wrong way, or the soft lock pushes outwards**: `WHEEL_INVERT` or `WHEEL_FFB_INVERT`.
- **No force feedback**: `logs/mkw.log` says what the wheel gave, `input: wheel force feedback effects: …` (`none`:
  nothing) or `SDL_OpenHapticFromJoystick failed`; some wheels only offer it through their maker's driver. A crash in `SDL3.dll` right after Play on v0.1.20: see
  [Troubleshooting](Troubleshooting#racing-wheel-crash-in-sdl3dll-right-after-pressing-play-reading-address-0x30).
- Anything else: [open an issue](https://github.com/adriadam10/mkw-recomp/issues/new/choose) with `logs/mkw.log` and
  the wheel's make and model.
