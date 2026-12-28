# SleepGuard AI

**Catches drowsiness live, from an ordinary webcam.**

SleepGuard watches for closing eyes, yawns, a dropping head and phone use, then turns them into one attention score. Fast local detection runs on every frame, and Gemini takes a closer look at every tenth.

<p align="center"><img src="docs/card.svg" width="420" alt="SleepGuard AI: an eye begins to close and a bell rings"></p>

> **Status: prototype.** It runs in a notebook. Accuracy has not been measured, so don't rely on it for driving or any other safety use.

## How it works

```mermaid
flowchart LR
    W([Webcam]) --> M[MediaPipe<br/>every frame]
    W --> C{{Coordinator agent<br/>every 10th frame}}
    C --> V[Vision agent<br/>Gemini 2.0 Flash]
    C --> A[Alert agent<br/>scoring]
    M & V & A --> H([Live display])
```

## What it watches

| Signal | How it's spotted | Weight in the score |
| :-- | :-- | :-- |
| **Eyes closing** | Eye aspect ratio below 0.22 | 40% |
| **Head dropping or turning** | Head angle from face landmarks | 30% |
| **Yawning** | Mouth aspect ratio above 0.60 | 15% |
| **Phone use** | Hand tracking and Gemini | 15% |

Eyes closed for 15 frames in a row count as sleeping. Every threshold sits in one settings cell, so you can tune it.

**Built with:** Google Agent Development Kit (ADK), Gemini 2.0 Flash, MediaPipe and OpenCV.

## Run it

1. Open `SleepGuard_ADK_Agent.ipynb` in Google Colab, Kaggle or Jupyter.
2. Add your Gemini API key as a secret called `GEMINI_API_KEY`. Don't paste it into the notebook.
3. Run the cells in order and allow camera access.
4. Run the stop cell when you're done, then the next one for a session report.

`SleepGuard_AI.ipynb` is a second version of the notebook.

## Privacy

Every tenth frame is sent to Google's Gemini API for analysis. Only use it on people who have agreed to that.

---

Built by [Magudeshwaran H](https://magudeshhmw.github.io).
