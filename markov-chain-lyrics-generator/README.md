# 🎤 Markov Chain Lyrics Generator & Next-Word Predictor

**Can a simple probability model learn how a songwriter strings words together?** This project profiles a corpus of 361 song lyrics, builds a second-order Markov chain to generate new lines, and adds a type-ahead next-word predictor.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Markov%20chain-0A7D70)
![NLTK](https://img.shields.io/badge/NLTK-VADER-2C62A0)

---

## Pipeline

```mermaid
flowchart LR
    T[(lyrics.txt<br/>361 songs)] --> FE[Feature engineering<br/>characters · words · lines ·<br/>unique words · lexical density]
    FE --> EDA[EDA<br/>distributions · word lengths ·<br/>most common words]
    T --> MC[MarkovRachaita<br/>order-2 chain]
    MC --> GEN[gen_song<br/>new lines, optional start word]
    T --> NW[Next-word model<br/>first words · second words ·<br/>word-pair transitions]
    NW --> TA[Type-ahead demo<br/>Tab accepts a suggestion]
```

## How the Markov chain works

```mermaid
flowchart LR
    S["State = last two words<br/>('i', 'admit')"] --> L[Look up every word<br/>that followed this pair<br/>in the corpus]
    L --> R[Pick one at random<br/>frequent followers are<br/>picked more often]
    R --> N["New state<br/>('admit', 'that')"]
    N --> S
```

## What the text analysis showed

<p align="center">
  <img src="../assets/lyrics-text-metrics.png" width="55%" alt="Distributions of characters, words, lines and unique words per song">
  <img src="../assets/lyrics-most-common-words.png" width="40%" alt="20 most common words">
</p>

- Median word length is **4 letters**; words of 1–5 letters cover **85 %** of all words.
- The most common words are function words (*the, I, you, a, and*), so single-word counts say little about style. Word **pairs** carry it, which is why the chain uses order 2.

## Run it

Save a plain-text corpus as `lyrics.txt` (songs separated by blank lines) next to the notebook; it isn't included because lyrics are copyrighted. The type-ahead demo uses `msvcrt`, so it runs on Windows.

> Generated outputs and raw lyric previews were cleared from the published notebook because the source corpus contains explicit language. Run it locally to see them.

📓 [`markov_lyrics_generator.ipynb`](markov_lyrics_generator.ipynb)

---

[← Back to all simulations](../README.md) · **Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
