# ☎️ Able–Baker Call Centre · Two-Server Queue Simulation

**Two operators with different service-time patterns share one stream of callers. How busy is each one, and how long do callers wait?** This is a hand-built Monte Carlo simulation of the classic Able–Baker problem, written step by step in pandas so every random draw and every clock tick can be traced.

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![Method](https://img.shields.io/badge/Method-Monte%20Carlo-0A7D70)
![Topic](https://img.shields.io/badge/Topic-Queueing%20theory-5A48C2)

---

## The system

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    C([Callers arrive<br/>every 1–4 min]) --> Q[[Queue]]
    Q -->|Able free first<br/>or both free| A[👩 Able<br/>2–5 min per call]
    Q -->|only Baker free| B[👨 Baker<br/>2–5 min per call]
    A --> D([Done])
    B --> D
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class C c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class Q c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class A c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class B c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class D c4
```

| Input | Distribution |
|---|---|
| Time between calls | 1 min 25 % · 2 min 40 % · 3 min 20 % · 4 min 15 % |
| Able's service time | 2 min 30 % · 3 min 28 % · 4 min 25 % · 5 min 17 % |
| Baker's service time | 2 min 35 % · 3 min 25 % · 4 min 20 % · 5 min 20 % |

## How the simulation works

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart TB
    P[Probability tables] --> CUM[Cumulative probability →<br/>random-digit ranges 01–100]
    CUM --> RN[Random digits per caller<br/>arrival + service]
    RN --> MAP[Map digits to minutes<br/>rn_to_iat · able · baker]
    MAP --> LOOP[For each caller:<br/>clock = previous + gap<br/>pick the free server<br/>wait = server free − arrival]
    LOOP --> TBL[Simulation table<br/>start · service · end · idle per server]
    TBL --> KPI[Cut at 60 minutes →<br/>utilisation · average wait]
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class P c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class CUM c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class RN c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class MAP c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class LOOP c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class TBL c5
    classDef c6 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class KPI c6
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
