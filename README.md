# UAV Design Validator

A browser-based feasibility checker and 3D flight viewer for fixed-wing electric UAVs. Enter your aircraft, battery, thrust data and mission, and it tells you whether the design can take off, cruise, finish the mission and land, and why not if it can't.

**Live demo:** https://sau-sudo.github.io/UAV-Design-Validator/

## Why use it
- **Catch mistakes early:** test stall margin, thrust, take-off and landing roll, and energy before spending money or build time.
- **Clear reasons:** every result is PASS, WARNING, FAIL or INSUFFICIENT_DATA, with an explanation of what to fix.
- **Real conditions:** try headwind, crosswind and a gust against your runway length and mission distance.
- **Compare designs fast:** change battery, wing area or mass and see the effect at once.
- **Competition limits:** flags designs over your maximum mass or wingspan.
- **Easy to share:** one HTML file, no install, with a 3D view that is simple to explain to judges and teammates.

## Features
- Feasibility engine with static CG range check and battery current check.
- Mission inputs: cruise altitude and distance, runway heading, wind, crab limit and a single gust.
- 3D viewer with perspective, front, side and top cameras, follow mode, time scrubber and live HUD.
- Synthetic, estimated and assumed inputs are flagged, not hidden.
- Built-in verification tests, run from the page.

## How to use
1. Open the live demo, or download `index.html` and open it in any modern browser.
2. Fill in the left panel. The sample thrust map is synthetic, so replace it with your own motor and propeller data.
3. Press **Start simulation** and read the Calculated and Diagnostics panels.
<img width="1916" height="911" alt="Screenshot 2026-12-01 192803" src="https://github.com/user-attachments/assets/d7f70e25-a0bb-4c8a-9f47-bbd3c414f959" />

## Built with
HTML, CSS, JavaScript and Three.js (bundled into one file).

## Limitations
A preliminary design tool, not a certified simulator or crash predictor.
- Simple point-mass model with no pitch, roll or yaw dynamics.
- No CFD or flight-test validation. Accuracy depends on the data you enter.
- Competition checks cover mass and span only, not a full rulebook.

## Author
Saurabh, Mechanical Engineering, Muthoot Institute of Technology and Science

## License
MIT

## License
MIT
