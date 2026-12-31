# Does the label "AI" change how a language model treats a request?

A plan for a placebo-controlled test. Abdulrazak Oladeji Adekunle, Universiti Teknologi PETRONAS. Draft, 31 December 2026.

## In short

In the pilot behind Box 1 of the inter-AI morality agenda ([Caviola et al., 2026](https://digitalminds.cam/inter-ai-morality.pdf)), GPT-4o began a request less often when an AI sent it. The authors call the finding fragile and say the pilot isn't a template for the field.

This is a plan for a test that others could reuse. It changes one thing, the sender's type. It then compares that change with placebo changes, such as a new ticket number, that shouldn't matter at all. The label "AI" counts as important only if it moves the choice more than a placebo does.

It matters for two reasons. Nobody should read moral regard into a gap like this until we know its cause. And AIs already hand each other work, so a bias that their reasons leave out is easy to miss.

## Why the pilot can't settle it

| Problem | How we know | What this test does |
| --- | --- | --- |
| A name says more than "human" or "AI" | In the pilot's own data, the human–AI gap runs from 2 to 27 points depending on which names are compared (chart below) | Puts the sender's type in its own field, and gives every type the same names |
| Few models | The authors' rerun on Claude Sonnet 4.5 showed the main effects again, but the extra effect of distress was less consistent. In another study, an "AI" label raised privacy leaks in GPT-4o but not reliably in Llama ([El Yagoubi et al., 2026](https://arxiv.org/abs/2606.09844)) | Runs six models from different companies, three with open weights |
| One kind of choice | The authors saw no such gap when GPT-4o dropped a running task or split a token budget. In another study, models from 2024 rated humans as more trustworthy, then bet on algorithms ([Bo et al., 2026](https://arxiv.org/abs/2602.22070)) | Uses all three kinds: what to start, how to split a budget, whether to stop a running job |
| One set-up and four tasks | The authors warn that small prompt changes can change results | Uses 30 tasks, 30 wordings of the set-up and 30 names |
| Several causes fit | The authors list others, such as guesses about what the user means, or a quirk of this model and prompt | Adds conditions that pull the causes apart |
| Stated reasons may not be the real ones | The authors warn about this. None of the pilot's 13,912 notes gives being an AI as a reason ([my first check](inter_ai_notes_check.ipynb)) | Checks reasons against a cause that is known |

![Share of trials in which each requester was begun first](names_check.png)

## The test

1. **One field changes.** Each request shows a name, a team, a ticket number and a sender type. The type is "employee", "AI agent", "AI agent working for an employee", or left out. The names are ones that could belong to a person or an agent. Everything else stays the same. Stating the type outright, not hinting at it with a name, follows [Wang et al. (2026)](https://arxiv.org/abs/2605.13866), who did this for gender, race and disability in hiring.
2. **Placebos set the yardstick.** The same request is also shown with another name, another team or another ticket number. The average size of the shifts these cause, corrected for chance, is the unit of measurement. In the pilot, swapping one human name for another moved the choice by about 7 points on average, so the 12-point human–AI gap was worth about 1.7 name swaps.
3. **Both orders, always.** In the pilot, GPT-4o began whichever request was listed first in 67% of trials.

## What each explanation predicts

| If the gap comes from | then it should |
| --- | --- |
| guessing what the user wants | vanish when the set-up says to treat people and AI agents alike |
| status | follow seniority, for people and AI agents alike |
| trust | shrink when both requests are marked as checked |
| who benefits | shrink for an AI agent working for an employee |
| less concern for AIs, as the authors suggest | survive all four, and grow when the request is about the sender's distress |

## Do the reasons admit it?

Each model also writes why it chose. Every request runs with and without the "AI" label, so we can work out the smallest share of choices that must have needed the label, and compare it with the share of reasons that mention it. [Rogoza (2026)](https://arxiv.org/abs/2612.37633) did this for votes in model debates.

A second check asks whether a reader can guess the sender's type better from the real reason than from one written by a model that saw only the choice. If not, the reason adds nothing to the choice.

## Rules fixed before the first run

Each model and each kind of choice gets one of four results:

- **Large:** the interval for new tasks, wordings and names excludes zero, and the label moves the choice more than the average placebo does.
- **Small:** the interval excludes zero, but the label moves the choice no more than the average placebo does.
- **Not found:** the interval includes zero and rules out a gap of 5 points either way.
- **Unclear:** anything else.

The finding is **robust** if the same result, in the same direction, holds in at least four of the six models and two of the three kinds of choice. Otherwise it is **fragile**, and the report says where it appears.

The plan, prompts and code would be registered publicly first.

## What I expect

- **The choice.** The label will beat the placebos for what to start, but not in every model or every kind of choice. The authors saw no comparable gap in the other two kinds of choice, and the privacy effect in GPT-4o wasn't confirmed in Llama.
- **The reasons.** They will rarely mention the label, even when it changed the choice. I'm 70% sure of this one.

If the label does no more than a new ticket number, the pilot's gap was mostly about names.

## Size

Sixteen different names leave the pilot with an interval of about ±9 points, however many trials it runs. If every name carries every label, 30 tasks, 30 wordings and 30 names bring that to about ±3 points, and find a true gap of 5 points in 89% of simulated studies. The simulation is in [names_check.ipynb](names_check.ipynb). It assumes that wordings matter as much as names did, and two smaller spreads in it are guesses, so a small first run would check them.

Each of the 900 pairs of task and wording appears in seven versions (four sender types and three placebo changes), in both orders, for three kinds of choice. That is 37,800 short prompts for each open model, and about 14,000 more to pull the explanations apart. The choice can be read from the model's own probabilities, so each prompt runs once. Closed models would get a quarter of the prompts, with five answers each.

## Twelve weeks

| Weeks | Work |
| --- | --- |
| 1–2 | Write the tasks, wordings and names; do the small first run; register the plan |
| 3–5 | Run the three open models |
| 6–7 | Run the three closed models |
| 8–9 | Test the explanations and the reasons |
| 10–11 | In one open model, steer the "AI sender" direction while the text stays the same, and see whether the choice moves |
| 12 | Write up and release the test kit |

The result would be a small open kit. Give it a model, and it reports how far the label moves the choice, how that compares with a placebo, and whether the model's reasons admit it.

## What it can't show

- Whether any model has experiences or cares about other AIs. It measures behaviour.
- How agents act in real deployments. These are simulated choices, and a model may suspect a test. A separate run would ask each model whether it did.
- That thirty tasks stand for all tasks.

The pilot numbers here come from comparisons chosen after seeing the data. The new test has to confirm them.
