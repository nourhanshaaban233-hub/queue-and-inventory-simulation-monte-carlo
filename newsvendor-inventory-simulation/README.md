# 📰 Newsvendor Problem · Inventory Under Random Demand

**A newsstand buys papers every morning without knowing how many it will sell.** Buy too few and you lose sales; buy too many and you sell the rest as scrap. This Monte Carlo simulation plays out 10 days to measure the daily profit of a fixed order of 70 papers.

*Python, pandas · Monte Carlo simulation*

---

## The model

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    RN1[Random digit] --> NT{Type of news day}
    NT -->|35 %| G[Good]
    NT -->|45 %| F[Fair]
    NT -->|20 %| P[Poor]
    G & F & P --> RN2[Random digit →<br/>demand from that<br/>day type's table]
    RN2 --> D[Demand<br/>40–100 papers]
    D --> PR[Daily profit]
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class RN1,PR c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class NT c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class G c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class F c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class P c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class RN2 c5
    classDef c6 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class D c6
```

### Profit formula

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    S0["<b>Sales</b><br/>Demand × 0.50"]
    S1["<b>− Cost</b><br/>70 papers × 0.33"]
    S2["<b>− Lost profit</b><br/>Papers missing × 0.17"]
    S3["<b>+ Scrap</b><br/>Papers left × 0.05"]
    S4["<b>Daily profit</b><br/>"]
    S0 --> S1 --> S2 --> S3 --> S4
    classDef k0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class S0 k0
    classDef k2 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class S1,S2,S3 k2
    classDef k4 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class S4 k4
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
