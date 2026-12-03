# Reliability Lab

Explore exponential and Weibull lifetime models for a fictional replaceable industrial component.

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
R(t)=exp(−(t/η)^β); F=1−R. β=1 gives exponential reliability. The plotted horizon is not a maintenance recommendation.

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
Illustrative independent lifetime distribution; no real facility data or maintenance guidance.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
