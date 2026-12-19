# 🎲 Stochastic Simulation Models

Three Monte Carlo and Markov-chain projects built from first principles with NumPy and pandas: a **call-centre queue**, an **inventory decision under random demand**, and a **probabilistic text generator**.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy%20%7C%20pandas-Simulation-013243?logo=numpy&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Operations%20Research-0A7D70)

---

## Projects

| Project | Question it answers | Key result | README |
|---|---|---|---|
| ☎️ **[Able–Baker call centre](able-baker-call-centre-queue)** | Two operators share one queue: how busy are they and how long do callers wait? | Able busy **51.7 %** of the hour; callers who waited waited **1.0 min** on average | [Open](able-baker-call-centre-queue/README.md) |
| 📰 **[Newsvendor inventory](newsvendor-inventory-simulation)** | What does a fixed daily order of 70 papers earn under random demand? | **81.5** profit over 10 days, with 2 loss days and 8.5 lost to stock-outs | [Open](newsvendor-inventory-simulation/README.md) |
| 🎤 **[Markov lyrics generator](markov-chain-lyrics-generator)** | Can word-pair probabilities write new lines and predict the next word? | Order-2 chain generator + type-ahead next-word predictor | [Open](markov-chain-lyrics-generator/README.md) |

## One method, three problems

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    P[Probability tables<br/>from data or assumptions] --> R[Random draws<br/>digits or RNG]
    R --> M[Map draws to events<br/>arrival · service · demand ·<br/>next word]
    M --> S[Step the system<br/>clock · stock · text]
    S --> K[Measure<br/>utilisation · wait · profit ·<br/>generated text]
    K --> W[What-if:<br/>change one input, re-run]
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class P c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class R c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class M c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class S c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class K c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class W c5
```

## Why it matters

These are the building blocks of **decision support**. Before optimising staffing, stock or schedules, you need a model of how randomness in arrivals, service and demand plays out. The same ideas apply to sizing clinic queues and call centres, setting reorder quantities, and capacity planning.

## Run

```bash
git clone https://github.com/nourhanshaaban233-hub/queue-and-inventory-simulation-monte-carlo.git
cd queue-and-inventory-simulation-monte-carlo
pip install -r requirements.txt
jupyter lab
```

The queue and newsvendor notebooks need no data. The lyrics project expects your own `lyrics.txt` corpus (not included).

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
