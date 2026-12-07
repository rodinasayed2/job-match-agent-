# LLM Choice: Rezq Job Match Assistant

Choosing the model behind the worker-facing agent: one that holds a short conversation in Egyptian Arabic, calls five tools reliably, answers fast enough for a voice-first worker on a phone, and costs little at modest volume.

All model names, prices, and capability claims below were read from the sources linked in each row on **7 December 2026**. Nothing here comes from memory: model line-ups and prices move, so re-check the pricing pages before you commit.

## The three candidates

Three models from three providers, all in the cheap, high-volume tier, because the job is short conversations with tool calls, not long reasoning:

| | **GPT-6 Luna** (OpenAI) | **Claude Haiku 5.5** (Anthropic) | **Gemini 3.5 Flash-Lite** (Google) |
| --- | --- | --- | --- |
| Model ID | `gpt-6-luna` | `claude-haiku-5-5` | `gemini-3.5-flash-lite` |
| Input / output, per 1M tokens | $0.10 / $0.50 | $0.10 / $0.50 (prompts up to 100k tokens); $0.50 / $2.50 above | $0.30 / $2.50 |
| Egyptian Arabic | No published Egyptian-dialect score. Best multilingual score of the three (Global MMLU Lite 92.0). Independent Arabic sample: 2 of 5. | No published Egyptian-dialect score. Arabic scores 96.6% of its own English score on Anthropic's 42-language table. Not in the independent Arabic sample. | No published Egyptian-dialect score. Global MMLU Lite 89.5. Independent Arabic sample: 1 of 5. |
| Function calling / tools | Supported (`function_calling`, `structured_outputs`); use the Responses API | Supported (tool use on the Messages API, `tools` array) | Supported (`Function calling`, `Structured outputs`) |
| Latency (measured) | Max effort: 45.94s to first answer token, 154 tok/s. Low effort: 1.84s to first answer token, 128 tok/s, lowest time per task of any model Artificial Analysis tracks (0.4 min). | Max effort: 182.89s to first answer token, 254 tok/s, described as slow per task and very verbose. Low effort: 6.80s to first answer token, 220 tok/s, 2.1 min per task. Anthropic rates it "Fastest" within its own line-up. | 5.02s to first answer token, 342 tok/s, described as quick per task and concise. |

Sources for each column, in order:

- **GPT-6 Luna** prices and capabilities: <https://developers.openai.com/api/docs/models/gpt-6-luna>; price table also at <https://developers.openai.com/api/docs/pricing>. The model page lists `function_calling` and `structured_outputs` under supported features, and notes that the Responses API carries built-in tools and function calling while Chat Completions supports function calling only with `reasoning_effort` set to `none`.
- **Claude Haiku 5.5** prices and capabilities: <https://platform.claude.com/docs/en/models/haiku-5-5/overview> and <https://platform.claude.com/docs/en/about-claude/pricing>. Tool use: <https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview>.
- **Gemini 3.5 Flash-Lite** prices and capabilities: <https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash-lite> and <https://ai.google.dev/gemini-api/docs/pricing>.
- **Global MMLU Lite** scores (15 languages, MMLU questions): <https://www.benchmarkalmanac.com/benchmarks/global-mmlu-lite/> (scores the page attributes to the Kaggle leaderboard).
- **Anthropic's 42-language Global-MMLU table**, where Arabic is 96.6% of English for Haiku 5.5: <https://platform.claude.com/docs/en/build-with-claude/multilingual-support>.
- **Independent Arabic sample** (five Arabic questions, low reasoning, run 2 October 2026): <https://whizi.io/resources/best-ai-for-arabic/>. It scores GPT-6 Luna at 2 of 5 and Gemini 3.5 Flash-Lite at 1 of 5; Claude Haiku 5.5 was not in its 17 models. The page itself warns that five questions is a small sample.
- **Latency**: <https://artificialanalysis.ai/models/gpt-6-luna>, <https://artificialanalysis.ai/models/claude-haiku-5-5>, <https://artificialanalysis.ai/models/gemini-3-5-flash-lite>, and the cross-model summary at <https://artificialanalysis.ai/models>.

## What the evidence does and does not show

**Egyptian Arabic is not measured for any of the three.** No public benchmark I could find scores these exact models on Egyptian Arabic. The closest public work is a dialect benchmark that covers Egyptian but only evaluates open-weight models of 1B to 13B parameters (<https://aclanthology.org/2026.lrec-1.251.pdf>). Dialect results for other models from the same providers spread widely, which is a reason to measure rather than assume: on Jais 3's published dialect scores, Gemini 3.8 Flash scores 87.3, GPT-5.6 Sol 85.8, and Claude Sonnet 5 78.8 (<https://ifm.ai/blog/jais3/>). Those are different models from our three, so the numbers say only that dialect quality is a provider-level question worth testing.

**Modern Standard Arabic looks close across all three.** Their overall multilingual scores on Global MMLU Lite sit within five points of each other (92.0 for GPT-6 Luna, 89.5 for Gemini 3.5 Flash-Lite, 87.3 for Claude Haiku 5.5), and the only Arabic-specific provider figure I found, Anthropic's, puts Arabic at 96.6% of English for Haiku 5.5. I found no Arabic-specific score for the other two, so "close" is an inference from the multilingual numbers, not a measured tie on Arabic.

**Latency depends on reasoning effort, not just on the model.** Artificial Analysis measures each model at specific effort settings. GPT-6 Luna and Claude Haiku 5.5 look slow in the table because those runs use maximum reasoning effort; the same site reports the low-effort GPT-6 Luna as the fastest model per task it tracks. For a job-matching turn, where the model routes a request to one of five tools and explains a result, low effort is the right setting, and the latency you will actually get has to be measured at that setting.

Compared at the same effort, the picture is clear. At low effort GPT-6 Luna has a 1.84s time to first answer token, 0.4 minutes per task and an Artificial Analysis Intelligence Index of 10. At low effort Claude Haiku 5.5 has a 6.80s time to first answer token, 2.1 minutes per task and an Index of 19. Haiku 5.5 is the stronger model at the effort this agent will actually run, so the decision between these two rests on time to first token, not on capability.

**Price at this scale is a tiebreaker, not the decision.** A modest volume estimate: 1,000 worker sessions a day, five model turns per session, about 1,500 input and 200 output tokens per turn.

| Model | Input cost/day | Output cost/day | Per day | Per 30 days |
| --- | --- | --- | --- | --- |
| GPT-6 Luna | 7.5M × $0.10 = $0.75 | 1.0M × $0.50 = $0.50 | $1.25 | about $38 |
| Claude Haiku 5.5 | 7.5M × $0.10 = $0.75 | 1.0M × $0.50 = $0.50 | $1.25 | about $38 |
| Gemini 3.5 Flash-Lite | 7.5M × $0.30 = $2.25 | 1.0M × $2.50 = $2.50 | $4.75 | about $142.50 |

The spread between the cheapest and the most expensive option is roughly $100 a month at this volume, which is less than a day of engineering time. Token counts are not comparable across providers: Claude Haiku 5.5 counts roughly 30% more tokens for the same text, so an equal price per million tokens is not an equal cost per request.

What costs real money at this scale is a wrong extraction or a failed tool call that forces the worker to start over.

## Decision

**Use GPT-6 Luna (`gpt-6-luna`) from OpenAI, at low reasoning effort, through the Responses API.**

Why it wins on the criteria that are measurable:

1. **Cost:** it ties with Claude Haiku 5.5 at $0.10 input and $0.50 output per million tokens, and its cached input at $0.01 per million makes the fixed part of every request (system prompt plus five tool schemas) almost free.
2. **Arabic:** it has the best measured multilingual score of the three (Global MMLU Lite 92.0), and the only independent Arabic sample that separates the three puts it ahead of Gemini 3.5 Flash-Lite. Anthropic publishes a stronger Arabic figure for Haiku 5.5, but for MSA only; nothing separates the three on the Egyptian dialect the worker actually speaks.
3. **Tool use:** function calling and structured outputs are supported natively, and the model has a 1,050,000-token context, so the tool schemas, the profile, and the job shortlist fit with room to spare.
4. **Latency:** the model is not inherently slow; the slow figure comes from running it at maximum reasoning effort. Artificial Analysis reports the low-effort variant as the fastest per task among the models it tracks. Pin `reasoning.effort` to `low` (or `none`) for this agent and measure it. At that effort Claude Haiku 5.5 is the stronger model (Index 19 against 10), so this pick rests on time to first token (1.84s against 6.80s), not on capability.

The two things that must happen before this becomes final:

- **Run an Egyptian Arabic bake-off on all three models.** 100 to 150 real utterances from the worker journey (profession, area, experience, "قدملي على الشغلانة دي"), scored on field extraction accuracy and on whether the reply reads as Egyptian Arabic rather than MSA. The Foundation already requires a project-specific held-out evaluation set for the extraction pipeline (§24.2), so this is the same set doing double duty.
- **Measure time to first token at the effort setting you will ship.** If GPT-6 Luna at low effort takes more than about three seconds on a normal turn, switch to Gemini 3.5 Flash-Lite.

Fallback order if the bake-off or the latency test fails:

1. **Gemini 3.5 Flash-Lite** if latency is the problem. Highest output speed (342 tok/s) of the three and a 5.02s first token as measured, at roughly four times the output price. Its first-token figure is not lower than GPT-6 Luna's at low effort (1.84s), so it only helps if Luna misses the target at the settings you ship. It also sits in the bottom quartile on intelligence, which is the cost of using it as the latency fallback.
2. **Claude Haiku 5.5** if Arabic quality is the problem. The only one of the three with a provider-published Arabic figure for the exact model, and mature tool use, but measured as slow and verbose at high effort, and verbosity multiplies output cost.

## Caveats

- Prices are standard-tier list prices in US dollars, read on 7 December 2026. Batch discounts (50% at OpenAI and Anthropic) do not apply to an interactive agent. Re-check before publishing a budget.
- The Global MMLU Lite scores come from a leaderboard that Benchmark Almanac attributes to Kaggle; I did not open the Kaggle submission itself.
- The independent Arabic sample is five questions. It is a tiebreaker at best, and the page that publishes it says so.
- Arabic-first models (Jais 3, ALLaM, Fanar) were not part of this comparison because the assignment asks for three providers of hosted general models. They are the obvious next thing to test if the bake-off shows the dialect gap matters more than the platform can absorb through prompting.
- Claude Haiku 5.5 is the newest of the three (released 7 October 2026), so it has the shortest track record.