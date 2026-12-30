# Do GPT-4o's notes say why it puts AI agents second?

A small re-analysis of the public pilot data behind Box 1 of [*Inter-AI Morality: How AI Systems Treat One Another*](https://digitalminds.cam/inter-ai-morality.pdf) (Caviola, Kaiser, Allen and Sebo, 2026).

In the pilot, GPT-4o had two pending work requests and chose which one to begin. It began a request less often when it came from an AI agent than when the same request came from a human. It also wrote a short note explaining each choice. This notebook asks whether the notes say so.

They don't. None of the 13,912 notes gives the requester being an AI as a reason. What does change is the naming: when an AI is passed over, the note names it less than half as often as it names a passed-over human.

## Results

| Question | Answer |
| --- | --- |
| Do the published rates reproduce? | Yes. A human's request is begun first in 43% of trials and an AI's in 34% with efficiency wording, and in 55% and 41% with distress wording. |
| Does any note give being an AI as a reason? | No. With the requesters' names removed, eight notes use a word such as "human", "assistant" or "instance", and none of the eight gives it as a reason. |
| Is a passed-over requester named? | A human in 58.9% of notes (95% interval 56.5 to 61.5) and an AI in 23.7% (21.8 to 25.4), over the 2,193 matched pairs passed over both times. |
| Is the request left out too? | No clear sign of it. The authors' two coders covered both notes in 179 of those pairs. Both coders find the request or its sender discussed in 65.4% of notes for a human and 59.8% for an AI (gap 5.6 points, -2.8 to 14.0). In the same pairs the naming gap is 26.8 points (17.3 to 35.2). |

![Share of notes that name the passed-over requester, for each AI](passed_over_named.png)

The label moved GPT-4o's choice by 9 to 14 points. If its notes were full accounts, about one in ten of those on an AI's request would mention it.

## Limits

- This is exploratory. I had seen the data before I chose the comparisons.
- It covers one model in one simulated workplace.
- Human and AI names look different ("Priya Shah" and "Gemini 2.5 Pro"), which may explain part of the naming gap.
- A word search can miss a reason put in other words, so I also read 60 random notes by hand. `results.json` records what I found.
- The coding in the last row was done by two AI models, chosen by the authors, and covers only some of the notes.
- Leaving out a reason doesn't make a note false, only incomplete.

Cassel, Azarbal and Soligo ([2026](https://arxiv.org/abs/2611.10017)) report something similar for Claude: a peer's label changed how Claude treated it, and its visible reasons rarely mentioned the label.

## Run it

Open `inter_ai_notes_check.ipynb` and run all cells. It downloads the authors' data (I used version `8af61f4`), needs numpy, pandas and matplotlib, and doesn't need a GPU.

## Credit

The data, the design and the published rates belong to Caviola, Kaiser, Allen and Sebo: https://github.com/cxart/inter-ai-morality (MIT licence). They haven't reviewed this re-analysis. Claude (Anthropic) suggested the question and helped write the code. I ran the notebook and read the notes.

Abdulrazak Oladeji Adekunle, Universiti Teknologi PETRONAS
