### Hi, I'm Lakshmi Prasanna 👋

I'm a Senior Product Manager specialising in enterprise AI agents, AI reliability and B2B SaaS platforms. · Bengaluru, India

I've taken an enterprise AI assistant from scoping to GA, and led work that moved safety settings from internal teams to customer self-serve.

My focus is making AI products reliable, commercially viable and useful within real enterprise workflows.

---

#### 🛡️ 1. AI reliability and governance
**The problem:** AI features can look great in a demo and still fail customers in ways nobody tested. Teams often can't tell whether a change made the AI better or worse.
**What I do:** set clear pass/fail checks that decide whether an AI feature is ready to release, so problems are caught before customers see them.

| Project | The problem | Result |
|---|---|---|
| [**Enterprise AI assistant**](https://lakshmiprasanna93.github.io/#case-ai-assistant) · work | Before the AI assistant could be released to top-tier customers, there was no agreed quality bar for deciding it was ready | I set that bar: a test suite with must-pass go/no-go checks. The assistant passed and was released to eligible top-tier customers (GA) |
| [**Foldline**](https://github.com/LakshmiPrasanna93/foldline) · [Case study](https://github.com/LakshmiPrasanna93/foldline/blob/main/docs/Case-study.md) · [Try it ▶](https://lakshmiprasanna93.github.io/foldline/prototype/) · [Evals](https://github.com/LakshmiPrasanna93/foldline/tree/main/eval) | People get more newsletters than they can read. An AI summary only helps if it doesn't miss stories or make things up | AI agent running on my own Gmail, with read-only access and the LLM on my laptop. It turns newsletters into a short briefing with the source quote behind every story. Redesigning the workflow cut active processing time by about 67% on ten selected newsletters and ended the model timeouts. **Personal use only:** it hasn't met my criteria for launching to others. In offline tests with a different model, it caught 40 of 40 unseen attack emails but wrongly flagged 4 of 28 safe ones |
| [**Golden Set Gaps + Release Check**](https://github.com/LakshmiPrasanna93/golden-set-gaps) · [Try Release Check ▶](https://lakshmiprasanna93.github.io/golden-set-gaps/release.html) · [Try Golden Set Gaps ▶](https://lakshmiprasanna93.github.io/golden-set-gaps/) | An AI test set can score well while skipping risky situations. Even with good tests, the prompt change, test coverage, results and handoff to a person are often checked separately, so nobody makes one clear release call | Golden Set Gaps shows what a test set misses and which ten cases to write next. **Release Check** joins it with Prompt Diff, Handoff Point and test results in one workflow, and gives one of three verdicts: **Don't release**, **Not enough evidence** or **Ready to release**. It lists what to fix and leaves the final decision to a person |
| [**Prompt Diff**](https://github.com/LakshmiPrasanna93/prompt-diff) · [Try it ▶](https://lakshmiprasanna93.github.io/prompt-diff/) | A small edit to an AI's instructions can quietly remove a rule, and customers notice before the team does | Tool that compares two versions of an AI's instructions rule by rule and flags any rule that was removed, weakened or reversed |

#### 💰 2. AI economics and business value
**The problem:** AI running costs are often guessed at launch and only discovered when the bill arrives, so leaders can't tell whether a feature will pay for itself.
**What I do:** treat cost as a product decision, with a forecast and a worst case, and cut it where quality allows.

| Project | The problem | Result |
|---|---|---|
| [**AI Fit Check**](https://github.com/LakshmiPrasanna93/ai-fit-check) · [Try it ▶](https://lakshmiprasanna93.github.io/ai-fit-check/) | Teams often start from "let's add AI" without asking whether a simpler fix would do | Tool that recommends the simplest option that does the job, from no AI to a full agent, and names what is blocking a higher one |
| [**AI Run Calculator**](https://github.com/LakshmiPrasanna93/ai-run-calculator) · [Try it ▶](https://lakshmiprasanna93.github.io/ai-run-calculator/) | Product, engineering and finance teams need to know whether an AI feature is financially viable before launch, but the yearly cost of hosted APIs vs self-hosting is hard to compare, and cost alone doesn't say whether it pays back | Calculator that helps teams assess the financial viability of AI features before launch. It compares hosted model APIs and self-hosted infrastructure against the same workload, accounting for adoption growth, token consumption, infrastructure costs and usage ceilings over 12 months. A business case sets that cost against employee hours saved: in the sample, a 5,000-person rollout shows an estimated 243% productivity-value ROI in year 1 (time freed up, not cash savings), pays back in month 4 and breaks even at 13% adoption |

#### 🏢 3. Enterprise product workflows
**The problem:** business software customers and the teams building it lose time and trust over basic questions: who changed what, which customer requests matter, and whether a spec is ready to build.
**What I do:** design the admin, compliance and planning workflows that make business software dependable at scale.

| Project | The problem | Result |
|---|---|---|
| [**Audit logs**](https://lakshmiprasanna93.github.io/#case-audit-logs) · work | Customer admins couldn't see who changed a setting or when, so mistakes were hard to trace and compliance was hard to prove | Released to customers (GA). Admins can now see the change history for users, vehicles and devices |
| [**Signal Desk**](https://github.com/LakshmiPrasanna93/signal-desk) · [Try it ▶](https://lakshmiprasanna93.github.io/signal-desk/) | B2B SaaS product teams get customer feedback from many places, so recurring requests are missed, ownership is unclear and delivery commitments go untracked | Prototype that consolidates fragmented customer feedback, identifies recurring requests, assigns ownership and tracks delivery commitments. It processed 300 synthetic requests from 40 fictional companies into 33 groups, achieving 97% group-level classification accuracy. It also exposed why confidence scores alone cannot replace human oversight |
| [**PRD Lint**](https://github.com/LakshmiPrasanna93/prd-lint) · [Try it ▶](https://lakshmiprasanna93.github.io/prd-lint/) | Vague product specs leave engineers guessing, and the gaps show up only after building has started | Tool that highlights unclear words, untested assumptions and missing sections as you type. [Tested against a general-purpose AI model](https://github.com/LakshmiPrasanna93/prd-lint/blob/main/BENCHMARK.md): it catches more wording problems (93% vs 88%) but none of the deeper content problems the model finds (0% vs 83%) |

**Where AI is used**
- **AI-powered products:** the enterprise AI assistant is an LLM-based work project. Foldline runs a local LLM (Qwen3 4B) on my own Gmail, and its [offline evals](https://github.com/LakshmiPrasanna93/foldline/tree/main/eval) test a cloud LLM. Its public demo runs on rules. Signal Desk has an optional LLM path that hasn't been scored.
- **Tools for managing AI, with no LLM inside:** AI Run Calculator, Golden Set Gaps and Prompt Diff use rules and formulas. So does PRD Lint, a tool for product specs.

<sub>The public demos run on fictional or sample data, and each has runnable tests. Foldline's Gmail pilot is private, and its code isn't published. PRDs: [Foldline](https://github.com/LakshmiPrasanna93/foldline/blob/main/docs/PRD.md), [Signal Desk](https://github.com/LakshmiPrasanna93/signal-desk/blob/main/docs/PRD.md) and [AI Run Calculator](https://github.com/LakshmiPrasanna93/ai-run-calculator/blob/main/docs/PRD.md). Work case studies are anonymized.</sub>

---

**Also built:** [Handoff Point](https://github.com/LakshmiPrasanna93/handoff-point) ([Try it ▶](https://lakshmiprasanna93.github.io/handoff-point/)), which finds when an AI agent should hand over to a person · [PM Workbench](https://github.com/LakshmiPrasanna93/pm-workbench), reusable agent skills for PM work, 2 of 5 built · [UX Teardown](https://lakshmiprasanna93.github.io/ux-teardown/), an agent skill for evidence-based UX reviews

**Everyday tools:** [Fridge Roulette](https://github.com/LakshmiPrasanna93/fridge-roulette) ([Try it ▶](https://lakshmiprasanna93.github.io/fridge-roulette/)), which picks tonight's dinner or plans the week from what's in your kitchen · [Style Compass](https://github.com/LakshmiPrasanna93/style-compass) ([Try it ▶](https://lakshmiprasanna93.github.io/style-compass/)), which builds a wardrobe you'll wear and packs it for a trip · [Story Bank](https://github.com/LakshmiPrasanna93/story-bank) ([Try it ▶](https://lakshmiprasanna93.github.io/story-bank/)), which matches your work stories to interview questions

**[Small Print](https://github.com/LakshmiPrasanna93/small-print)** ([Try it ▶](https://lakshmiprasanna93.github.io/small-print/)): a privacy-first contract review prototype exploring the limits of rule-based risk detection. Three held-out evaluations exposed reliability gaps; detection improved from 3/10 to 7/10 on the same second-round dataset, but the release criteria were not met. [See the evaluation results](https://github.com/LakshmiPrasanna93/small-print#evaluation-on-unseen-clauses)

#### 📫 Reach me
[Portfolio](https://lakshmiprasanna93.github.io) · [Resume (PDF)](https://lakshmiprasanna93.github.io/Lakshmi_Prasanna_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/lakshmi-prasanna-33449879/) · [Email](mailto:lakshmi.dsce@gmail.com) · **Open to AI PM roles**
