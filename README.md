### Hi, I'm Lakshmi Prasanna 👋

**Senior PM: shipping AI agents at work, prototyping new ones on my own** · Bengaluru, India

#### ⭐ Featured build: Foldline
**An AI agent that turns newsletter overload into a 15-minute, source-linked briefing.** [Try the demo ▶](https://lakshmiprasanna93.github.io/foldline/prototype/) · [Case study](https://github.com/LakshmiPrasanna93/foldline) · [Evals](https://github.com/LakshmiPrasanna93/foldline/tree/main/eval)

- **Result (run 3, after an audit of the scoring and test cases):** 14 of 14 model gates on multi-story fictional newsletters, where keyword rules passed 4 of 13, and 11 of 12 on held-out emails
- **What I learned:** every gate passed while the card limit hid 7 of 17 relevant stories, so I changed the product and the metric
- **Decision:** no-go for launch. It caught 40 of 40 unseen attacks but wrongly flagged 4 of 28 safe emails. User discovery is next

#### 🏢 Work case studies
| Case study | What I did | Outcome |
|---|---|---|
| [**Enterprise AI assistant, scoping to GA**](https://lakshmiprasanna93.github.io/#case-ai-assistant) | 200+ case eval suite with P0 go/no-go gates; single-agent v1 by design | GA, available to 60 eligible top-tier accounts |
| [**Cutting agent input tokens**](https://lakshmiprasanna93.github.io/#case-token-cost) | Rewrote sub-agent instructions: rule IDs, gold examples, ID-based handoffs | 40–45% fewer input tokens per sub-agent, eval scores held (pre-release) |
| [**Audit logs, zero to GA**](https://lakshmiprasanna93.github.io/#case-audit-logs) | Discovery, field-level diffs, tiered retention, pricing drivers | GA: change history for users, vehicles and devices |

#### 🧪 Prototype lab
| Month | Prototype | Problem | Status |
|---|---|---|---|
| Dec 2026 | [**UX Teardown**](https://lakshmiprasanna93.github.io/ux-teardown/) | Opinion-led UX reviews → evidence-based, severity-ranked teardowns of any feature, checked for accuracy before sharing | Agent skill · [sample report](https://lakshmiprasanna93.github.io/ux-teardown/sample-report.html) |
| Dec 2026 | [**AI Run Calculator**](https://github.com/LakshmiPrasanna93/ai-run-calculator) · [Try it ▶](https://lakshmiprasanna93.github.io/ai-run-calculator/) | AI feature cost guesswork → 12-month cost of an API vs self-hosting, with a worst-case ceiling | 14/14 tests pass |
| Dec 2026 | [**Signal Desk**](https://github.com/LakshmiPrasanna93/signal-desk) · [Try it ▶](https://lakshmiprasanna93.github.io/signal-desk/) | Scattered customer requests → grouped, owned, tracked asks with a quarter view | 23/23 tests pass · 97% routed correctly on synthetic data |
| Dec 2026 | [**PRD Lint**](https://github.com/LakshmiPrasanna93/prd-lint) · [Try it ▶](https://lakshmiprasanna93.github.io/prd-lint/) | Vague PRDs → unclear words, untested assumptions and missing sections, marked as you type | 11/11 tests pass · [benchmarked vs a general-purpose model](https://github.com/LakshmiPrasanna93/prd-lint/blob/main/BENCHMARK.md): 93% vs 88% on wording problems, 0% vs 83% on substance |
| In progress | [**PM Workbench**](https://github.com/LakshmiPrasanna93/pm-workbench) | Reusable skills that automate everyday PM workflows (PRDs, agent-instruction versioning) | 2 of 5 skills shipped |

Foldline, Signal Desk and AI Run Calculator are prototypes on fictional data, each with a PRD and runnable tests. The live demos use rules and formulas; Foldline also has a separate LLM pilot, scored on fictional emails.

#### 🧩 Small builds, one a day
| Month | Build | Problem | Status |
|---|---|---|---|
| Dec 2026 | [**Style Compass**](https://github.com/LakshmiPrasanna93/style-compass) · [Try it ▶](https://lakshmiprasanna93.github.io/style-compass/) | A full wardrobe and nothing to wear → a palette, a capsule wardrobe and a "should I buy this?" check | 10/10 tests pass |
| Dec 2026 | [**Prompt Diff**](https://github.com/LakshmiPrasanna93/prompt-diff) · [Try it ▶](https://lakshmiprasanna93.github.io/prompt-diff/) | Prompt edits that quietly drop a rule → a rule-by-rule comparison of what was lost, softened or flipped | 11/11 tests pass |
| Dec 2026 | [**Trip Packer**](https://github.com/LakshmiPrasanna93/trip-packer) · [Try it ▶](https://lakshmiprasanna93.github.io/trip-packer/) | Overweight bags → a packing list that fits the trip, the weather and the weight limit | 11/11 tests pass |
| Dec 2026 | [**Golden Set Gaps**](https://github.com/LakshmiPrasanna93/golden-set-gaps) · [Try it ▶](https://lakshmiprasanna93.github.io/golden-set-gaps/) | Eval scores that hide untested risks → a coverage grid, and the ten cases to write next | 9/9 tests pass |

#### 📫 Reach me
[Portfolio](https://lakshmiprasanna93.github.io) · [Resume (PDF)](https://lakshmiprasanna93.github.io/Lakshmi_Prasanna_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/lakshmi-prasanna-33449879/) · [Email](mailto:lakshmi.dsce@gmail.com) · **Open to AI PM roles**
