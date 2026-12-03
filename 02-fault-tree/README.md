# Logic Lab

Explore an abstract AND/OR gate with two independent fictional equipment events.

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
P(A AND B)=ab; P(A OR B)=a+b−ab for independent events.

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
Two unnamed independent events only; no plant systems, dependencies, initiating events or vulnerability analysis.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
