# Anomaly Lab

Fit a one-feature Gaussian baseline to synthetic non-safety equipment readings and score held-out synthetic observations.

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
Fit mean and population standard deviation from synthetic normal training data; anomaly score |x−μ̂|/σ̂. Thresholded scores form an unsupervised baseline, not a deep neural network.

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
Artificial labels for evaluation only. Not a real diagnostic or safety monitoring system, and not a trained industrial AI model.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
