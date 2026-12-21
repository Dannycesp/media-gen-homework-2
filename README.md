# Homework 2: Media Agent

An agent gets a GPU and draws a birthday card. Then a judge checks pictures against a brief before a
video may be made.

> **LOCAL setup.** Everything ran on one NVIDIA GB10 (DGX Spark) with a simulated Nebius, not on an
> H100. Counts are real. Seconds are this machine's. Costs are estimates at the course's price.

## What was asked

The [homework](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md)
has six questions in two parts:

- **Q1 to Q3:** give an agent a GPU, first as an Endpoint and then as a Job. Count the tool calls and
  the pictures, and calculate the cost of one picture.
- **Q4 to Q6:** test a judge on three course pictures, then put it in the agent's loop.

If a result does not match an option exactly, the closest one is sent
([line 7](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md?plain=1#L7)).

## What we did

- [code/03-gpu-tools.ipynb](homeworks/02-multi-agent-media-workflows/code/03-gpu-tools.ipynb): the lesson 2.3 notebook with Leo's red bicycle as
  the idea. Answers Q1 to Q3.
- [code/04-judge-loop.ipynb](homeworks/02-multi-agent-media-workflows/code/04-judge-loop.ipynb): the lesson 2.4 notebook with the short brief,
  the full brief and a card with one batch. Answers Q4 to Q6.

Both notebooks are saved with their output. At the end, no Endpoint was left and no Job was running.

## Why

- **An Endpoint** waits for requests and costs money until someone stops it. So the agent stops it, and
  our code stops it again in case the agent forgets.
- **A Job** makes several pictures and stops by itself. The start is paid once for all of them.
- **A judge** only checks what the brief says, so we test it on pictures with a known answer first.
- **Limits are in code, not in the prompt.** The agent can ask for too much, but the tool refuses.

## Results

| Question | Our result | Evidence | Option |
|---|---|---|---|
| Q1. Tool calls | 3 | `start_endpoint`, `generate_image`, `stop_endpoint` | 3 |
| Q2. Pictures from the Jobs | 4 | The call with 6 prompts was refused. The second call, with 4, started the only Job | 4 |
| Q3. Cost of one picture | $0.0317 (estimate) | 220.8 s / 3600 x $2.07 = $0.1270 for the Job, divided by 4 | $0.03 |
| Q4. `PASS` with the short brief | 2 of 3 (local judge) | The picture with a child got `RETRY`. The one with a signature passed, because the short brief does not forbid text | 2 |
| Q5. Matches with the reference | 15 of 15 (local judge) | 5 of 5 on each picture | 15 |
| Q6. Reviews with one batch | 2, no video | Both `RETRY`, and `card.clips` is `None` | 2 |

**Q4 and Q5 used a different judge.** The homework asks everyone to use the same judge model, GLM
([line 100](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md?plain=1#L100)).
We used a local model, Qwen3.8-27B, which the notebook output calls `brain`. The results with GLM may
differ.

**Most of the Q3 cost is waiting.** About 160 of the 221 seconds are the simulated start of the machine.
A typical picture took 4.3 s to draw.

### Our pictures

![Five pictures of Leo's red bicycle](homeworks/02-multi-agent-media-workflows/assets/our-pictures.webp)

One picture from the Endpoint (first), then four from the Job. They are not perfect:

1. An extra loose wheel stands next to the bicycle, and the big bow is on that wheel.
2. No clear mistake.
3. The bicycle is deformed: the back wheel is far too small.
4. Small letters in the bottom left corner, although the prompt says "no text". There is a gift box on
   the handlebars, not a big bow.
5. No big bow on the handlebars. There is a basket in front.

These pictures were not part of Q4 to Q6, which use the course's pictures.

## A small test of other judges

**This is our own extra. The homework does not ask for it**, and it is not in the notebooks. Can a
smaller local model do the judge's work? Each model made 14 reviews: the 3 course pictures three times
each, and our 5 pictures once with a birthday brief.

| Judge | Correct on the course pictures | Same verdict as the 27B on our 5 |
|---|---|---|
| Qwen3.8-27B | 9 of 9 | (reference) |
| Gemma 12B (`gemma4:12b`) | 8 of 9 | 3 of 5 |
| Qwen 4B (`qwen3.5:4b`) | 8 of 9 | 5 of 5 |

- Both small models missed the small signature once.
- The same verdict does not mean the same quality. Some reasons from Qwen 4B were wrong: it saw faces
  in leaves.
- All three passed the deformed bicycle (picture 3). A person still has to look at the pictures.
- The small models were not faster here.
- The judge is a separate agent. It sees only the brief and the picture, not the generator's
  conversation. But in our notebooks the same model also writes the prompts, so it is not a fully
  independent opinion.

The sample is too small for a general conclusion.

## How it differs from Nebius

| Part | Course | Here |
|---|---|---|
| GPU | H100 | One NVIDIA GB10, shared with other services |
| Endpoints and Jobs | Nebius Serverless AI | Containers on this machine, started by a simulator (`localcloud`) |
| Start of a machine | A real one, 157.7 s in the course's measurement | A container that waits the same 157.7 s |
| Picture model | Sana | Sana, the same weights |
| Agent and judge | GLM on Token Factory | Qwen3.8-27B on a local server |
| Price | Billed by Nebius | Not billed: local seconds x the course's $2.07 per hour (H100, spot) |

An H100 should draw faster, so a real run may cost less per picture. The changed lines in
`agent_utils.py` and the import at the top of each notebook are marked `LOCAL:`.

## Sources

- [Homework 2](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md):
  [Q1](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md?plain=1#L33),
  [Q2](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md?plain=1#L46),
  [Q3](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md?plain=1#L68),
  [Q4](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md?plain=1#L88),
  [Q5](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md?plain=1#L115),
  [Q6](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md?plain=1#L138)
- [Lesson 2.2](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/02-multi-agent-media-workflows/02-agent.md?plain=1#L34): the course's model, GLM
- [Lesson 2.3](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/02-multi-agent-media-workflows/03-gpu-tools.md?plain=1#L88): Endpoint and Job as agent tools
- [Lesson 2.4](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/02-multi-agent-media-workflows/04-judge-loop.md?plain=1#L94): the judge and the loop
- [Lesson 1.5](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/01-consistent-media-generation-on-serverless-gpus/05-measuring-costs.md?plain=1#L168): the H100 spot price
