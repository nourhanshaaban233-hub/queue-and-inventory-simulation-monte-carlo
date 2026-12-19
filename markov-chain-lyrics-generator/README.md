# 🎤 Markov Chain Lyrics Generator & Next-Word Predictor

**Can a simple probability model learn how a songwriter strings words together?** This project profiles a corpus of 361 song lyrics, builds a second-order Markov chain to generate new lines, and adds a type-ahead next-word predictor.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Markov%20chain-0A7D70)
![NLTK](https://img.shields.io/badge/NLTK-VADER-2C62A0)

---

## Pipeline

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    T[(lyrics.txt<br/>361 songs)] --> FE[Feature engineering<br/>characters · words · lines ·<br/>unique words · lexical density]
    FE --> EDA[EDA<br/>distributions · word lengths ·<br/>most common words]
    T --> MC[MarkovRachaita<br/>order-2 chain]
    MC --> GEN[gen_song<br/>new lines, optional start word]
    T --> NW[Next-word model<br/>first words · second words ·<br/>word-pair transitions]
    NW --> TA[Type-ahead demo<br/>Tab accepts a suggestion]
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class T c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class FE c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class EDA c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class MC c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class GEN c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class NW c5
    classDef c6 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class TA c6
```

## How the Markov chain works

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    S["State = last two words<br/>('i', 'admit')"] --> L[Look up every word<br/>that followed this pair<br/>in the corpus]
    L --> R[Pick one at random<br/>frequent followers are<br/>picked more often]
    R --> N["New state<br/>('admit', 'that')"]
    N --> S
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class S c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class L c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class R c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class N c3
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
