# Quantitative Finance & Strategy

Studying physics and statistics taught me to ask what a familiar measure might be missing. That’s what draws me to finance. A leverage ratio can tell one story about a company while the timing of its cash flows tells another. Two funds can look similar on paper until you put them through the same market scenarios. I like finding a different way to approach those questions, whether that means building a simulation, testing a machine learning model, or looking for signals in less obvious data. Then I build a tool that lets someone see what would change their decision.

## Assess credit risk in technology companies

Heavy upfront investment can make leverage hard to interpret when revenue is still catching up. I built an app that pulls SEC filings, compares leverage and liquidity with peers, and uses a gradient-boosted model to flag patterns associated with historical bankruptcies. A separate Monte Carlo stress test shows how changes in sales, margins, or payment timing affect cash flow. I’d like to test whether signals such as customer renewals or changes in collection timing add information to that filings-based screen.

[Live app](https://credit-fundamentals-analytics.onrender.com/) · [Methods and presentation](credit-analytics.md)

## Compare private-market funds

I built a tool to compare two funds as cash flows, distribution timing, and fee structures change. Paired Monte Carlo draws put both funds through the same scenarios, so an analyst can see when the comparison holds and which assumptions reverse it. A formula-linked Excel export lets the team trace the calculations before making a recommendation.

[Methods and presentation](private-markets.md) · [Interactive app](https://fundperformanceframework.streamlit.app/)

## Screen and rank mutual funds

I built a repeatable screen for comparing funds within peer groups. The public Python version ranks funds using return and Sharpe-ratio percentiles, with synthetic data and tests that make the ranking logic easy to inspect.

[Code, sample data, and tests](https://github.com/JaikritBhattacharya/mutual-fund-ranking-pipeline)

## Testing improvements to mutual fund rankings

I built a forward paper pilot to test whether revised ranking rules improve fund selection. It compares frozen shortlists against broad and category-matched peers to see how much of any performance difference comes from fund selection or style exposure.

[Fund-ranking methodology and paper pilot](fund-ranking-methodology.md)

## Alternative data and applied research

- **Home Course AI.** I combined multispectral satellite imagery, terrain, and weather data to estimate local course conditions. A separate Monte Carlo model simulates 5,000 tee-shot scenarios using shot dispersion, estimated rollout, and mapped hazards to recommend a club and aim point. [Live demo](https://jaikritbhattacharya.github.io/homecourse-ai-palmer/?hole=3) · [Code and yardage book](https://github.com/JaikritBhattacharya/homecourse-ai-palmer)
- **Practice Center.** I built an iOS analytics app for 32 golfers and used regression to examine which practice habits were associated with later tournament performance. [Methods and presentation](practice-center.md) · [App Store](https://apps.apple.com/us/app/practice-center/id6808329318)
- **Environmental data science and forecasting.** My Hamilton projects include satellite-based water-use analysis, time-series forecasting, sensor quality control, and flood-stage monitoring. [Hamilton coursework](../README.md#hamilton-coursework)

[Browse the full project portfolio](../README.md)
