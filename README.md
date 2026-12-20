# transit-vibration-analysis

Finding the cause of a vibration in a Ford Transit Custom using logged engine data and Python.

## The problem

The van (2017, 2.0 EcoBlue, 105 PS, about 100,000 km) vibrates noticeably when accelerating in 2nd gear between 2,000 and 3,000 rpm. There is no vibration in 1st and 3rd gear, and at most a slight one in 4th.

## Approach

1. **Engine data (current phase):** Analyze FORScan logs and compare the gears at similar engine speed and load. The goal is a reasoned answer to one question: is the engine a likely cause?
2. **Vibration measurement (only if needed):** Build a sensor with an accelerometer and a microcontroller, then match the measured frequencies to engine, shaft or wheel speed.

## Status

- [x] Load and clean the first test ride log
- [ ] Check the real sampling rate
- [ ] Plot the ride together with the vibration notes
- [ ] Detect the gear from engine speed and vehicle speed
- [ ] Compare the gears at similar engine speed and load
- [ ] Compare commanded and actual values (rail pressure, EGR)
- [ ] Record and analyze a second test ride
- [ ] Conclusion: engine likely or unlikely

## Project structure

```
data/raw/     original FORScan logs, never modified
notebooks/    analysis notebooks, one per milestone
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

On Windows, activate the environment with `.venv\Scripts\activate`.