# Branch Lab

Visualize a fictional quality-control process with two sequential inspection outcomes.

## Run
Open `index.html` in a modern browser. Apply inputs, play or scrub the animation, and export the calculated CSV. No server or network dependency.

![Actual application](preview.jpg)

![Actual results](results.jpg)

## Model
Leaf probabilities: ab, a(1−b), (1−a)c, (1−a)(1−c). Their sum is 1.

## Verification
Five built-in checks run on loading. Optional browser regression: `python test_browser.py` with Playwright and Chromium (set `CHROMIUM_PATH` if needed).

## Limitations
Generic inspection branching only; no facility safety sequence or accident model.

New AI-assisted educational portfolio implementation inspired by coursework, not original university submission or validated safety software.
