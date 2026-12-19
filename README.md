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
flowchart LR
    P[Probability tables<br/>from data or assumptions] --> R[Random draws<br/>digits or RNG]
    R --> M[Map draws to events<br/>arrival · service · demand ·<br/>next word]
    M --> S[Step the system<br/>clock · stock · text]
    S --> K[Measure<br/>utilisation · wait · profit ·<br/>generated text]
    K --> W[What-if:<br/>change one input, re-run]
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
