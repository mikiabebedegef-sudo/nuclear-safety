# Redundancy Lab

Compare abstract independent identical components in fictional non-safety equipment.

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
Series R=rⁿ; parallel R=1−(1−r)ⁿ. Assumes independent components with identical reliability.

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
No common-cause failures, repair, plant systems or real-world design optimization.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
