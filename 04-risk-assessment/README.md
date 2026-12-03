# Risk Matrix Lab

Explore a qualitative matrix for fictional office project delays and cost overruns.

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
Illustrative ordinal score L×I is separate from the probability-based example. For a fictional office delay, expected cost equals event probability multiplied by its cost. Neither calculation is a nuclear PRA.

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
Ordinal ranking is subjective; not a nuclear PRA, accident consequence model or safety decision tool.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
