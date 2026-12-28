# Autopilot

A pipeline of AI agents that turned a written task into tested, reviewed code.

I built it and ran it in November 2026 on my own NVIDIA GB10 machine, for one real product, [Akkd](https://github.com/amg15490/akkd). It is stopped now.

I set the rules, the limits and the tests it had to pass. AI agents wrote the code, including most of the pipeline itself.

![How a task moves through Autopilot](assets/pipeline.svg)

## Results

| | |
|---|---|
| Best week, 8 to 14 November | about 370 changes merged |
| Best day, 14 November | 100 merged, 79% passed review the first time |
| Other days | the first-time pass rate was mostly lower |
| Cost | about $2 of model use for each merged task, at API list prices |
| Checks on the pipeline's own code | more than 1,400 |

## What failed, and the rule it left

| What happened | The rule |
|---|---|
| My first team of six agents, led by a small local model, gave 3 usable results out of 13. I had asked for 16 of 20 | Strong models plan and review. Local models get only the jobs they have proved they can do |
| One task was built 22 times, because it carried two labels that said opposite things | Every task has one state, and "stop" always beats "ready" |
| One night, 61 changes were opened and only 22 were merged | Finish before starting: a limit on open work |
| Work stopped for three hours and nobody told me | An hour with nothing merged sends me the reason |
| The chip reached 87.8°C while the sensor I was watching said 76°C | Read the hottest sensor, not the easy one |

## What I measured before trusting it

| Question | What the test showed | Decision |
|---|---|---|
| Can free models take over code review? | They agreed with the main reviewer 91 times out of 156 (58%). My line was 90% | Stopped |
| Can a local model find real bugs? | One scored 91% by answering "not a bug" almost every time. Only 3 of the 103 cases were real bugs, and it missed all 3 | Not used |
| Can local models check product photos? | Two of them checked 360 photos. Any doubt went to a person | Used |
| Does a longer prompt help the builders? | 29 merged against 28, at the same cost | Kept the shorter one |

A high score can hide a model that finds nothing, so I stopped trusting the score alone.

## Still open

I gave all the agents one shared memory of plain text files, and tested it on 20 fixed questions. Answers that named their source went from 75% to 85%, and the text read fell from 28.9K to 8.3K tokens. But right answers did not go up: 11 of 20, against 12 before. My target was 16, so I don't call it solved.

## What no agent could do alone

- Spend money
- Release to the live site
- Change real customer data
- Send a message to a person

Text from outside, like a comment or a web page, was treated as information and never as an instruction.

## Tools

Claude Code, Codex, Python, GitHub, Telegram, and Qwen and Gemma served locally with vLLM.

---

The pipeline's code is private because it was built around the product's own repository. For a small open example, see [agent-review-rules](https://github.com/amg15490/agent-review-rules).
