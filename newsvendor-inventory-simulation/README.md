# 📰 Newsvendor Problem · Inventory Under Random Demand

**A newsstand buys papers every morning without knowing how many it will sell.** Buy too few and you lose sales; buy too many and you sell the rest as scrap. This Monte Carlo simulation plays out 10 days to measure the daily profit of a fixed order of 70 papers.

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![Method](https://img.shields.io/badge/Method-Monte%20Carlo-0A7D70)
![Topic](https://img.shields.io/badge/Topic-Inventory%20decisions-E07A5F)

---

## The model

```mermaid
flowchart LR
    RN1[Random digit] --> NT{Type of news day}
    NT -->|35 %| G[Good]
    NT -->|45 %| F[Fair]
    NT -->|20 %| P[Poor]
    G & F & P --> RN2[Random digit →<br/>demand from that<br/>day type's table]
    RN2 --> D[Demand<br/>40–100 papers]
    D --> PR[Daily profit]
```

### Profit formula

```
Daily profit = sales revenue − cost of papers − lost profit from excess demand + scrap revenue
```

| Parameter | Value |
|---|---|
| Papers bought per day | 70 |
| Cost per paper | 0.33 |
| Selling price | 0.50 |
| Scrap value of unsold papers | 0.05 |

## Results (10 simulated days)

| Day | News type | Demand | Daily profit |
|---|---|---|---|
| 1 | poor | 40 | −1.6 |
| 2 | good | 70 | 11.9 |
| 3 | fair | 60 | 7.4 |
| 4 | good | 90 | 18.5 |
| 5 | fair | 90 | 18.5 |
| 6 | fair | 50 | 2.9 |
| 7 | fair | 40 | −1.6 |
| 8 | good | 80 | 15.2 |
| 9 | fair | 50 | 2.9 |
| 10 | good | 60 | 7.4 |

**Total over 10 days: 81.5 · average 8.15 per day.** Two days lose money (demand of 40). On days 4, 5 and 8, demand exceeded the 70 papers on hand, which cost 8.5 in lost profit.

## Next step

Repeat the run for order sizes 50–100 over many more days to find the quantity with the highest expected profit, the classic newsvendor optimum.

📓 [`newsvendor_simulation.ipynb`](newsvendor_simulation.ipynb)

---

[← Back to all simulations](../README.md) · **Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
