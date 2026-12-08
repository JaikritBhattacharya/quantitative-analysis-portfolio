# Investment Research Portfolio

I build tools for investment decisions where the answer depends on the data and the assumptions. My work covers private fund comparisons, credit risk, and fund screening. I’m interested in where machine learning and alternative data can add information beyond a financial-statement or returns-based baseline.

## Compare private-market funds

I built a tool to compare two funds as cash flows, distribution timing, and fee structures change. Paired Monte Carlo draws put both funds through the same scenarios, so an analyst can see when the comparison holds and which assumptions reverse it. A formula-linked Excel export lets the team trace the calculations before making a recommendation.

[Methods and presentation](private-markets.md) · [Interactive app (sign-in required)](https://fundperformanceframework.streamlit.app/)

## Assess credit risk in technology companies

Heavy upfront investment can make leverage hard to interpret when revenue is still catching up. I built an app that pulls SEC filings, compares leverage and liquidity with peers, and uses a gradient-boosted model to flag patterns associated with historical bankruptcies. A separate Monte Carlo stress test shows how changes in sales, margins, or payment timing affect cash flow. I’d like to test whether signals such as customer renewals or changes in collection timing add information to that filings-based screen.

[Live app](https://credit-fundamentals-analytics.onrender.com/) · [Methods and presentation](credit-analytics.md)

## Screen and rank mutual funds

I built a repeatable screen for comparing funds within peer groups. The public Python version ranks funds using return and Sharpe-ratio percentiles, with synthetic data and tests that make the ranking logic easy to inspect.

[Code, sample data, and tests](https://github.com/JaikritBhattacharya/mutual-fund-ranking-pipeline)

## Alternative data and applied research

- **Home Course AI.** I combined multispectral satellite imagery, terrain, and weather data to estimate local course conditions. A separate Monte Carlo model simulates 5,000 tee-shot scenarios using shot dispersion, estimated rollout, and mapped hazards to recommend a club and aim point. [Live demo](https://jaikritbhattacharya.github.io/homecourse-ai-palmer/?hole=3) · [Code and yardage book](https://github.com/JaikritBhattacharya/homecourse-ai-palmer)
- **Practice Center.** I built an iOS analytics app for 32 golfers and used regression to examine which practice habits were associated with later tournament performance. [Methods and presentation](practice-center.md) · [App Store](https://apps.apple.com/us/app/practice-center/id6808329318)
- **Environmental data science and forecasting.** My Hamilton projects include satellite-based water-use analysis, time-series forecasting, sensor quality control, and flood-stage monitoring. [Hamilton coursework](../README.md#hamilton-coursework)

[Browse the full project portfolio](../README.md)
