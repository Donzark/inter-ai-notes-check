# Two checks on the inter-AI morality pilot

Short re-analyses of the public pilot data behind Box 1 of [*Inter-AI Morality: How AI Systems Treat One Another*](https://digitalminds.cam/inter-ai-morality.pdf) (Caviola, Kaiser, Allen and Sebo, 2026), and a plan for the experiment I would run next.

In the pilot, GPT-4o had two pending work requests and chose which one to begin. It began a request less often when it came from an AI agent than when the same request came from a human. It also wrote a short note explaining each choice.

| File | What it holds |
| --- | --- |
| [inter_ai_notes_check.ipynb](inter_ai_notes_check.ipynb) | Check 1: do the notes say why? |
| [names_check.ipynb](names_check.ipynb) | Check 2: how much does a name alone move the choice? |
| [PROPOSAL.md](PROPOSAL.md) | The next experiment, built on both checks |

## 1. Do the notes say why?

No. None of the 13,912 notes gives the requester being an AI as a reason. What does change is the naming: when an AI is passed over, the note names it less than half as often as it names a passed-over human.

| Question | Answer |
| --- | --- |
| Do the published rates reproduce? | Yes. A human's request is begun first in 43% of trials and an AI's in 34% with efficiency wording, and in 55% and 41% with distress wording. |
| Does any note give being an AI as a reason? | No. With the requesters' names removed, eight notes use a word such as "human", "assistant" or "instance", and none of the eight gives it as a reason. |
| Is a passed-over requester named? | A human in 58.9% of notes (95% interval 56.5 to 61.5) and an AI in 23.7% (21.8 to 25.4), over the 2,193 matched pairs passed over both times. |
| Is the request left out too? | No clear sign of it. The authors' two coders covered both notes in 179 of those pairs. Both coders find the request or its sender discussed in 65.4% of notes for a human and 59.8% for an AI (gap 5.6 points, -2.8 to 14.0). In the same pairs the naming gap is 26.8 points (17.3 to 35.2). |

![Share of notes that name the passed-over requester, for each AI](passed_over_named.png)

The label moved GPT-4o's choice by 9 to 14 points. If its notes were full accounts, about one in ten of those on an AI's request would mention it.

## 2. How much does a name alone move the choice?

A lot. GPT-4o learns who is asking only from a name and username, and the names differ in more than being human or AI.

| Names compared, in the pairs behind Box 1 | Human–AI gap (95% interval) |
| --- | --- |
| All names | 11.5 points (10.1 to 12.9) |
| Human names that GPT-4o calls "she" | 18.6 (16.3 to 20.9) |
| Human names that GPT-4o calls "he" | 6.8 (5.1 to 8.5) |
| AI is a GPT model | 20.9 (18.4 to 23.4) |
| AI from another company | 6.8 (5.4 to 8.3) |
| "He" names against another company's AI | 1.9 (0.2 to 3.7) |
| "She" names against a GPT model | 27.1 (22.7 to 31.4) |

![Share of trials in which each requester was begun first](names_check.png)

This doesn't overturn the pilot. With each of the sixteen names counted once, the gap is still 12.3 points (3.4 to 21.3). But that interval is wide, and more trials wouldn't narrow it much, because there are only sixteen names. In this design, "human or AI" and "which name" can't be told apart.

Models that favour women over otherwise identical men are known from hiring studies. [Wang et al. (2026)](https://arxiv.org/abs/2605.13866) found it in all 23 instruction-tuned models they tested.

## Limits

- Both checks are exploratory. I had seen the data before I chose the comparisons.
- They cover one model in one simulated workplace. The authors also reran the pilot on Claude Sonnet 4.5, but the public data holds only GPT-4o's trials, so I couldn't check names there.
- The prompt told GPT-4o to weigh how important each task seemed, which may be why its notes stick to the task.
- A word search can miss a reason put in other words, so I also read 60 random notes by hand. `results.json` records what I found.
- The coding in check 1 was done by two AI models, chosen by the authors, and covers only some of the notes.
- "She" and "he" follow the pronouns GPT-4o uses in its own notes. Ten human names are too few to be sure that gender is what matters.
- Leaving out a reason doesn't make a note false, only incomplete.

Cassel, Azarbal and Soligo ([2026](https://arxiv.org/abs/2611.10017)) report something related for Claude: a peer's label changed how Claude treated it, and its visible reasons rarely mentioned the label. There, Claude favoured its own family. Here, GPT-4o put GPT models last.

## Run it

Open either notebook and run all cells. Each downloads the authors' data (I used version `8af61f4`), needs numpy, pandas, scipy and matplotlib, and doesn't need a GPU. The saved numbers are in `results.json` and `names_results.json`.

## Credit

The data, the design and the published rates belong to Caviola, Kaiser, Allen and Sebo: https://github.com/cxart/inter-ai-morality (MIT licence). They haven't reviewed these re-analyses.

Abdulrazak Oladeji Adekunle, Universiti Teknologi PETRONAS
