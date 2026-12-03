# Sensitivity Lab

Explore how three independent synthetic inputs influence a fictional linear measurement response.

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
Y=aX₁+bX₂+cX₃; independent standard normal X. Population correlation ρ(Xᵢ,Y)=coefficient/√(a²+b²+c²).

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
Linear synthetic benchmark; correlation is not causal inference or a facility sensitivity analysis.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
