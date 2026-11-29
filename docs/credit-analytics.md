# Credit Fundamentals & Analytics

A young AI company can spend heavily on infrastructure years before the revenue catches up. That can leave it with high leverage relative to earnings and weak cash flow, even if investors value the company highly. I wanted to know what else a lender could look at to judge whether the company would have enough cash to repay a loan.

[Live app](https://credit-fundamentals-analytics.onrender.com/) · [Project presentation](credit-fundamentals-and-analytics.pdf)

I started with the fundamentals. Using ideas from *The Credit Investor’s Handbook*, I built a tool that pulls SEC filings and compares a company’s leverage, liquidity, and cash conversion with those of its peers. That gives an analyst a way to see which figures are unusual and where to look more closely.

I then trained a gradient-boosted model on historical filings from public technology companies to look for combinations of measures associated with bankruptcy within a year of filing. I wanted to see whether a combination of signals could flag risk that would be easy to miss when checking one ratio at a time. The app shows which inputs moved the model’s score. A separate Monte Carlo simulation varies sales, margins, and payment timing to show when lending assumptions would break down. The presentation walks through the analysis using Keysight.

This is the kind of problem I want to work on long term. I want to build alternative-data products that help analysts find signals they wouldn’t ordinarily see in a financial statement. For credit, I’d like to test whether information such as changes in collection timing, customer renewals, or backlog can improve a risk screen built on filings. I started with public financials here so I have something concrete to compare those signals against.
