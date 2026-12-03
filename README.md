# just browsing!

**What can the time we spend shopping online tell us about whether we'll actually buy something?**

[Explore the interactive story](https://tientle.github.io/just-browsing/)

We've all spent time scrolling through an online store, looking at products, and deciding whether something is worth buying. But does spending more time browsing actually mean we're more likely to make a purchase? Does it matter whether we've visited the store before?

_Just Browsing_ is an interactive data story exploring online shopping behavior through statistical modeling, data visualization, and scrollytelling.

## The interactive experience

Readers begin by simulating their own online shopping session before exploring patterns across 12,245 real shopping sessions.

The story walks through:

- A simulated shopping experience where readers decide whether to make a purchase.
- Differences in browsing behavior between new and returning visitors.
- How statistical models can help us understand purchasing behavior.
- How adding variables and transforming data can change our conclusions.
- An interactive exploration of estimated purchase probabilities.

## The data

This project uses the [Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) from the UCI Machine Learning Repository.

The analysis focuses on 12,245 shopping sessions from new and returning visitors, examining characteristics such as browsing duration, pages viewed, visitor type, and whether a session ended in a purchase.

## What we found

- Approximately 15.5% of shopping sessions ended in a purchase.
- New visitors purchased more frequently than returning visitors, despite spending less time browsing on average.
- Longer product browsing duration was associated with higher purchase odds.
- The estimated relationship between browsing duration and visitor type changed as we refined our statistical models.
- After accounting for additional session characteristics and log-transforming browsing duration, the interaction between browsing duration and visitor type was no longer statistically significant.

These findings highlight the importance of model specification when interpreting relationships in observational data.

## Statistical approach

We developed four logistic regression models to investigate purchasing behavior:

| Model | Approach                                                                                              |
| ----- | ----------------------------------------------------------------------------------------------------- |
| M1    | Establish a baseline using browsing duration, visitor type, product pages viewed, and weekend visits. |
| M2    | Examine whether the relationship between browsing duration and purchase odds differs by visitor type. |
| M3    | Account for additional shopping session characteristics.                                              |
| M4    | Log-transform browsing duration to better represent its relationship with purchase odds.              |

Models were evaluated using statistical significance, AIC, in-sample AUC, and diagnostic checks.

The original analysis was conducted in R. Interactive probability estimates were reproduced in Python using the final model specification.

[Read the full statistical report](assets/final-report.pdf)

## Built with

- **R:** Statistical analysis and logistic regression
- **Python:** Data preparation and model reproduction
- **JavaScript:** Interactive visualizations and scrollytelling
- **HTML and CSS:** Website structure and visual design
- **GitHub Pages:** Website hosting

The visual design draws inspiration from The Pudding's interactive editorial storytelling, incorporating retro typography, pixel art, and reader participation.

## Run locally

Clone the repository and start a local server:

```bash
git clone https://github.com/tientle/just-browsing.git
cd just-browsing
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Project background

This interactive story was adapted from a collaborative graduate statistics research project at Duke University, with the goal of making statistical modeling and its findings accessible to a broader audience.
