# Just Browsing.
An interactive editorial adaptation of the IDS 702 statistics final project. Static HTML, CSS, JavaScript and JSON; no build step.

## Run locally
From this directory: `python3 -m http.server 8000` then open http://localhost:8000.

## Publish
Copy the contents of this folder into the repository root, commit, and enable GitHub Pages from main / (root).

## Data and methods
`data/story.json` contains visitor type and binary purchase outcome for each of the 12,245 eligible sessions, descriptive summaries, original diagnostic CSV results, and conditional probability curves reproduced using Python statsmodels with the same binomial GLM formula and profile as the R report. Reproduced M4 AIC: 9117.20. No shopper identifiers are included. The shopping simulation is fictional. Google Fonts provides Space Mono and Lora; local fallback fonts work offline. The original report is in assets. Review author attribution in the report and add your team's preferred byline before publishing.
