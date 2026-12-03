# Dose Units Lab

Convert a numerical value within one radiation quantity: absorbed dose (Gy), equivalent/effective dose (Sv), or activity (Bq).

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
Base value = entered value × 10^exponent. Convert prefixes only, never between Gy, Sv and Bq.

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
Unit education only, not a dose estimate, exposure calculation or medical/radiation protection recommendation.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
