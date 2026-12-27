---
asset: ai-readiness-assessment
version: 0.2
compatible-with: DLF v2.5 · Operating Guide v1.5
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# AI Readiness Assessment (v0.2)

Operational asset of the **AI Adoption** track of the DLF (Digital Lean Framework). It answers two questions about **one process**:

1. **How ready is it for AI?** Not in the abstract, but today, in this organization, with this data and these people.
2. **Which AI application model fits it best?** Conversational, AI in one step of the flow, agentic;
   frontier or local model; external supplier or solution built in-house. And which roadmap leads there.

> **Version 0.2.** The path and the scales are a first proposal. They need field tests before they become
> stable. There is no AI index: v0.2 produces a **profile** for each dimension, a decision with its reason and the
> contribution of AI to the DLI (Digital Lean Index; see "No AI index: the contribution to the DLI").

**Position in the framework.** The asset extends the AI Adoption track (DLF v2.5 Sec. 12.4, Operating Guide v1.5 Sec. 6.4)
and applies its rule "process before model". It sits between the "clean process" (Law Zero, DLI Assessment, Sprint
Kaizen) and the choice of "which AI to put in it". It does not replace any existing asset. It does not change values, pillars, muda or
the DLI formula.

**What it is not.** It is not an assessment of the AI maturity of a whole company (that enters only as one of the limits,
Step 4). It is not a competition between suppliers and it is not a complete financial business case. It is a lean lens on one process.

---

## Prerequisites

| Prerequisite | Why |
|---|---|
| Process identified, with flow unit and boundaries (DLI Assessment, Step 0A) | You assess a process, not "AI in the company" |
| Value Stream Map available, even a rough one (DLI Assessment, Step 2) | You need to know where the bottleneck is and if it is cognitive |
| A starting DLI, if there is one | It is the baseline to measure the return of value (Step 7) |

If the process map is missing, start from there: without a map this assessment produces opinions, not decisions.

---

## The path in short

| Step | Question | Result |
|---|---|---|
| **0. Law Zero** | Why do you need AI: to accelerate a process or to open an opportunity? Has the process been simplified? | Purpose and gate: if it does not pass, do a Sprint Kaizen first |
| **1. Process** | Volume, repetitiveness, variation, exceptions, cost of error | Profile of the five factors and process fit, for each case family |
| **2. Data** | Structure, quality, availability, classification, personal data | Constraints on the type of model and on where it runs |
| **3. Risk and autonomy** | How critical is the output? What role does the person have? How is the person called? | Allowed autonomy, roles of the person, andon |
| **4. AI maturity of the organization** | Skills, governance, tools, experience | How high you can go today |
| **5. Total cost** | How much does it cost, in money and in people, to build it and keep it alive? | Estimated economic cost and human cost |
| **6. Lock-in and sourcing** | External AI or local model? Supplier or in-house build? How much do we depend on one supplier or on few experts? | External and internal lock-in, risk and decision on the debt |
| **7. Return of value** | What measurable result does it produce, even a non-economic one? Does it remove waste or move it? | Expected return with baseline and metric, lean balance, contribution to the DLI |
| **8. Impact of the change** | Whose work changes, how, and with how much effort? | Level of impact and plan for the people |
| **9. Application model** | Combination of Steps 1-8 | Verdict and model for each part of the process, rejected alternatives with the reason |
| **10. Roadmap** | What blocks adoption, how to remove it, where to start | Unblocking plan, anti lock-in plan, payback plan and adoption steps, or why adoption is not advised |

Each step has its own result: a gate (Step 0), a level 0-3, an autonomy level A0-A3 or
low/medium/high. Each result has a one-line reason and its source: measured data, document, interview or
estimate. The scales are for reasoning, not for adding up.

**It is a reasoning path, not a decision tree.** No combination of levels produces the
verdict on its own. The rules have three different weights:

| Type | Which ones | How to use it |
|---|---|---|
| **Constraint** | Laws, contracts, rights of people | It is never waived |
| **Protection** | Autonomy and andon, data, not acceptable lock-in, start from A0 with high impact | It can be overridden only with the maximum waiver (Step 9) |
| **Guidance** | Everything else: process fit, lock-in level, return, lean balance, reading order, thresholds, 80-20 | Starting point. The person can choose differently and writes the reason |

**Each step has its nuance.** Before you close a step, ask: "What do we know about this case that the scale does not
say?". The answer goes in the Report next to the result, and Step 9 reads it together with the levels.

**The person decides.** For process fit (Step 1) and lock-in (Step 6) the rule proposes a level that starts
from the worst factor. The person who conducts the assessment can change it, up or down, and writes the reason. The report shows
the level of the rule, the chosen level, who decided and why. A skill or an agent can propose the change, but cannot
decide it. For the other levels the value does not change: you write the nuance, which can change the verdict.

**A level never travels alone.** A 0-3 scale can hide the details. Next to each level, always write
the factor that limits it, the evidence and the values of all the factors.

**If data is missing, write `not assessed`.** Do not fill the gap with an optimistic estimate. Then look at what
that data protects:

- **People, data, laws, contracts, the autonomy of the AI or who stops it:** collect the data before the pilot.
- **Everything else, for example cost or return:** it becomes an assumption with a range (Step 7). You can start with an
  **MVP** (Minimum Viable Product, the first minimum usable version): few real cases, a limit on cost and
  time, and that assumption checked first. At the end of the MVP you decide whether to extend, change or stop.

---

## Step 0 — Law Zero (gate)

**First question: where is AI today?**

| Situation | How to read the assessment |
|---|---|
| `absent` | You assess whether to introduce it. All the questions below apply |
| `already in the process` | You assess whether to keep it as it is, correct it, reduce it or extend it. The gate applies to the extension; Steps 2-8 apply to what is already in use |
| `part of the product` | AI is what the customer receives, not a way to produce it. For that part, the questions on the bottleneck and the "problem without AI" do not apply; Steps 2-8 apply. The process around it is assessed separately |

**Second question: why do you need AI?**

| Purpose | Guiding question | How the path changes |
|---|---|---|
| `accelerate` | Which existing process must become faster, more productive or more profitable? | All the questions below apply |
| `open an opportunity` | What would we like to do that we cannot do today, because of capacity, scale or cost? | The question on the bottleneck becomes: "Which limit prevents us from doing it, and does AI remove it?". The question on the map applies to the new process: design it simple from the start |

First simplify, then digitize, then automate. AI on a broken process produces dirty results faster
and looks like a success (DLF Sec. 12.4).

| Question | If the answer is no |
|---|---|
| Has the process been mapped and have the severe muda been attacked? | DLI Assessment and Sprint Kaizen before anything else |
| Is the bottleneck of the process a cognitive and repeatable activity? | AI does not move the throughput: act on the real bottleneck |
| Is the direct need clear (time, decision quality, cognitive load, new capability)? | Go back to VALUE: without a clear need it is AI washing |
| Would the problem remain even without AI, that is, is there a problem before the technology? | AI may be a solution in search of a problem: find the problem before you continue |

**A "no" opens a question, it does not close the path.** Propose the lean action at once, then complete the profile (Steps 1-10). Ask how much it weighs in this case and if it concerns the whole process or
only one case family. One part can pass and another part can fail.

**Result:** the starting situation, the purpose, and `pass` or `no pass` (with the lean action to do first). A
process that does not pass can still get a roadmap (Step 10), whose first adoption step is not AI. If you cannot wait,
consider adoption in debt (Step 9).

---

## Step 1 — Process fit

**First divide the cases into families.** An average on the whole process hides the differences. Example: 80% of the
requests are standard and 20% are unique. Assessed together, they give an intermediate level that describes neither of the two.
Create 2 to 4 families. Divide where the rule, the risk or the person who decides changes. For each family, write the share of cases and
assess the five factors.

| Factor | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Volume** | Occasional | Weekly | Daily | Continuous, many instances per day |
| **Repetitiveness** | Each case is different | Recognizable pattern, many variations | Stable pattern with known variants | Stable and standardized pattern |
| **Input variation** | Unpredictable | High | Medium, with known categories | Low |
| **Exceptions** | They are the rule | Frequent | Rare and recognizable | Very rare and managed by a rule |
| **Cost of error** | Severe and irreversible | Severe but recoverable | Moderate | Low and immediately visible |

**How to find the process fit** (no sums, the weakest factor decides):

- **Low:** at least one of repetitiveness, input variation and exceptions is at 0.
- **High:** all five factors are at least at 2.
- **Medium:** all the other cases.

**The level is only an initial filter.** The result is the complete profile of the five factors. Two "medium"
processes can need opposite actions:

| Family | Volume | Repetitiveness | Input | Exceptions | Error | Process fit | Limiting factor |
|---|---|---|---|---|---|---|---|
| A | 1 | 3 | 3 | 3 | 3 | Medium | Volume: the return may not cover the cost |
| B | 3 | 3 | 1 | 2 | 1 | Medium | Input and error: standards and validation are needed |

For each factor at 0 or 1, write the evidence and the action that raises it. If the purpose is `open an opportunity`, the values are
estimates on the process you want to create: state it.

You can change the level if you give the reason ("The person decides"). The cost of error comes back in Step 3, where it limits
autonomy.

**Result:** for each case family, share, profile of the five factors, process fit (low, medium, high) and limiting
factor. Then the step of the flow where AI would have the highest leverage. The highest
leverage is on the repeatable cognitive bottleneck or on the limit that blocks an opportunity today (Operating Guide Sec. 6.4).

---

## Step 2 — Data

The internal chain of the track is data → preprocessing → model → output → human validation → operational use: dirty data
at the first link generates indirect needs along the whole chain (DLF Sec. 12.4).

| Factor | Question |
|---|---|
| **Structure** | Is the data structured, semi-structured (documents, email) or unstructured (voice, images)? |
| **Quality** | Is it complete, consistent, up to date? Who is its owner? |
| **Availability** | Can you reach it with a stable integration, or are manual steps needed? |
| **Classification** | Public, internal, confidential, secret? Is there personal data or special category data? |
| **Residency constraints** | Can it leave the perimeter of the organization? From which jurisdiction? |

**Data quality:**

| Level | Meaning |
|---|---|
| 0 | Data absent, or so unreliable that people redo it by hand |
| 1 | Data present but incomplete or inconsistent, without an owner |
| 2 | Data reliable for the main cases, with an owner and known gaps |
| 3 | Data complete, consistent, up to date and reachable with a stable integration |

**Result:** data quality (0-3) and **constraint on the model**. The most sensitive data that the model
must read decides the constraint, not the average:

| Constraint | Meaning |
|---|---|
| `none` | You can use any model, including a frontier model through an external service |
| `contractual` | External service only with guarantees (no training on the data, residency, deletion) |
| `perimeter` | The data does not leave: local model or model in a dedicated environment of the organization |

**From classification to constraint** (starting point: stricter laws, contracts and internal rules prevail):

| Data | Constraint |
|---|---|
| Public | `none` |
| Internal or personal | `contractual` |
| Confidential, including bank details | The organization decides, `contractual` or `perimeter`; until it decides, `perimeter` |
| Secret or special category | `perimeter` |

The constraint applies to every service that touches the data, including transcription and free plans: a plan that lets the
supplier use the data to improve its products does not respect the `contractual` constraint.

---

## Step 3 — Risk and autonomy

Pillar 5 (Digital Jidoka) asks you to see the anomaly and to be able to stop the line. The more critical the output is, the more
you need the human in the loop, and the more you need to be able to stop the AI when it deviates.

| Autonomy level | Description | Allowed if |
|---|---|---|
| **A0 — Assistance** | The AI proposes, the person decides and acts | Always |
| **A1 — Validated draft** | The AI produces the output, a person validates it before use | Output that can be checked in a short time |
| **A2 — Supervised execution** | The AI acts, the person checks samples and anomalies | Recoverable error, active anomaly detection, stop-the-line possible |
| **A3 — Autonomous execution** | The AI acts alone within defined boundaries | Error with low cost and immediately visible, continuous monitoring, rollback |

### Risk map

The map shows at a glance where more protection is needed. Put in the grid each case family (Step 1) and each
event that can stop the process.

| Probability | Low impact | Medium impact | High impact |
|---|---|---|---|
| **High** | Observe | Reduce | Act immediately |
| **Medium** | Accept | Observe | Reduce |
| **Low** | Accept | Accept | Prepare a plan |

Events to always consider:

- the AI makes an error and nobody notices;
- a key person leaves the team and someone must manage their workload;
- a supplier closes, changes price or withdraws a function;
- a competitor changes the expectations of the customers;
- volumes grow more than capacity;
- a rule or a law changes.

For each item in "Reduce", "Act immediately" or "Prepare a plan", write the action, who does it and the date. If the probability is not known, use the "Medium" row, write
`not assessed` and who can answer. If an event does not concern the process, write `not relevant`. For lock-in, use
the scenarios and the scale of Step 6.

### The human in the loop

Human in the loop means that a person has an active role in the work of the AI. It is not only a check of the anomalies.
There are five roles:

| Role | What the person does |
|---|---|
| **Directs** | Defines objective, boundaries, rules and examples |
| **Decides** | Makes the decisions that need responsibility, context or ethics |
| **Validates** | Checks the output before use, all of it or samples |
| **Intervenes** | Responds when the AI or the monitoring signals a problem (andon) |
| **Improves** | Corrects the cause and updates rules, examples and standards |

For each use of AI, write who covers each role. A role can be unnecessary: write the reason.

### The andon applied to AI

The andon is the signal with which a worker calls for help and, if necessary, stops the line (DLF Sec. 9.1). With AI it governs the
**Intervenes** role: the AI signals, stops and calls. The person decides and corrects the cause.

| Autonomy | Who activates the andon | What the person does |
|---|---|---|
| **A0 and A1** | The person, when the proposal or the draft is wrong | Decides or validates each output and reports the recurring error |
| **A2** | The AI or the monitoring, on a threshold or a doubt; the person, always | Answers the call and checks samples |
| **A3** | The monitoring, automatically; the person, always | Responds to the stops and reviews thresholds and boundaries |

State five elements:

1. **Signal:** what activates the andon.
2. **Stop:** what stops and what can continue.
3. **Who answers:** a named person, with the competence and the power to stop the AI.
4. **Time to respond:** by when. If nobody answers, the reported activity stays stopped.
5. **Learning:** which root cause to look for when the call repeats.

**Rule:** if one of the five elements is missing, the maximum autonomy is A1.

**Caution.** Too many calls tire the person, who then approves without reading. Zero calls can indicate wrong
thresholds: keep the sample check. The AI can be wrong without having doubts: the signal cannot depend only on
the AI.

**Result:** risk map, maximum autonomy level allowed by the risk, roles of the person, the five elements of the andon and the
other Jidoka devices required (output monitoring, thresholds, human validation).

---

## Step 4 — AI maturity of the organization

You do not assess maturity in absolute terms: you assess it to understand how high you can go **today** on this process.

| Level | Skills | Governance | Tools and experience |
|---|---|---|---|
| **0 — Absent** | Nobody can use AI at work | No rules | Occasional and personal use |
| **1 — Exploration** | Some people use it well | Basic rules on the use of data | Conversational assistants adopted |
| **2 — Integration** | A group can build flows with AI | Rules, responsibilities and review of the use cases | AI in some processes, with metrics |
| **3 — Orchestration** | Skills for agents, evaluation and monitoring | AI risk management, inventory of the use cases, audits | Agents in production, evaluated and monitored |

If the three columns give different levels, the lowest applies: that is the gap to close first.

**Result:** maturity level (0-3) and the gaps that block the next level.

---

## Step 5 — Total cost (economic and human)

The cost of an AI is not the license. The DLF also counts the indirect needs that AI generates: manual validation,
exception management, continuous training (DLF Sec. 12.4). And it counts people: the cultural value of frugality
(Sec. 4.3) also applies to the energy of people.

**Economic cost**, estimated for 12 months:

| Item | Examples |
|---|---|
| Use of the model | Licenses per person, consumption by token or by call, hardware for the local model |
| Build | Integration with the systems, data preparation, prompts and flows, tests |
| Operation | Monitoring, model updates, maintenance of the flows, support |
| Human validation | Hours of the people who check the output (often the most underestimated item) |
| Reskilling | Training, coaching on the job and hours of the internal people who change role (Step 8) |
| Exit | How much it would cost to change solution (linked to Step 6) |

**Sustainability test.** Ask: "Does the cost hold if people use AI where it is really needed?". If the numbers work
only when use is limited, and people go back to doing repetitive tasks by hand to consume fewer tokens, the adoption is
wrong and the cost is not sustainable. It is a blocker. Before you limit use, choose a smaller model, a fixed
rule or fewer steps.

**Human cost**, assessed with the people who do the work:

| Item | Question |
|---|---|
| Learning | How much time and effort are needed to work well with the new solution? |
| Cognitive load | Does the check of the output replace work or is it added to it? |
| Trust | Will people trust the output, or will they redo it from scratch to be safe? |
| Skills | Which skills are lost if the AI does the work (risk of de-skilling)? |
| Meaning of the work | Does the role stay recognizable, with a value that the person feels as their own? |

**Result:** estimated economic cost (with a range of uncertainty), sustainability test passed or not, and human cost with the reason: low if no factor gets
worse, medium if at least one gets worse but an action with a date recovers it, high if at least one gets worse and no action recovers it.
A high human cost is not a veto, but it enters Step 8 and the roadmap.

---

## Step 6 — Lock-in and sourcing

Two independent axes, to decide explicitly and not by inertia:

| Axis | Options |
|---|---|
| **Where the model runs** | Frontier model through an external service · open model in an environment of the organization · local model on the device or on the server · hybrid (local for constrained data, frontier for the rest) |
| **Who builds the solution** | Product of a supplier, configured (buy) · platform of a supplier with your own flows (assemble) · solution built in-house (make) |

Lock-in can be **external** (from a supplier or a model) or **internal** (from few experts). Assess them
separately: a single level would hide one of the two.

**External lock-in factors** (0 = none, 3 = strong):

| Factor | Question |
|---|---|
| Data portability | Can you export data, configurations and history in open formats? |
| Logic portability | Are prompts, flows and rules outside the model and the tool, and can you reuse them elsewhere? |
| Memory portability | Are context, examples and accumulated knowledge outside the model and the tool, in open formats? |
| Dependence on proprietary functions | Does the solution use functions that exist only with that supplier? |
| Exit cost | How much does it cost, in time and money, to change model or supplier? |
| Control of changes | Who decides when the model changes version and behavior? |
| Sovereignty | Jurisdiction, data residency, continuity of the supplier |

**Internal lock-in factors** (0 = none, 3 = strong):

| Factor | Question |
|---|---|
| Concentrated knowledge | How many people can do or check the work? If it is only one, the value is 3 |
| Non-standard method | Does the expert work in their own way, which nobody has written down? |
| Replacement time | How much time does another person need to become autonomous? |

If the experts do not work with a standard, turnover takes the knowledge away. If the Method warning is raised in Step 2 of the DLI
Assessment, always assess these factors.

**How to find the level**, for each of the two: high if at least one factor is at 3, medium if the maximum is 2, low if none is above 1.
If a factor is not known, ask the supplier: until the data arrives, the level is at least medium and the decision is `debt to reduce`.
You can change the level if you give the reason ("The person decides").

### Lock-in as debt

A lock-in is not always an error. It is a debt: you receive something now (speed, capability, learning) and you
pay later. The **principal** is the exit cost; the **interest** is what the dependence costs each month, in
money, imposed adaptations and extra work. With a medium or high level, assess the risk, then decide whether to accept it.

**1. Risk assessment.** For each scenario, estimate probability and impact over the next 12 months. Take into account
the countermeasures that are already active, not the planned ones.

| Scenario | Question |
|---|---|
| Price and limits | What happens if the price doubles or the quotas decrease? |
| Model | What happens if the model or one of its functions changes behavior or is withdrawn? |
| Terms | What happens if the rules on data use or the jurisdiction change? |
| Continuity | For how long does the process hold if the service is down? |
| Skills | Who can still do or check the work without that supplier? |
| Turnover | What happens if the most expert person leaves the team? How much work stops, and for how long? |

| Probability | Low impact | Medium impact | High impact |
|---|---|---|---|
| **Low** | Low | Low | Medium |
| **Medium** | Low | Medium | High |
| **High** | Low | High | High |

The lock-in risk is the risk of the worst scenario.

**2. Decision on the debt.** The debt is **positive** only if all these conditions are true:

- what you receive is written, measurable and worth more than principal and interest;
- the risk is not high;
- the exit cost is estimated, and the process owner can sustain it;
- the constraint on data (Step 2) is respected;
- the dependence does not increase indirect needs as a whole and does not raise any muda, Unused Talent included
  (lean balance, Step 7);
- there are an owner, a review date and a threshold that triggers the exit.

| Decision | When | What follows |
|---|---|---|
| `not relevant` | Low lock-in | No plan |
| `positive debt` | All the conditions are true | Accept it in writing; check threshold and review date |
| `debt to reduce` | At least one condition is missing, but you can obtain it | Anti lock-in plan (Step 10) |
| `debt not acceptable` | One condition is missing and you cannot obtain it, or the constraint on data cannot be respected | Change the option on one of the two axes |

The process owner makes the decision; a skill or an agent can propose it. Confirm it after Step 7, when the
lean balance is known.

**Result:** level of external and internal lock-in (low, medium, high), choice on the two axes with the reason, decision on the debt
for each of the two and, if the level is medium or high, risk (low, medium, high) with the worst scenario.

---

## Step 7 — Return of value

VALUE in the AI Adoption track: "not 'we have AI' but 'AI produces this measurable result on this specific
process'" (DLF Sec. 12.4). The return is not necessarily economic.

| Type of return | Example metric |
|---|---|
| Time | Hours saved per cycle, throughput time, Flow Ratio |
| Quality | Error and rework rate, correct decisions, Defects |
| Cognitive load | Time on activities with low cognitive value, perceived load |
| Risk | Errors avoided, checks that were not done before |
| Customer experience | Time to respond, satisfaction of the internal or external customer |
| Learning | New skills, ability to replicate the solution on other processes |
| Economic | Cost per flow unit, avoided costs, process margin |
| New capability | Things that were not possible before: new services, more cases managed with the same team |

**Rules:**

- **Baseline before, measure after.** Measure the chosen metric before the intervention and at each Sprint Kaizen.
- **Net of indirect needs.** Count the time saved net of validation and exceptions.
- **Comparison with the total cost.** Read the return against the cost of Step 5, human cost included. Calculate the economic
  return (ROI, Return on Investment) when it makes sense, but it is not the only criterion.
- **Costs optimized in an ethical way.** The freed time is for reskilling people, not for removing them.
  It is not a brake on adoption: it is a part of the plan (Step 8).
- **Cost of standing still.** If competitors move, also estimate how much it costs not to adopt, with the source.
- **One main metric.** Only one metric decides if the adoption step worked; the others support it.

### Lean balance: indirect needs and muda

An AI that saves hours in one step can create work in the next one. The return is valid only if waste decreases
**as a whole**, not if it moves. Compare today and after adoption; in the pilot, the
measure replaces the estimate.

**Indirect needs** (or secondary needs): they are a symptom, not value (DLF Sec. 8). For each row, count requests or hours per
week, today and after.

| Indirect need | How AI can create it |
|---|---|
| Check | Output to reread, verify or redo |
| Clarification | Ambiguous answers, incomplete requests sent back to the person |
| Status | "Where is the agent up to?", notifications and dashboards to follow |
| Decision | Proposals produced faster than a person can approve them |
| Reassurance | Customers or colleagues who ask a person for confirmation |
| Maintenance | Instructions, integrations and versions to keep up to date |

**Muda.** Assess the 9 muda 0-3 with the Muda Checklist, today and after. With AI, these need attention:

| Muda | Signal with AI |
|---|---|
| Waiting | The queue moves in front of the person who approves |
| Overproduction | Texts, reports and proposals that nobody uses |
| Defects | Plausible errors, discovered late |
| Inventory | Drafts and open requests that accumulate |
| Overprocessing | A model or an agent where a rule was enough |
| **Unused Talent** | See below |

**Wasted talent (Unused Talent).** The DLF warns that AI can amplify it (Sec. 10.3), so always look at it
on its own, even if the total of the muda improves:

- To which higher-value work does the freed time go? If nobody can say, it is not a return yet.
- Do the most experienced people move to better decisions, or to correcting AI drafts?
- Do the people who are learning continue to practice on the cases that teach the job?
- Can the people who do the work change or stop the AI, or is it imposed on them?
- Do people do repetitive tasks by hand to save tokens? It is wasted talent and it signals a cost that is not
  sustainable (Step 5).

If AI is already in use, the comparison is between before AI and today. If the earlier data is missing, start from today and write it down.

| Lean balance | When |
|---|---|
| `improves` | Indirect needs decrease as a whole, no muda gets worse and the freed time has a destination |
| `neutral` | Nothing gets worse, but at least one of the other conditions is missing |
| `gets worse` | Indirect needs increase as a whole, or at least one muda goes up, Unused Talent included |

### Contribution of AI to the DLI

A negative contribution to the DLI does not change the lean balance by itself. Write it with the arguments against the verdict
and measure it in the pilot.

AI does not have its own index. Its effect is read in the DLI of the process, with the formula unchanged:

**AI contribution = DLI after adoption − DLI before adoption**

| DLI dimension | How AI can improve it | How AI can make it worse |
|---|---|---|
| **Waste Score** | Removes waiting, errors and repetitive work | Adds drafts, checks and wasted talent |
| **Flow Ratio** | Reduces waiting | Creates a queue in front of the person who validates |
| **Complexity Score** | Eliminates tools and handoffs | Adds tools, approvals and external dependencies |
| **Value Alignment** | Moves people to value activities | Adds supervision activities |

Calculate before and after with the same process boundaries. Write the contribution for each dimension: the total can hide a
worsening. If there were other interventions in the same period, state them: the contribution is an estimate. Before the
pilot it is a forecast, after the pilot it is a measure.

**Always read the components, not only the total.** The higher the DLI goes, the more each point costs: near perfection the curve
becomes asymptotic. Even a large improvement can move the index only a little. The Flow Ratio can even go down: if the AI
removes work as well as waiting, value time also decreases. For this reason, write next to the contribution the four
dimensions and the main metric, for example the throughput time.

If the process is new, there is no "before": the first DLI is the baseline.

### What-if: compare the scenarios

Before you choose, compare at least three scenarios: today, solution without AI, solution with AI. A single criterion misleads:
AI can give little on time and a lot on cost, or the opposite. For each scenario, write:

| Criterion | Question |
|---|---|
| Time | How much does the throughput time change? |
| Bottleneck | Does the work that arrives at the bottleneck decrease, stay the same or grow? |
| Net cost | How much do you save after tokens, validation, maintenance, exit and reskilling? |
| Capacity | Which new cases can you manage? Who closes them? |
| Satisfaction | What does the customer say after closure? How many cases reopen? |
| Break-even point | How many errors or extra handoffs cancel the saving? |

**The what-if helps you reason, it does not decide in your place.** It is not a decision tree. An uncertain number does not
block the analysis: write it as an assumption and look at how much it weighs. For each number that matters, write:

| Field | Content |
|---|---|
| Nature | Gross, net or not known · measure, estimate or assumption |
| Range | Prudent, expected and optimistic value. If a value has no source, write `not known` |
| Weight | Does the choice change between the prudent value and the optimistic value? |
| Check | How and when the pilot measures it, and who does it |

- **If the choice does not change**, proceed: you do not need that data now.
- **If the choice changes**, that number is the first thing to measure in the pilot.

**Nuances.** After the numbers, answer in free text: "What do we know about this case that the criteria do not say?". Examples:
a tired key person, a sensitive customer, a contract about to expire, an attempt that already failed. Write who says it and
how it changes the choice. A nuance with a reason can lead to a choice different from the one the numbers suggest.

**Be careful with perceived satisfaction.** People like an immediate answer even when it does not solve the problem. Measure satisfaction after
closure, together with cases solved at first contact and reopened cases.

**Example: AI in place of Tier 1** (IT requests, Operating Guide Sec. 2.8). It applies to a ticket that today waits
for approval but is below the threshold. It is the best case: AI that is immediate and makes no errors.

| Scenario | Total time | Change | Flow Ratio |
|---|---|---|---|
| Today | 40.2 hours | – | 2.9% |
| AI in place of Tier 1 | 36.8 hours | -8% | 2.3% |
| Rule only: no manager below the threshold | 22.1 hours | -45% | 4.9% |
| Rule + AI in place of Tier 1 | 18.7 hours | -53% | 4.0% |

- **Time:** the lever is the rule, because the bottleneck is the approval. AI alone gives little.
- **Cost:** the internal work is 55 minutes per ticket. A hypothetical saving of 20% is worth 11 minutes. A handoff to
  Tier 2 is worth 30. At the same hourly cost, about one extra handoff every 3 tickets cancels the saving.
- **Uncertainty:** we do not know if the 20% is gross or net. If it is net, the calculation above applies. If it is gross and the AI costs
  absorb half of it, 5.5 minutes remain: one extra handoff every 5-6 tickets is enough. The choice to start with a pilot does not
  change; the choice to replace Tier 1 does. So the pilot first measures the net cost and the handoffs to Tier 2.
- **Capacity:** the new cases that the AI closes alone are a real gain. The cases that end up at Tier 2 make the queue longer.
- **Decision:** apply the rule first. Then start the pilot on the new cases and on triage. Replace Tier 1 when
  net saving, handoffs to Tier 2 and reopened cases hold for two sprints. What happens to the people is in Step 8.

**Result:** expected return (high if it exceeds the cost also with the prudent values, medium if it exceeds it only with the
expected values, low if it does not; if it is not economic, the process owner writes the reason) with main metric, baseline and success threshold; lean balance with the
indirect needs created and removed; Unused Talent score today and after; contribution to the DLI, for each dimension; what-if with the
chosen scenario and the break-even point.

---

## Step 8 — Impact of the change

AI changes the work of people before it changes the process. It is the point of contact with the
Leadership & People track (DLF Sec. 12.3).

| Factor | Question |
|---|---|
| People affected | How many roles and how many people change their way of working? |
| Depth | Does a tool, an activity or the role change? |
| New skills | What must they learn (to use, check, correct the AI)? |
| Expected resistance | Fears (about work, control, error), past experiences |
| Accountability | Who is accountable for the output when the AI is wrong? |
| Communication | How and when do you say it, and how do you involve the people who do the work? |

### Reskilling plan

"Reskill, not kill" is not a slogan and it is not a brake. It is an item of the roadmap, with budget and due dates. The first action is
to understand who does today the work that the AI takes:

| Who does the work | What to do | Effect on cost |
|---|---|---|
| **External supplier (outsourcing)** | A reskilling plan is not needed. Plan the exit: contract duration, notice, penalties and knowledge transfer | Cash saving, from the end of the contract |
| **Internal staff** | Write the reskilling plan together with the roadmap | At first it is freed capacity. It becomes money when it absorbs growth, avoids hiring or reduces external costs |

**For each internal role that changes, write:**

| Field | Content |
|---|---|
| Role today | Activities that move to the AI and number of people |
| New role | Higher-value work, agreed with the people. Examples: exceptions, root causes, response to the andon, higher level |
| Path | Skills to acquire, training, coaching on the job |
| Cost and owner | Hours and budget, included in Step 5. Who is accountable for it |
| Due date | Aligned with the adoption step of the roadmap that changes the role |
| Proof | The person does the new role autonomously |

**Rule:** the pilot can start while the plan is being completed. The adoption step that takes work away from internal people starts
only when new role, budget and dates are defined.

**Result:** level of impact (low if only the tool changes, medium if the tasks change but not the role, high if the role
changes or work is taken away from someone, outsourced people included), reskilling plan or supplier exit plan, and the actions for people that enter the roadmap
(involvement, training, roles and responsibilities, adoption times).

---

## Step 9 — Application model

Read the previous steps together: levels, assumptions and nuances. First the **constraints** and the **protections**, which exclude
options. Then the **guidance**, which helps you choose between the remaining ones. The person reasons on the verdict and decides it.

**The interaction model:**

| Model | What the AI does | Typical autonomy |
|---|---|---|
| **Conversational** | Assists the person on request (questions, drafts, summaries) | A0 |
| **AI in one step of the flow** | Executes a defined step of the process (classify, extract, write) in a flow governed by rules | A1-A2 |
| **Supervised agentic** | Plans and executes several steps with tools, with a person on the anomalies | A2 |
| **Autonomous agentic** | Completes the work within defined boundaries | A3 |

**The model and where it runs:** external frontier, open in a dedicated environment, local, hybrid (Step 2 and Step 6).

**Rules for reasoning (v0.2).** Rules 2, 3 and 7 and the `debt not acceptable` lock-in are protections. The others are
guidance.

1. **Gate.** If Step 0 does not pass, normally no new AI: the recommendation is lean. Keep AI already in use only if
   it respects rules 2, 3, 6 and 8; otherwise correct it, reduce it or switch it off.
2. **Autonomy.** The recommended autonomy does not exceed the lower of the autonomy allowed by the risk (Step 3) and the autonomy
   sustainable with the maturity (Step 4: 0 → A0; 1 → up to A1; 2 → up to A2; 3 → up to A3). Without the five elements
   of the andon, the maximum is A1.
3. **Data.** Quality 0 → fix the data first, no pilot; quality 1 → at most A1. `perimeter`
   constraint → local model or model in a dedicated environment; `contractual` constraint → external service only with written
   guarantees.
4. **Process fit.** It applies to each case family. Low process fit → at most conversational, until the process is
   standardized. If the purpose is `open an opportunity`, an exploratory pilot is also allowed: at most A1, limited in
   time, with a precise question to answer.
5. **Cost and return.** Compare return and total cost (Step 5 and Step 7) over the same 12 months. If the return is
   economic, compare the figures; if it is not, the process owner writes why it is worth that cost, human cost
   included. A sustainability test that is not passed is normally a blocker. If the return does not hold the comparison,
   choose a simpler model or change process.
6. **Lock-in.** With equal results, prefer the most reversible option. `debt to reduce` → start only with the
   anti lock-in plan; `debt not acceptable` → the option is excluded. This applies to external and internal lock-in.
7. **Impact.** High impact → the pilot starts from A0, even if more is allowed, and you move up with the people, not before
   them.
8. **Lean balance.** `gets worse` → it is normally a blocker: redesign the use of AI or choose a simpler
   model. It becomes `not advised` only if it gets worse even after the redesign.
   `neutral` → pilot only; extend when the balance becomes `improves`.

**Verdict for each part of the process.** A single verdict hides the differences: the current use may need correction,
the extension may be ready and full autonomy may be not advised. Divide the process into few parts, only where the
verdict really changes: current use and extension, different steps of the flow, product and the process around it, autonomy
levels. Each part receives one of these verdicts; if a step gives different results, write them for each part.

| Verdict | When | What follows |
|---|---|---|
| `proceed` | No open blocker, a return that justifies the cost, a lean balance that does not get worse | Adoption roadmap (Step 10) |
| `remove the blockers` | AI would make sense, but one or more blockers stop it today and can be removed | Unblocking plan, then roadmap (Step 10) |
| `proceed in debt` | The verdict would be `remove the blockers` (or `not advised`, only with the maximum waiver), but waiting puts the market or the continuity of the process at risk, and all the conditions below are true | Payback plan together with the roadmap (Step 10) |
| `not advised` | At least one reason in the table "Adoption not advised" (Step 10) applies | Reason, alternative, condition to reopen |

**How to reach the verdict.** Start from the order `not advised`, `remove the blockers`, `proceed`: it prevents you from missing a
serious problem. The first match is a **proposal**, not the answer. Then answer four questions:

1. Which fact weighs most in this case, and why?
2. Which nuances and assumptions can change the verdict?
3. What is the best argument against the proposed verdict?
4. Which fact would change our mind, and when will we know it?

If two verdicts are plausible, write both with the data that decides between them. If the proposed verdict does not describe
your case, distinguish two situations:

- **The blocker does not weigh here.** The process owner changes the verdict and writes fact, reason, accepted risk and
  review signal. If the new verdict is less cautious, a decision body different from the
  proposer confirms it, for example top management or a committee. The confirmation is not a waiver. It is valid only
  for guidance. It is not valid for protections, nor for a `not advised` caused by a risk that is not acceptable.
- **The blocker is real, but you cannot wait.** It is adoption in debt: you need the conditions and the waiver below.

`proceed in debt` can replace `remove the blockers`. It can replace `not advised` only with the maximum
waiver. `debt to reduce` is not an open blocker if the anti lock-in plan is written and confirmed by the process
owner, with a responsible person and a due date; if the plan is missing, it is a blocker.

### Adoption in debt: when you cannot wait

Sometimes an event forces you to move before you are ready. Waiting would put the market or the continuity of the
process at risk. In this case you can start: you accept initial debt and inefficiency, because they cost less than the stop. It is not
a shortcut: it is a written decision, with a payback plan.

| Event | Example |
|---|---|
| Market | Competitors adopt AI and customers move to them |
| People | A key person leaves and someone must manage their workload |
| Suppliers | A supplier closes or withdraws the service |
| Volumes | Requests grow more than capacity |
| Rules | A new regulation imposes times or checks that you cannot sustain today |

If a solution without AI is enough, such as a replacement person, another supplier or a rule, choose that one.

**Conditions that enable it** (all are needed):

1. **Proven event.** There is a fact with a source: lost bids, resignations, closure of a supplier. The fear of falling
   behind is not enough.
2. **Waiting costs more.** The what-if below demonstrates it with numbers.
3. **Limited scope.** Start from few case families, with a way out.
4. **Funded debt.** People and budget for the payback are assigned before you start.
5. **Signed decision.** The person accountable for the business signs the decision, the review date and the exit threshold. **The person who
   signs is not the person who proposes**, at any waiver level. If top management proposes, another body signs: the owners,
   the board of directors or the risk committee.

**What-if: justify the debt.** Use the criteria of Step 7. In addition, compare the cost of at least three scenarios over the
same months:

| Scenario | Cost to estimate |
|---|---|
| **Wait** | Recoverable loss: only the part that AI can really avoid, not the whole loss |
| **Adopt in debt** | Start + interest of each month + cost of the payback |
| **Alternative without AI** | Cost of the solution + loss that remains |

**Guidance:** the debt is justified when it costs less than waiting and less than the alternative. If a non-economic
reason also counts, such as safety or the continuity of an essential service, write it and have the person who signs assess it. Repeat the calculation with a prudent
assumption: half of the benefit and a payback that is 50% longer. If the debt does not hold with this assumption, reduce the
scope or do not proceed.

**Expected trajectory.** At first the DLI can go down: it is part of the debt. Before you start, write the expected DLI for
each sprint, its components and the minimum threshold below which you stop.

**Who can waive, and what.** Waivers have two levels. All of them are valid for a defined time.

| Level | Who decides | What it can waive |
|---|---|---|
| **Ordinary waiver** | The top management accountable for the business; if it is the proposer, another body (condition 5) | Law Zero gate (rule 1), except the clear need · process fit (rule 4) · return, cost and sustainability test (rule 5) · `debt to reduce`, with the written plan (rule 6) · lean balance `gets worse` (rule 8) |
| **Maximum waiver** | A decision body that accepts the risk in writing (for example board of directors or risk committee) | Also: allowed autonomy and andon (rule 2) · data quality and constraints decided by the organization (rule 3) · `debt not acceptable` (rule 6) · start from A0 with high impact (rule 7) · `not advised` verdict |

A waiver level says who can sign. It does not replace the five conditions above: they are always necessary.

Laws, contracts and the rights of people stay outside every waiver: no internal body can suspend them.

**The maximum waiver starts strict monitoring:**

1. **Written act.** It states accepted risk, waived rules, who decides, end date and stop threshold.
2. **Check every week.** A named person checks performance, errors and progress of the payback.
3. **Immediate stop.** A named person can stop the AI at any time. If the stop threshold is exceeded, the AI
   stops before the discussion.
4. **Report to the decision body.** At least once a month. The body confirms, reduces or withdraws the waiver.
5. **Automatic end.** On the end date the waiver expires. To extend it, a new act is needed.

Law Zero is not canceled: it is postponed, with a date. **If the waiver concerns Law Zero, it is the first debt to repay.** This also
applies when the process adapts to the tool: you can start this way, but it is debt, not an exception to the rule.

**Secondary support needs.** At first you may need activities that are normally waste: more validation,
dedicated support, training, double channel. Accept them only if they make the start sustainable. Each one has an
owner, a cost and an end date. Without an end date it is muda.

**Result:** for each part, verdict, recommended model (interaction × where it runs × sourcing), rejected alternatives with
the reason and required Jidoka devices. With `not advised`, the recommended model is "none".

---

## Step 10 — Roadmap

The content depends on the verdict of each part (Step 9): an unblocking plan, an adoption roadmap, or the reason why
adoption is not advised. A "no" without one of these three things is not a valid result. With `debt to reduce` (Step 6),
add the anti lock-in plan. With `proceed in debt` (Step 9), add the payback plan.

**Choose with Pareto.** Sort blockers, case families or causes by effect on the process. Start from the few items that
generate most of the effect, approximately 80%. The method is in the DLI Assessment, Step 5. The blockers that
expose data, people or legal obligations always come first, even if they are rare.

### Unblocking plan

One row for each blocker found in Steps 0-8, in order: first what exposes data or people, then the bottleneck, then the
rest.

| Field | Content |
|---|---|
| Blocker | What stops adoption, and the step it comes from |
| Action | The smallest one that removes it; if it is lean, a Sprint Kaizen |
| Who | Who does it and who decides it |
| Proof of removal | The measurable fact that says that the blocker is gone |
| Due date | Date of the check: if the blocker is still there, reassess the verdict |

**Example** (IT requests of the Operating Guide, Sec. 2.8):

| Blocker | Action | Who | Proof of removal | Due date |
|---|---|---|---|---|
| The bottleneck is the wait for approval (Step 0) | Delegate to Tier 1 the approvals below the threshold | IT Service Manager | Tickets that go through the manager from 80% to 20% | End of the third sprint |
| No stop-the-line (Step 3) | State who can stop the work and when | IT Service Manager | At least one real stop, managed and recorded | End of the third sprint |
| Maturity `not assessed` (Step 4) | Collect the missing data | The person who conducts the assessment | Result filled in, with the source | Before the pilot |
| Costs `not assessed` (Step 5) | Write a cost range and a spending limit | Process owner | Cost measured on real cases | During the MVP |

### Anti lock-in plan

Act first on the factors that weigh in the worst scenario of Step 6. Keep the actions proportionate: an expensive
abstraction layer for an improbable exit is Overprocessing.

| Factor | Typical action | Proof that it works |
|---|---|---|
| Data portability | Periodic export in open formats | A successful restore outside the supplier |
| Logic portability | Rules (ruleset), prompts and flows in your own files, with versions, outside the model and the tool | The same files used on a second model and a second tool |
| Memory portability | Context, examples and knowledge in your own archive, in open and interoperable formats | A second tool reads the archive and completes a test case |
| Proprietary functions | A layer between process and model, or an alternative already chosen | A test with the alternative, judged by the people who use the output |
| Exit cost | Exit test on a real case, limited in time | Hours and money measured, not estimated |
| Control of changes | Fixed model version and your own test cases | Test cases run before each change |
| Sovereignty | Clauses on data, residency and exit, or dedicated environment | Terms written and verified |
| Concentrated knowledge | Coaching on the job and at least a second autonomous person | The second person manages a real case alone |
| Non-standard method | Standard written with the expert and tested by the team | A colleague gets the same result by following the standard |
| Replacement time | Onboarding path with real cases | Measured time to become autonomous |

For each action, also write who does it, the due date and the **exit threshold**: the fact that starts the change
(for example a price above a limit or the withdrawal of a function). When the plan is closed, repeat the decision of Step 6:
the debt becomes positive, or you exit.

### Payback plan (adoption in debt)

One row for each waived rule and for each secondary support need:

| Field | Content |
|---|---|
| Debt item | Waived rule or support activity |
| Interest | How much it costs each month: hours, money, errors, effort of people |
| Payback action | The smallest one that reduces it |
| Who | Who does it and who decides it |
| Proof of closure | The measurable fact that says that the item is closed |
| Due date | End date |

**Payback rules:**

1. At each Sprint Kaizen, at least one intervention reduces the debt. If Law Zero is waived, it is the first item of the plan
   and the first intervention acts on it.
2. At each Review, check interest, due dates and DLI against the expected trajectory.
3. The scope does not extend until the debt decreases.
4. With the maximum waiver the check is weekly, not only at the Review.
5. If a due date is missed, the person who signed the waiver decides by the next sprint: reduce the scope, stop or refinance.
6. The debt is closed when the verdict, reassessed without waivers, is `proceed`.

### Adoption not advised

| Reason | Signal | Alternative to propose |
|---|---|---|
| The need is missing | No measurable problem without naming AI | No intervention, or go back to VALUE |
| It answers a symptom | AI serves only an indirect need, for example the requests on the status of a ticket | Remove the cause, usually the wait |
| Less is enough | A rule, a form or the elimination of the step gives the same result | That solution, with its metric |
| The bottleneck stays human by choice | The decision must stay with a person (accountability, law, trust) | Reduce and group the decisions, do not automate them |
| The cost is not recovered | Total cost, human cost included, above the return even with the simplest model. If its price is not known, the cost is a blocker: `remove the blockers` | Change process |
| The risk is not acceptable | Severe and irreversible error that the person cannot catch even at A0, or use forbidden by laws or contracts | Human process with better checks |
| The requested autonomy exceeds the allowed one | A2 or A3 is requested from the start, and rules 2 and 3 allow less | The same part at the allowed level, with its own verdict |
| The waste moves | Lean balance `gets worse` even after you redesign the use of AI | Remove the cause of the indirect need; leave people the work that makes them grow |
| The blockers cannot be removed | It would take more time or money than the return is worth | Reassess at a date or at a written condition |

Always write three things: the reason with its source, the recommended alternative and **what would have to change** to
reopen the assessment.

### Adoption roadmap

The roadmap is a ladder of adoption steps. Each one has a small initiative, a metric and a condition to move up.

| Adoption step | Initiative | Main metric | Signal to move up |
|---|---|---|---|
| 0 | Pre-AI simplification (Sprint Kaizen), if Step 0 did not pass | DLI, Flow Ratio | Step 0 passed |
| 1 | Pilot on the recommended model, on 1-2 use cases (from A0 if the impact is high, rule 7) | Metric of Step 7 | Success threshold reached for two sprints and measured lean balance that improves |
| 2 | Extension to the whole process, with the Jidoka devices | Metric of Step 7 net of indirect needs | Anomalies below the threshold, people trained, reskilling plan started |
| 3 | Next autonomy level, if risk and maturity allow it | Metric of Step 7 and rate of human intervention | New assessment of Steps 3-4 |

Each adoption step is a Sprint Kaizen cycle with the Lean Test (DLF Sec. 3.6): the initiative must trace back to a principle and to
a value, otherwise it is theater. The signal to move up is guidance: the process owner can move up earlier or later, and
writes the reason. The protections of Step 9 stay valid.

**Roadmap suggested by a skill or an agent.** A skill (for example the Lean
Advisor) or an agent can propose the roadmap, starting from the Report below. The proposal stays a draft: the practitioner and the
process owner decide it. For this reason the Report has a fixed form, readable also by a process mapping
tool that uses AI readiness as a lens on top of the map.

---

## Language of the assessment and of the results

Questions, results, reports, plans and operational instructions follow rules inspired by the aerospace standard ASD-STE100
(Simplified Technical English), adapted to the language of the output. A result that people do not understand creates an indirect need: the
request for clarification.

| Rule | How to apply it |
|---|---|
| Only one idea per sentence | Maximum 20 words in instructions, 25 in descriptions |
| Active voice | Write who does the action |
| One term for each concept | Always the same; acronyms and lean terms explained at first use |
| No vague words | A fact, a number or a date in place of "optimize", "soon", "adequate" |
| One action per step | Start with the verb; conditions and warnings before the action |
| Complete action | Who does it, by when, how to check that it is done |
| Complete result | Value, meaning, evidence, consequence, next step |
| Data, estimate or judgment | Always stated; if it is missing, `not assessed` and how to get it |

**Clarity test:** a person who does not know the DLF reads the report and states the verdict, the reason and their next action. If
they cannot, rewrite the report.

---

## AI Readiness Report

One report for each process; Steps 9 and 10 repeat for each part. The fields are designed to be read by a person
and by a tool. Next to each result, write the reason and the source, so that the reader can tell measured
data from an estimate. Each result can be `not assessed`.

| Field | Content |
|---|---|
| Process | Name, flow unit, boundaries, date of the assessment |
| Step 0 — Law Zero | AI today: `absent` / `already in the process` / `part of the product` · purpose: `accelerate` / `open an opportunity` · `pass` / `no pass` and required lean action |
| Step 1 — Process fit | For each case family: share, five factors 0-3, limiting factor, low · medium · high. Then the step with the highest leverage; if changed: level of the rule, who decided, reason |
| Step 2 — Data | Quality 0-3 · constraint `none` / `contractual` / `perimeter` |
| Step 3 — Allowed autonomy | Risk map · A0-A3 · roles of the person · five elements of the andon · other Jidoka devices |
| Step 4 — Maturity | 0-3 and main gaps |
| Step 5 — Total cost | Economic (range, 12 months) · sustainability test · human (low, medium, high) |
| Step 6 — Lock-in | External and internal, each one low · medium · high, with the limiting factor · choice on the two axes · risk and worst scenario · `not relevant` / `positive debt` / `debt to reduce` / `debt not acceptable`, with review date and exit threshold; if changed: level of the rule, who decided, reason |
| Step 7 — Return | Low · medium · high, main metric, baseline, threshold · lean balance `improves` / `neutral` / `gets worse`, indirect needs created and removed, Unused Talent today and after · contribution to the DLI for each dimension, expected or measured · what-if: scenarios, choice, break-even point, assumptions to check and nuances |
| Step 8 — Impact | Low · medium · high, actions for people · outsourced work: exit plan · internal work: reskilling plan |
| Step 9 — Verdict and model | For each part: `proceed` / `remove the blockers` / `proceed in debt` / `not advised` · interaction × where it runs × sourcing, rejected alternatives · fact that weighs most, argument against, fact that would change our mind · if the verdict is different from the proposed one: reason, accepted risk, who confirms |
| Nuances | For each step where they are needed: what the scale does not say, who says it, how it changes the choice |
| Step 10 — Roadmap | For each part: unblocking plan, adoption steps, or reason, alternative and condition to reopen · anti lock-in plan, if required · payback plan, if you proceed in debt, with event, what-if, expected DLI trajectory, waiver level, who proposed, who signed, end date and stop threshold |

---

## No AI index: the contribution to the DLI

A single "AI readiness" number would give a false precision. It would hide exactly the limits (data, risk, people)
that must decide. For this reason the result is the profile with the decision of Step 9.

The number you need already exists: it is the DLI of the process. AI contributes to the DLI like every other intervention, for better or
for worse (Step 7). In this way you can compare the result of AI with the result of any other lean action.

---

## Anti-patterns

| Anti-pattern | Signal | Countermeasure |
|---|---|---|
| **AI washing** | The value is to be able to say "we have AI" | Step 0 and main metric of Step 7 |
| **Agent first** | You choose the agent and then look for the process | Rule 2 of Step 9: autonomy ≤ risk and maturity |
| **Silent lock-in** | Nobody decided the supplier, it happened | Step 6 written as a decision on the debt |
| **Forgotten debt** | The lock-in was accepted, but nobody looks at threshold and review date anymore | Owner and review in the report; without them, the debt is not positive |
| **People on guard over the AI** | The most experienced people spend their days correcting drafts | Lean balance (Step 7), with Unused Talent assessed on its own |
| **Saving on tokens** | People do repetitive tasks by hand because the AI costs too much | Sustainability test (Step 5): smaller model, fixed rule, fewer steps |
| **Knowledge in one head** | Only one expert can do or check the work | Internal lock-in (Step 6): standard and second autonomous person |
| **Captive memory** | Rules and memory live only inside the tool | Ruleset and memory outside the model and the tool (Step 10) |
| **The proposer approves their own proposal** | The same person proposes and signs the debt | The person who signs is not the person who proposes (Step 9) |
| **Reskilling in words only** | The principle is stated, but new role, budget and dates are missing | Reskilling plan (Step 8) in the roadmap |
| **Decision tree** | You fill in the fields and follow the rule without reasoning on the case | Nuance in each step, assumptions in the what-if (Step 7), four questions on the verdict (Step 9) |
| **Urgency without evidence** | "Everyone does it" is enough to start | Conditions of adoption in debt (Step 9) |
| **Debt without payback** | The adoption in debt has no due dates or budget | Payback plan (Step 10); without it, you do not start |
| **Average that hides** | Only one level for the whole process | Case families and profile of the factors (Step 1) |
| **ROI of hours only** | You count the hours saved without subtracting validation and exceptions | Return net of indirect needs |
| **Invisible human cost** | The business case ignores effort, trust and skills | Step 5 human cost and Step 8 impact |
| **Automating the symptom** | The AI answers an indirect need (for example a chatbot for "what is the status of my ticket?") | Remove the cause of the wait: the indirect need disappears (DLF Sec. 8) |
| **Outside the bottleneck** | The AI accelerates a step that does not govern the throughput | Step 0 and highest leverage of Step 1 |

---

## Open questions for the next version

- Are the 0-3 scales the right ones? They must be tested on at least three processes of different tracks.
- Is one maximum duration needed for all waivers, or does the person who signs decide it each time?
- Should the human cost be measured with the people (a short questionnaire) or estimated by the practitioner?
- Should the lean balance also block when only one muda goes up a little, or is a tolerance needed?
- Are the four questions of Step 9 enough to bring out the nuances, or are others needed?
