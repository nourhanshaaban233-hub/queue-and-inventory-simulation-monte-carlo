# ☎️ Able–Baker Call Centre · Two-Server Queue Simulation

**Two operators with different service-time patterns share one stream of callers. How busy is each one, and how long do callers wait?** This is a hand-built Monte Carlo simulation of the classic Able–Baker problem, written step by step in pandas so every random draw and every clock tick can be traced.

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![Method](https://img.shields.io/badge/Method-Monte%20Carlo-0A7D70)
![Topic](https://img.shields.io/badge/Topic-Queueing%20theory-5A48C2)

---

## The system

```mermaid
flowchart LR
    C([Callers arrive<br/>every 1–4 min]) --> Q[[Queue]]
    Q -->|Able free first<br/>or both free| A[👩 Able<br/>2–5 min per call]
    Q -->|only Baker free| B[👨 Baker<br/>2–5 min per call]
    A --> D([Done])
    B --> D
```

| Input | Distribution |
|---|---|
| Time between calls | 1 min 25 % · 2 min 40 % · 3 min 20 % · 4 min 15 % |
| Able's service time | 2 min 30 % · 3 min 28 % · 4 min 25 % · 5 min 17 % |
| Baker's service time | 2 min 35 % · 3 min 25 % · 4 min 20 % · 5 min 20 % |

## How the simulation works

```mermaid
flowchart TB
    P[Probability tables] --> CUM[Cumulative probability →<br/>random-digit ranges 01–100]
    CUM --> RN[Random digits per caller<br/>arrival + service]
    RN --> MAP[Map digits to minutes<br/>rn_to_iat · able · baker]
    MAP --> LOOP[For each caller:<br/>clock = previous + gap<br/>pick the free server<br/>wait = server free − arrival]
    LOOP --> TBL[Simulation table<br/>start · service · end · idle per server]
    TBL --> KPI[Cut at 60 minutes →<br/>utilisation · average wait]
```

## Results (one 60-minute run)

| KPI | Value |
|---|---|
| **Able's utilisation** | **51.7 %** of the hour busy |
| **Average wait of callers who waited** | **1.0 minute** |

Able is busy only about half the time, so for this demand two operators are more than enough. The model can test what happens with faster arrivals or a slower second operator before changing staffing.

## Notebooks

| Notebook | What it does |
|---|---|
| [`able_baker_simulation.ipynb`](able_baker_simulation.ipynb) | The full simulation with a fixed set of random digits (reproducible), the simulation table, KPIs and a waiting-time histogram |
| [`probability_table_builder.ipynb`](probability_table_builder.ipynb) | A reusable `count_df` function that turns any probability vector into cumulative and random-digit tables, the first step toward a fully random version (work in progress) |

---

[← Back to all simulations](../README.md) · **Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
