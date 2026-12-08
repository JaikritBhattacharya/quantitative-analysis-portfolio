# Improving a mutual fund ranking methodology

The original screen ranks mutual funds by return and Sharpe-ratio percentiles. I wanted to know whether changing the scoring rule would improve the actual shortlist. A better score is only useful if it changes which funds make the cut and those choices hold up in a fair comparison.

## From a ranking rule to a forward test

I compared the original rule with a revised fixed-weight rule for debt funds and a model for equity funds that learns how much weight to give each signal from historical rank correlations. The equity model uses only outcomes already observable at the time of each ranking. In the November 2026 paper pilot, I froze the top-three picks and peer groups before the scheduled entry using public net asset values (NAVs) through October. Each paper portfolio starts with equal weights, so changes in the shortlist drive differences between the portfolios. [Association of Mutual Funds in India NAV history](https://www.amfiindia.com/net-asset-value/nav-download)

## What the first round revealed

- **Credit and duration debt.** The two rules selected the same three funds. That gives me one shortlist to compare with peers. I’ll need a round where the picks differ to evaluate the effect of the revised rule.
- **Core income debt.** The revised rule changed one of the three selections, creating a direct comparison once forward returns are available.
- **Core equity.** The original rule selected three small-cap funds, while the learned model selected funds from other categories. Comparing each shortlist with peers in the same category mix helps me assess how much of any return difference comes from fund selection versus style exposure.

## How I’ll judge the results

The pilot tracks returns before and after modeled trading costs, drawdowns, and performance against broad and category-matched peers. I’ll report disclosed total-return index comparisons when I have verified index levels for the same dates. The first performance check is scheduled for December 2026 month-end. The initial observations describe how the rankings changed. No trades were placed.

[Back to Quantitative Finance & Strategy](investment-research.md)
