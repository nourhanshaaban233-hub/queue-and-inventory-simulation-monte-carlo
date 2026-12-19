# 🎲 Stochastic Simulation Models

Monte Carlo simulations of classic operations-research problems, and a Markov-chain text generator, built from first principles with NumPy and pandas.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy%20%7C%20pandas-Simulation-013243?logo=numpy&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Operations%20Research-0A7D70)

---

## Models

| # | Notebook | Problem | Question it answers |
|---|---|---|---|
| 1 | `01_single_server_queue_simulation` | **Single-server queue** | How busy is the server, and how long do customers who wait actually wait? |
| 2 | `02_double_server_queue_simulation` | **Two-server queue** | How do two servers with different service times share arrivals, and what happens to waiting time? |
| 3 | `03_newsvendor_problem` | **Newsvendor (newspaper) problem** | How many papers should be bought each day to maximise profit under random demand? |
| 4 | `04_markov_chain_lyrics_generator` | **Markov chain text model** | Can first- and second-order word transitions generate new song lyrics and predict the next word? |

## How the queue simulation works

```mermaid
flowchart LR
    A[Probability tables<br/>inter-arrival & service times] --> B[Cumulative probability<br/>+ random-digit ranges]
    B --> C[Generate random numbers<br/>per customer]
    C --> D[Map to inter-arrival<br/>and service times]
    D --> E[Simulation table:<br/>arrival, start, end,<br/>wait, idle time]
    E --> F[KPIs: server utilisation,<br/>average wait, P of waiting]
    F --> G[Histograms &<br/>what-if runs]
```

<p align="center">
  <img src="assets/01_single_server_queue_simulation_c012.png" width="45%" alt="Histogram of customer waiting time in queue">
  <img src="assets/04_markov_chain_lyrics_generator_c019.png" width="45%" alt="Most common words in the lyrics corpus">
</p>
<p align="center"><sub>Waiting-time distribution from the queue simulation · most common words in the lyrics corpus</sub></p>

## Why it matters

These are the building blocks of **decision support**: before optimising staffing, stock or schedules, you need a model of how randomness in arrivals, service and demand plays out. The same ideas run through queue sizing for call centres and clinics, inventory decisions and capacity planning.

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/queue-and-inventory-simulation-monte-carlo.git
cd queue-and-inventory-simulation-monte-carlo
pip install -r requirements.txt
jupyter lab notebooks/
```

Notebooks 1–3 need no data. Notebook 4 expects a plain-text lyrics corpus saved as `lyrics.txt`, which is not included.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
