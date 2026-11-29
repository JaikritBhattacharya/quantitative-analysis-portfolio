# Private Markets Fund Comparison

[Project presentation](private-markets-fund-comparison.pdf) · [Streamlit app (sign-in required)](https://fundperformanceframework.streamlit.app/)

Each time the team had another pair of funds to compare, they had to rebuild much of the same Excel analysis. I built a tool that lets them enter new cash-flow, strategy, and fee assumptions and run the comparison again.

I used paired Monte Carlo draws so both funds face the same simulated market, distribution-timing, and realization conditions. That lets a user check how often the recommendation holds under the assumptions they entered. I also built a formula-linked Excel export so the team can trace the calculation before it recommends a fund. The presentation walks through an example using Fund A and Fund B.
