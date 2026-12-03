# Uncertainty Lab

Propagate uncertainty through a fictional measurement total.

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
X and Y are independent normal measurements with equal μ,σ; Z=X+Y has mean 2μ and standard deviation √2σ. Quantiles estimated empirically.

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
Synthetic sampling only; empirical interval is not a regulatory confidence bound.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
