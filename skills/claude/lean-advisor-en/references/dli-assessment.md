---
asset: dli-assessment
version: 2.5
compatible-with: DLF v2.5 · Operating Guide v1.5
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# DLI Assessment — Complete Operating Guide (v2.5)

This file guides the Lean Advisor through the whole Digital Lean Index (DLI) assessment, from Step 0 to Step 6. Follow
the steps in order. Do not skip any step in silence: if a step is not necessary, write the reason.

**How to read the rules.** The assessment helps you to reason. It does not decide for the person. Formula, definitions and
evidence stay the same for everyone. Thresholds, priorities and actions are guidance: you can choose differently, if you write the fact, the reason,
the accepted risk and the review signal (DLF Sec. 3.3). Uncertain data is an assumption with a range, not a blocker.

**What changes in v2.5**: the text is rewritten with the DLF language rules. The numbers of four muda are corrected
in the muda → source map of Step 3. Steps 0-6, the DLI formula and the thresholds do not
change. Thresholds and priorities are declared as guidance. The version history is in the
[CHANGELOG](https://github.com/AleWayfarer/digital-lean-framework/blob/main/CHANGELOG.md).

---

## Contents

1. [Step 0 — Strategic Orientation](#step-0)
   - 0A — Identify the Flow Unit, Boundaries, Abstraction
   - 0B — Positioning on the Efficiency Matrix
   - 0C — Identify direct and indirect needs
   - 0D — Internal customer-supplier chain
   - 0E — Flow visibility (Pillar 5 Digital Jidoka)
2. [Step 1 — Process Selection](#step-1)
3. [Step 2 — Digital Value Stream Map](#step-2)
4. [Step 3 — Muda Assessment](#step-3) **(source-aware)**
5. [Step 4 — DLI Calculation](#step-4)
6. [Step 5 — Intervention Plan](#step-5) **(matrix-aware, Jidoka-aware and source-aware)**
7. [Step 6 — Re-assessment](#step-6)
8. [Composite DLI Formula](#formula)
9. [Interpretation Table](#interpretazione)

---

## <a name="step-0"></a>Step 0 — Strategic Orientation

Before any calculation, answer **five** fundamental questions.

### 0A — Identify the Flow Unit, the Boundaries, the Abstraction Level

> Who or what goes through the process? What are the boundaries of the process that you are analyzing? At what abstraction level are you looking at it?

Step 0A declares three things:
- the flow unit: who or what goes through the process;
- the system boundaries: where what you call "the process" begins and ends;
- the abstraction level: macro, meso or micro.

The boundaries and the level are **explicit strategic choices**, not assumptions made in advance.

**Flow unit.**

Questions to ask:
- "Describe in one sentence the process that you want to analyze."
- "Who or what enters the process, and who or what comes out transformed?"
- "If you had to follow one single 'object' from beginning to end, what is it?"

The flow unit is NOT the tool (the ticket, the alert, the course). It is the value that goes through the process.

| Domain | Correct flow unit | WRONG flow unit |
|---|---|---|
| Cybersecurity | The business process whose integrity must be guaranteed | The alert, the incident, the ticket |
| IT and Digital Service Delivery | The user's request (the need) | The IT ticket |
| Leadership & People: training | The need for competence → applied competence | The course, the classroom hours |
| Leadership & People: recruitment | The candidate → productive employee | The CV, the open position |
| Leadership & People: decisions | The decision to make | The report, the meeting |
| AI Adoption | The process to accelerate or the new capability to create | The model, the prompt, the license |
| Digital Transformation Programs | The business process to transform | The IT project, the feature |

If the user confuses the flow unit with the tool, correct the user:
> "Caution: you are describing the tool (the ticket), not the flow unit.
> The flow unit is what has value for the customer of the process. Who is the
> customer? What does the customer need?"

**System boundaries.**

You can read the same process with different boundaries. Each choice produces a different throughput time and different
indirect needs. The throughput time is the total time to go through the process: processing plus waiting. Declare the boundaries
explicitly before you continue.

Questions to ask:
- "Where do we declare that the process begins? The first observable trigger event (e.g. ticket opened), the latent need of the customer (when the customer began to need it), or an intermediate point?"
- "Where do we declare that the process ends? Formal closure, validation in production, customer confirmation, no problem for N days?"
- "What are we trying to see? The process as management describes it, or the process as the customer lives it?"

Different boundaries → different throughput time → different intervention plans. No choice is right in advance. There is a
choice that is consistent with what you want to optimize.

**Abstraction level.**

Questions to ask:
- "At what level are we looking at the process? Chain of teams (macro), chain of roles in a team (meso), chain of activities in a role (micro)?"
- "For a first assessment, you normally choose the macro level. If a specific bottleneck emerges, you go down one level."

Output of Step 0A:
- Flow unit: [what]
- Declared boundaries: [from X to Y, with rationale]
- Abstraction level: [macro / meso / micro]

RED FLAG: if the user cannot answer the question "where does the process begin and where does it end", discuss the boundaries first.
The discussion is already a valuable output. If the doubt remains, write provisional boundaries as an assumption, with who confirms them
and when. Use the same boundaries for the whole assessment and confirm them before Step 4. If they change, measure again.

### 0B — Positioning on the Efficiency Matrix

> Where is the process today on the Efficiency Matrix (flow × resource), and
> where does management want to be (target quadrant)?

Step 0B positions the process on the Efficiency Matrix of Pillar 3 (DLF v2.5 Section 7.5). The matrix has two
independent dimensions: flow (how much the flow unit flows) and resource (how much the resources are used).

Ask management two things:
- where the process is today (current quadrant);
- where management wants to be (target quadrant, that is, the strategic ambition).

The formal output is: current position + target on the matrix + preliminary reachable frontier.

**The four quadrants:**

| Quadrant | Flow | Resource | Type of choice |
|---|---|---|---|
| **Desert** | Low | Low | Nobody chooses it deliberately. You must always leave it. |
| **Islands** | Low | High | Low-cost model: the customer pays the price and accepts low flow. Legitimate choice (e.g. low-cost airline, fast food, discount retail). |
| **Ocean** | High | Medium/low | Lean flow model: the customer pays for speed. Classic lean. Premium services, time-sensitive B2B, healthcare, critical IT. |
| **Perfect State** | High | High | Theoretical asymptote: you get closer to it but you do not reach it. It is a benchmark, not a realistic destination. |

**Questions to position the CURRENT process:**
- "How much of the throughput time is actually work vs waiting? (High/low flow)"
- "Are the team's resources 100% saturated, or do they have a capacity buffer? (High/medium/low resource)"
- "When a peak arrives, what happens: does a queue build up (high resource) or
  are resources reallocated (medium resource with buffer)?"
- "Do today's operational metrics measure utilization or the speed of the flow?"

**Questions to declare the TARGET quadrant:**
- "What is the business model of the process? Does the customer pay for speed or for price?"
- If the customer pays for speed, the target is usually the Ocean
- If the customer accepts low flow in exchange for the price, the target is usually Islands
- If the model is mixed, divide the process into case families and write a target for each one
- If the current quadrant is Desert → the target is any other quadrant

**No choice is right in advance. There is a choice that is consistent with the business model.** The framework does not prescribe
the quadrant: it helps to surface a conscious choice.

**If management cannot declare the target yet**, do not stop the assessment. Write a provisional target as an
assumption, with who confirms it and when. Steps 1-4 measure today's process and stay valid. Before you choose the
interventions (Step 5), confirm the target or choose actions that are useful with any target.

**Reachable frontier (preliminary):** the reachable frontier is the realistic ceiling of the process. Observe the
variation of the process and assess this ceiling qualitatively. The higher the variation, the lower the
frontier. Examples:
- Low variation → HIGH frontier (you can get close to the Perfect State, ~90+)
- Medium variation → MEDIUM frontier (upper part of the target quadrant, ~75-85)
- High variation → LOW frontier (only the lower part of the target quadrant, ~60-70)

This assessment is preliminary. Refine it in Step 2, when you have mapped the VSM and collected the flow physics
data. The VSM (Value Stream Map) is the map of the value stream.

**RED FLAG**: if the user declares the "Perfect State" as the target without qualifying it, intervene:
> "The Perfect State is a theoretical asymptote: it is a benchmark, not a destination. Let's declare the target again as Ocean,
> or as Islands if the model is low-cost. Let's use the Perfect State as a direction, not as a reachable goal."

### 0C — Identify direct and indirect needs

> What is the *direct* need of the flow unit? What *indirect* needs
> does the process generate because the flow is low?

This fundamental diagnostic lens comes from *This is Lean* by Modig and Åhlström. It separates two things: the value that
the flow unit really wants, and the "chase work" that the process generates when it works badly.

**Operational definitions:**

- **Direct need**: the "hard" value that the customer/user really wants. For an IT ticket: the restored access.
  For a security incident: the mitigation of the business risk. For a training request: the
  applicable competence.

- **Indirect need**: the "soft" value that arises *while the flow unit waits or goes through a slow process*.
  It is information, reassurance, updates, contact. When the flow is fast, this need disappears. When
  the flow is slow, it generates additional work: reminder calls, status updates, tracking dashboards, escalations,
  backlog review meetings.

**The key point**: indirect needs are not value, they are a **symptom of low flow**. The work that they generate is
muda (waste), even if it looks like "customer service".

**Questions to ask:**

- "What is the direct need of the flow unit? What does the customer of the process
  really want to get?"
- "While the process is in progress (processing or waiting), does the customer
  contact someone to ask for updates? How often?"
- "Are there dashboards, status reports, backlog review meetings, or
  status communications that exist only to manage the waiting?"
- "Are there escalations that start when the process takes too long? How many?"
- "If the process closed in half the current time, which of these
  tasks would disappear?"

The last question is the most useful. It separates the work *generated* by low flow from the work that is structural to the process.

**Red flag**: if the user says "but customer support is value for the customer!", correct the user:
> "There is an important distinction. The customer asks for the status because they do not know where their ticket is. To answer them
> is NOT value: it is muda, generated by a process that has not given them an answer yet. If the ticket closed in 4
> hours instead of 4 days, nobody would call to ask for the status. That support work would disappear."

**What to do with them**: use the indirect needs that you identified to read the Muda Assessment (Step 3). Give intervention
priority to the muda with an associated indirect need. If you eliminate them, you also eliminate the chase work. See the field
"Associated indirect need" in the Muda Checklist of DLF v2.5.

**Output 0C:**
```
0C — NEEDS
• Direct need: [one sentence]
• Indirect needs generated: [list]
• Estimated chase work: [% of team time allocated to serve
  indirect needs, if it can be quantified]
• Muda most impacted by indirect needs: [to be identified in Step 3]
```

### 0D — Internal customer-supplier chain

> Break the process into its sub-phases. For each one, identify: who the internal customer is, what you deliver to them, which
> indirect need you generate in them.

Step 0D makes Pillar 2 of DLF v2.5 (Section 6) operational. Do it before the VSM (Step 2), because it establishes
how to read the process and not only what happens. Without this step, there is a risk that the VSM describes well a process
that is read badly. Read the process as a "chain of value links", not as a "list of tasks".

**Operational procedure:**

1. List the sub-phases of the process (usually 4-8 main steps).
2. For each sub-phase, identify the **internal customer**, that is, the downstream step: name, role, team. If the answer
   is vague ("then it goes to operations"), the pillar is not applied: ask for a specific answer.
3. For each sub-phase, identify the **output delivered** to the internal customer: data, document, decision,
   system. State the concrete object, not an abstraction.
4. For each sub-phase, identify the **indirect need generated** in the internal customer: requests for
   clarification, redeliveries, escalations, duplicated work, status updates.
5. For each sub-phase, apply the **Pillar 2 diagnostic test**: "If I remove this output, does the final customer
   notice?". If the answer is no, the output is an internal convention that is no longer necessary. Consider it a candidate
   for elimination.

**Template of the internal chain matrix:**

| Sub-phase | Internal customer | Output delivered | Indirect need generated |
|---|---|---|---|
| [e.g. Incident Triage] | [L2 Analyst] | [Classified ticket + initial logs] | [Reclassification if the severity is inaccurate] |
| [e.g. L2 Analysis] | [Resolution specialist] | [Documented diagnosis] | [Questions for clarification if the diagnosis is superficial] |
| [...] | [...] | [...] | [...] |

**RED FLAG**: if a sub-phase does not have a clearly identifiable internal customer, it is a candidate for structural
waste: Overprocessing or Inventory. Ask: if nobody downstream really receives something useful, why does that
sub-phase exist?

**What to do with it**: complete the internal chain matrix before the VSM (Step 2). The VSM extends its information with
times, WIP (Work in Progress) and variation. The matrix is also crucial for Step 3 (Muda
Assessment). The indirect needs GENERATED internally are often more numerous than those visible to the final customer.

**Output 0D:**
```
0D — INTERNAL CUSTOMER-SUPPLIER CHAIN
• Number of sub-phases documented: [N]
• Sub-phases without a clear internal customer: [list — candidates for elimination]
• Indirect needs generated along the chain: [total count per link]
• "Noisiest" links (high volume of indirect needs generated): [list]
```

### 0E — Flow Visibility — Pillar 5 Digital Jidoka

> Can you observe the process while it works? Are there explicit thresholds for anomaly
> detection? Is there a power/duty to "stop the line" (stop the flow)? Are the quality gates (quality checks)
> built-in, that is, inside the process, or downstream?

Step 0E applies Pillar 5 of the DLF (Sec. 9 — Digital Jidoka). The principle: a process to improve must be
visible while it works, not only afterward. Without visibility, every intervention is blind: it is "JIT without Jidoka" (JIT:
Just in Time). It is one of the main reasons why lean initiatives fail.

**The four Digital Jidoka assessment questions:**

| Device | Question | Levels |
|---|---|---|
| Visual management | Are there real-time flow dashboards (current throughput time vs baseline, WIP per step, bottleneck throughput)? Or only status dashboards ("how many open tickets")? | Yes = flow / Partial / Status only / No dashboard |
| Andon / Anomaly detection | Are there explicit thresholds on WIP, throughput time, SLA (Service Level Agreement, the agreed level of service) with automatic notification? Or do anomalies emerge only when they are already severe? | Explicit automatic thresholds / Manual thresholds / SLA only / No thresholds |
| Stop the line | Does the team have a declared power/duty to stop the delivery if the quality is not sufficient? And does the team exercise it in practice? | Declared + exercised / Declared but never exercised / Does not exist |
| Built-in quality | Are the quality gates at the step (pre-merge, in pipeline, pre-deploy) or at the end of the process (final UAT, User Acceptance Test; audit afterward)? | Built-in / Mixed / Downstream |

If nobody can answer a question, write `not assessed` and who can answer. Do not infer the level.

Follow-up questions:
- "If the flow deviates significantly *now*, would someone know in the next 5 minutes? 30 minutes? Tomorrow? Next week?"
- "Are the existing dashboards fed for the operational team (action) or for management (status)? Test: if the dashboard disappeared, would the operational team lose the ability to intervene?"
- "When an anomaly is detected, is there an automatic/predefined action, or does a chain of emails and meetings start?"
- "Are the security framework, QA (Quality Assurance) and compliance integrated in the process, or are they checks at the end of the process?"

**RED FLAG status vs flow dashboard**: if the answer to Visual Management is only "we have status dashboards",
declare the gap explicitly: "You have visibility of status, not of flow. For the DLF this is a Pillar 5 gap.
It must be addressed in Step 5, before the three interventions."

**RED FLAG alert overload**: if the user says "we have dozens of alerts a day", ask how many alerts really lead
to an action. If the answer is "5-10%", it is not anomaly detection: it is noise. Calibrate the thresholds on the real baseline of the
process, not on the defaults of the tool.

**RED FLAG theoretical stop-the-line**: sometimes the team declares that it has the "power to block the delivery", but under
business pressure it never exercises it. This is worse than not having the principle, because it creates the illusion that the
device exists. In this case, declare the deviation between theory and practice explicitly.

**Output 0E:**
```
0E — FLOW VISIBILITY (Pillar 5)
• Visual management: [Yes = flow / Partial / Status only / No dashboard]
• Anomaly detection: [level with examples of thresholds]
• Stop the line: [Declared + exercised / Declared, not exercised / Absent]
• Built-in quality: [Built-in / Mixed / Downstream]
• Dominant Jidoka gap: [which of the 4 is most critical — steers Step 5]
```

**Overall output of Step 0:**
```
STEP 0 — STRATEGIC ORIENTATION
• Process: [name]
• Flow unit: [what]
• Declared boundaries: [from X to Y, with rationale]
• Abstraction level: [macro / meso / micro]
• Current quadrant on the matrix: [Desert/Islands/Ocean/Perfect State]
• Declared target quadrant: [...]
• Movement vector: [from → to]
• Preliminary reachable frontier: [qualitative, e.g. "~65 given high variation"]
• Direct need: [one sentence]
• Indirect needs generated: [list]
• Estimated chase work: [% of team time]
• Internal chain matrix: [N sub-phases documented]
• Flow visibility (Jidoka): [4 levels + dominant gap]
```

---

## <a name="step-1"></a>Step 1 — Process Selection

Questions to ask:
- "What is the name of the process?"
- "Where exactly does it begin? (entry trigger)"
- "Where exactly does it end? (final output / completion condition)"
- "Who is the owner of the process?"
- "Who are the main stakeholders?"
- "How many people/teams are involved?"

**Output Step 1:**
```
STEP 1 — SELECTION
• Process: [name]
• Start: [trigger]
• End: [output/condition]
• Owner: [who]
• Stakeholders: [who]
• Teams involved: [how many, which]
```

---

## <a name="step-2"></a>Step 2 — Digital Value Stream Map

Guide the user to map the process end-to-end. A visual tool is not necessary: a structured list is enough.

Step 2 also collects three data items to read the process with the Three Laws of Flow (DLF v2.5, Section 7 — Pillar
3):

- **WIP per step** (Little's Law): units in the queue or in processing at the same time
- **Bottleneck** (Law of Bottlenecks): the step that limits the process, identified by observation
- **Qualitative variation** (Law of the Effects of Variation): qualitative assessment, NOT quantitative

For each STEP of the process, collect:
1. **Name of the step**
2. **Who does it** (person/team/system)
3. **Tool used** (if digital)
4. **Processing time** (how long the actual work takes)
5. **Waiting time** (how long the unit waits before/after)
6. **Handoff** (who it goes to and how)
7. **Decision point?** (yes/no — if yes, what the options are)
8. **Average WIP**: units in the queue + in processing, counted at the time of the assessment. Example: "on average 15 tickets in
   the queue + 3 in processing = WIP 18"
9. **Qualitative variation**: stable / variable / highly variable, both in the processing times and in the arrivals

Suggest this way to proceed:
> "Let's start from the trigger event. What happens when [flow unit] enters the process? Who does what? With which
> tool? How long does it take? How many are already in the queue in front? Are the times stable or do they vary? Then what happens?"

Proceed one step at a time. Do not ask for the whole process at once.

### Identification of the bottleneck

After you map all the steps, identify the **bottleneck** of the process. Use two observable signals (Law of
Bottlenecks):

1. **Where does a queue form?** Look for the step with the highest WIP, or the step in front of which waiting work builds up.
   That step is a bottleneck candidate.
2. **Where is there idle time downstream?** If the sub-processes after that step wait, the bottleneck is confirmed.

> If the user has difficulty in identifying the bottleneck, ask:
> - "If a flow unit entered now, in which step would it stay in the queue
>   the longest?"
> - "If that step worked twice as fast, would the throughput of the
>   process double? (if yes, it is the bottleneck)"

If the delay comes from a fixed date, for example a meeting every two weeks, also ask: "Without that wait, does the
throughput time decrease?". If yes, treat it as the constraint, even if the throughput does not change.

**Caution**: the bottleneck is not always a classic "work" step. It can be:
- a **person** (the only decision authority);
- an **approval level**;
- a **ritual** (e.g. a monthly board that unblocks decisions);
- a **system** (e.g. a weekly deployment window);
- an **external constraint** (e.g. a supplier SLA).

### Assessment of variation

> **IMPORTANT — Nature of the assessment.** In the DLF you assess variation in a **qualitative, NOT quantitative** way.
> A rigorous measurement requires distribution data on arrivals and process times: statistical analysis,
> coefficient of variation, possibly Kingman's formula. This is out of the scope of a standard DLI
> assessment.
>
> The qualitative assessment is enough to identify the *presence* of the problem and to steer the interventions. To
> *size* the problem, you need quantitative analysis. It is a later maturity level of the lean practitioner.

Qualitative questions to ask:

- "Are the processing times stable or do they vary a lot? Between the average time
  and the maximum time, how big is the difference?"
- "Are the arrivals predictable (regular cadence) or in peaks (e.g. all on
  Monday, at the end of the month, after a release)?"
- "When a peak arrives, what happens: does a visible queue form?"
- "Are external interruptions (escalations, urgent requests, out-of-scope requests)
  rare or frequent?"

Classify the variation into three qualitative levels:

- **Stable**: predictable times and arrivals, few peaks, few interruptions.
- **Variable**: significant deviations from the average, peaks
  that you can recognize but also absorb.
- **Highly variable**: large deviations, unpredictable peaks, frequent external interruptions. The queues probably
  grow out of control.

If the case is between two levels, choose the more variable one and write why.

### Decision: group, method or upstream cause

The group averages can hide two problems. Before you close Step 2, ask two questions.

**Question 1 — "For the same type of work, do people follow the same method and have similar times?"**
- **Yes**: use the Cycle Time of the group and work on the group.
- **No**: raise the **Method warning**. The group data is not enough: someone can compensate for the others. Compare the
  ways of working. Assess Unused Talent (#8) carefully in Step 3. Then define a standard with the team.
  If only one person knows the method, also flag the **internal lock-in**: with turnover, the knowledge is lost.

**Question 2 — "Do the requests come from problems that we generated, one or more than one?"**
- **No**: work on the process.
- **Yes**: raise the **Root cause warning**. The process can work well and treat only the symptom. Classify the
  requests by origin. Then look for the upstream cause, where the problem starts.

The two warnings can be raised together. They do not enter the DLI formula: they steer Step 5. If the data
to answer is missing, write "not assessed".

> **Caution**: compare the methods, do not evaluate people. Collect the data in aggregated or anonymous form. If you need
> a measure for each person, check it first with the HR and legal functions.

At the end, calculate the aggregate metrics:
- **Total throughput time** = sum of all the times (processing + waiting)
- **Total processing time** = sum of the processing times only
- **Total number of handoffs**
- **Number of tools involved**
- **Number of approval levels**
- **External dependencies**
- **Total WIP**: sum of the WIP per step. As an alternative, use the WIP of the bottleneck as an estimate of the WIP of the system
- **Bottleneck identified**: step + description
- **Overall variation**: stable / variable / highly variable

These numbers are used for:
- The DLI calculation (Step 4): throughput time, handoffs, tools, approvals, dependencies
- The intervention plan (Step 5): WIP, bottleneck and variation steer the priority of the interventions

**Output Step 2:**
```
STEP 2 — VALUE STREAM MAP
[Step-by-step table with columns: name, who, tool, processing, waiting,
 handoff, decision, WIP, variation]

AGGREGATE METRICS:
• Throughput time: [X hours/days]
• Processing time: [X hours/days]
• Handoffs: [N]
• Tools: [N]
• Approval levels: [N]
• External dependencies: [N]

FLOW PHYSICS METRICS (they steer Step 5, they are not part of the DLI):
• Total WIP: [value]
• Bottleneck identified: [step] — signals: [queue in front / idle time after]
• Overall variation: [stable / variable / highly variable]
  (qualitative assessment)

WARNINGS (they steer Step 5, they are not part of the DLI):
• Method: [raised / not raised / not assessed] — evidence: [differences between the ways of working]
• Root cause: [raised / not raised / not assessed] — evidence: [origin of the requests]
```

---

## <a name="step-3"></a>Step 3 — Muda Assessment (source-aware)

For this step, use the [Muda Checklist](muda-checklist.md). Follow the detailed guide for each muda.

Scoring: 0 = absent, 1 = minor, 2 = moderate, 3 = severe. Support each score with at least one piece of concrete evidence.

**Source-aware reading**: score the 9 muda. Then link the dominant muda (score ≥ 2) to the **three sources of
inefficiency** (DLF v2.5 Sec. 8.1). The three sources are the causal reading: they explain *why* the muda emerge and *where*
to intervene to eliminate them at the root.

**Muda → source of inefficiency map:**

| Source of inefficiency | Muda typically generated |
|---|---|
| **1. Long throughput time** — the flow unit stays in the system longer than necessary | Waiting (#2), Inventory (#6) |
| **2. Too many flow units in process (high WIP)** — the system handles many things at the same time | Overprocessing (#1), Inventory (#6), Unused Talent (#8), Perfection Trap (#9) |
| **3. Too many restarts/handoffs per flow unit** — loss of context at each handover | Transport (#7), Defects (#4), Motion (#5), Overproduction (#3) |

The map is typical, not automatic: check the association with the evidence of the case.

The three sources are interconnected. A system that focuses only on resource efficiency tends to have all three
together. Usually, however, *one is dominant*: the one that generates most of the severe muda observed.
If the count and the evidence of the case do not agree, the evidence prevails: write which evidence and why.

**Output Step 3:**
```
STEP 3 — MUDA ASSESSMENT (source-aware)
• Score of the 9 muda: [table muda → score → evidence]
• Dominant muda (score ≥ 2): [list]
• Muda → source of inefficiency map: [table]
• Dominant source of inefficiency: [Long throughput time / High WIP / Many restarts]
• Rationale: [why this one is dominant — which muda trace back to it]
```

The dominant source steers Step 5. With the priority interventions, attack the source, not only the symptoms (the single
muda).

---

## <a name="step-4"></a>Step 4 — DLI Calculation

> **Note**: the 4 dimensions of the composite DLI are Waste Score, Flow Ratio, Complexity Score and Value Alignment. The three
> flow physics metrics of Step 2 (WIP, bottleneck, variation) do NOT enter the DLI calculation. They steer
> the intervention plan of Step 5 and become sprint metrics for the Kaizen. They complement the DLI, they do not
> replace it.

### 4 Dimensions

**1. Waste Score**
- Input: sum of the scores of the 9 muda (range 0-27)
- Normalization: (1 - WasteScore/27) × 100
- Result: 0 (critical) → 100 (clean)

**2. Flow Ratio**
- Input: from the Value Stream Map (Step 2)
- Formula: (Processing time / Throughput time) × 100
- Processing time: all the actual work, including the work that does not add value. You read the work that does not add value in the Value
  Alignment and in the Waste Score
- Result: 0% → 100% (ideal)

**3. Complexity Score**
- Input: from the Value Stream Map (Step 2)
- Formula: (N tools × 1) + (N handoffs × 2) + (approval levels × 3) + (external dependencies × 2)
- Reference benchmark:
  - Simple process: < 15
  - Medium process: 15-30
  - Complex process: > 30
- Inverse normalization: (1 - Score/Benchmark_max) × 100
  - Benchmark_max: define it with the user (default 50 for a standard IT process). Use the same value in each recalculation
  - If Score > Benchmark_max, the result is 0 (not negative)

**4. Value Alignment**
- Classify each activity in the Value Stream Map:
  - **Type A**: directly linked to outcomes of value for the customer/user
  - **Type B**: necessary but does not add value (compliance, governance, admin)
  - **Type C**: does not add value and is not necessary (pure waste)
- Formula: (Type A activities / total activities) × 100
- If the process owner classifies an activity differently from these definitions, use their data, also write the DLI with
  the definition and ask for confirmation
- Type C activities are immediate candidates for elimination

### <a name="formula"></a>Composite DLI Formula

```
DLI = (Waste Score norm. × 0.30) + (Flow Ratio × 0.30) +
      (Complexity Score inv. norm. × 0.20) + (Value Alignment × 0.20)
```

Range: 0-100.

### <a name="interpretazione"></a>Interpretation Table

The thresholds steer, they do not decide. Always read the four dimensions, the frontier and the context. Near a threshold,
the direction is more important than the number. To choose the range, round the DLI to the nearest integer (0.5 rounds up):
30.4 is in the first range, 30.5 is in the second.

| DLI | Status | Typical action |
|---|---|---|
| 0-30 | **CRITICAL** — systemic waste, blocked flow | Urgent intervention. Sprint Kaizen on quick wins. |
| 31-55 | **STRUGGLING** — significant waste, partial flow | Complete assessment of the 9 muda. Remediation plan. |
| 56-75 | **IN PROGRESS** — visible improvements | Continuous Kaizen. Focus on FLOW and Value Alignment. |
| 76-100 | **EXCELLENT** — lean process | Maintenance and innovation. Best practices to share. |

**Output Step 4:**
```
STEP 4 — DLI SCORECARD
• Waste Score: [raw]/27 → normalized: [X]/100
• Flow Ratio: [X]%
• Complexity Score: [raw] (benchmark: [Y]) → normalized: [X]/100
• Value Alignment: [X]% ([N] type A activities out of [N] total)

COMPOSITE DLI: ([W]×0.30) + ([F]×0.30) + ([C]×0.20) + ([V]×0.20) = [TOTAL]/100
STATUS: [Critical/Struggling/In progress/Excellent]
PROPOSED ACTION: [from the table, adapted to the case — reason]
```

---

## <a name="step-5"></a>Step 5 — Intervention Plan

From the results of the Muda Assessment and of the DLI, identify the 3 wastes with the greatest impact.

For each intervention:
1. **Target muda**: which of the 9 muda you attack
2. **Concrete intervention**: what you do (in one sentence)
3. **Owner**: who is responsible
4. **Success metric**: how you measure that it worked
5. **Target sprint**: in which sprint you do it
6. **DLI dimension impacted**: which of the 4 dimensions improves
7. **Physical flow lever**: which of the three levers you move: bottleneck, WIP, variation (or none, if applicable)
8. **Done when**: completion criterion

"Slice the elephant" principle: if an intervention requires > 2 weeks, split it into sub-interventions of 2 weeks
each.

### Pareto (80-20 rule) — Choose the candidates

A few causes usually generate most of the effect. Use Pareto before the priority rule:

1. List the causes: muda, steps, types of request or case families.
2. Measure the effect of each one with one single unit: hours lost, requests, errors or cost.
3. Sort them from the largest to the smallest and add up the shares.
4. Take the few causes that reach about 80% of the effect. They are the candidate interventions.

Example: out of 100 requests, 50 come from an unclear form, 30 from expired access and 20 from twelve different causes. The
first two causes make 80%: start there.

- **80-20 is guidance**, not a fixed threshold.
- **Do not discard severe risks.** People, data, security and laws stay candidates even if the case is rare.
- **If all the causes have the same weight**, Pareto does not help: look for a common upstream cause.
- **If data is missing**, use a declared estimate and collect the measure in the first sprint.

Pareto says which causes to address. The priority rule below says in which order.

### Priority rule — Bottleneck → WIP → Variation

If you have more than one candidate intervention with the same impact on the DLI, start from this order. It derives from the Three Laws of Flow:

**1. FIRST — Attack the bottleneck.** It is the lever with the highest impact/effort ratio. If you optimize a
step that is NOT the bottleneck, the throughput of the process does not change. An intervention can eliminate the bottleneck,
widen it or move it where it has less weight. In these cases, it normally comes before the others.

**2. SECOND — Reduce the WIP.** By Little's Law, a lower WIP directly shortens the throughput time. Put
a cap (maximum limit) on how much can be "in progress" at the same time. Use a pull system instead of push: the
work enters when there is capacity. Limit the backlog and concurrent projects.

**3. THIRD — Reduce the variation.** Standardize the process. Create capacity buffers that absorb the peaks.
Eliminate the external interruptions. The effect is medium-term: the system becomes predictable and less sensitive
to utilization.

The interventions that do not move any of the three levers are valid, but they come later. Example: to eliminate a useless report
reduces the Overproduction muda and improves Value Alignment. **Normally the first intervention of the sprint moves one
of the three physical levers.** If flow visibility is missing, create it first (see "Jidoka-aware actions").

**The order is guidance.** Another intervention can come first, for example because of a risk for people, a customer in
difficulty or a team that needs a first result. Write the reason and when you return to the bottleneck.

### Prioritization matrix

Classify each candidate intervention on 2 axes:
- Impact on value: low / medium / high
- Intervention complexity: low / medium / high

Start from the high impact + low complexity quadrant (lean quick wins, that is, fast results). **If more than one
intervention is in the same quadrant**, choose the one that moves the highest physical lever in the order bottleneck →
WIP → variation.

### Matrix-aware actions

The priority rule bottleneck → WIP → variation is the first level of Step 5. The second level is the
concrete actions, which depend on the quadrant transition declared in Step 0B. Use this From → To map:

| Transition | Diagnosis | Concrete actions |
|---|---|---|
| **From Desert to any** | The Desert is the only position that nobody chooses deliberately. You must leave it. | Always: WIP cap, attack on the bottleneck, first standardization. Then specific actions according to the target. |
| **Toward Islands** (low-cost) | Legitimate choice when the customer accepts low flow in exchange for the price. The queue is part of the product. | Push on resource utilization, explicit acceptance of low flow, management of the queue as predictable capacity. Eliminate the residual indirect needs anyway. |
| **Toward Ocean** (lean flow) | Choice when the customer pays for speed. The move from Islands to Ocean is the hardest paradigm shift: it requires a temporary reduction of utilization. | Strict WIP cap, capacity buffer, attack on the bottleneck and on variation. Communicate explicitly that utilization will go down: it is normal, it is not a regression. |
| **Toward Perfect State** | Asymptote. Variation lowers the frontier and prevents you from fully reaching it. | Drastic reduction of the variation of demand (smoothing, that is, even distribution of arrivals; pull) and of processing (standardization, automation of the deterministic parts). Declare openly that it is a benchmark, not a destination. |
| **Hold** | Position reached, consistent with the strategy. | Maintenance Sprint Kaizen, monitoring of the flow physics metrics, codification as a best practice. Pay attention to the return to old habits under short-term pressure. |

**Compatibility check**: check if each intervention is consistent with the transition toward the target quadrant. If it is
not, change it, or write why it is necessary and for how long. Examples:
- Islands → Ocean transition + intervention "saturate the team further" = NOT CONSISTENT (makes the flow worse)
- Islands → Ocean transition + intervention "WIP cap" = CONSISTENT (frees flow)
- Desert → Islands transition + intervention "push utilization" = CONSISTENT (low-cost model)

### Declaration of the reachable frontier

Consider the variation found in the process (qualitative). Then declare explicitly the **reachable
frontier**, that is, the realistic ceiling of the DLI in the target quadrant. This is used to:
- Interpret the DLI correctly: read the number as a % of the frontier, not as a % of the theoretical ideal
- Calibrate management's expectations: the Perfect State is inaccessible until the variation goes down
- Steer the next sprint: if the sprint reduces the variation, the frontier rises

Example: "Reachable frontier with high variation: ~70/100. Current DLI 32 → 46% of the realistic frontier. Post-sprint
target DLI 56 → 80% of the realistic frontier."

### Jidoka-aware actions

The third level of Step 5 is Pillar 5 (Digital Jidoka): check that the interventions of the sprint are consistent with
it. Use three guidance points:

**Guidance 1 — Minimum flow visibility**: each sprint has a flow dashboard (not a status dashboard) that the
operational team can access. Check the dominant gap of Step 0E. If flow visual management is missing, normally **the first
action of the sprint is to introduce the flow dashboard**. It comes before the three interventions and does not count as one of them: it does
not take the place of a cause. You cannot accelerate the flow if you do not see it while it works.

A little is enough to start: three numbers updated by hand on a visible sheet (throughput time, WIP, throughput). If
you must build or buy a tool, that is an intervention and it counts as one of the three. If the
case is urgent, the intervention can start together with this minimum visibility.

**Guidance 2 — Anomaly detection with thresholds**: in each sprint, declare at least one active anomaly detection threshold
on the flow metrics (WIP, throughput time, throughput). Calibrate the thresholds on the baseline, not on the defaults of the tool.

**Guidance 3 — Built-in quality gates**: check the quality gates found in Step 0E. If they are only downstream, normally at least
one of the 3 interventions of the sprint moves one gate from "downstream" to "built-in". Example: pre-merge check instead of
final UAT.

### Source-aware actions

Cross the dominant source of inefficiency (Step 3) with the target muda. **The priority interventions attack the
source, not only the symptoms.**

| Dominant source | Priority structural action |
|---|---|
| Long throughput time | Reduce the overall throughput time: eliminate waiting, reduce unnecessary handoffs, do independent activities in parallel. |
| High WIP | Put an explicit cap on the WIP of each step. Use a pull system instead of push. Block new items until the current WIP goes down. |
| Many restarts/handoffs | Reduce the handoffs (merge redundant steps). Define a binding Definition of Done between the steps (what the internal customer *must* receive). Standardize the handover (template, runbook). |

### Actions on the warnings of Step 2

If a warning is raised, normally at least one of the three interventions acts on its cause. The order of the interventions does not
change.

| Warning raised | Action |
|---|---|
| **Method** | Compare the ways of working with the team. Choose the best method, write it as a standard and transfer it to everyone. With internal lock-in, make at least a second person autonomous. |
| **Root cause** | Classify the requests by origin. Involve the owner of the upstream process. Choose the causes with Pareto. |

### Final choice criterion

One single intervention can satisfy more than one criterion: you do not need three interventions for three guidance points. Use the criteria in
this order: see, choose, order, compare, reason (DLF Sec. 11.7).

Between two similar interventions, prefer the one that satisfies more conditions:
- it attacks the dominant source;
- it moves a physical lever (bottleneck/WIP/variation);
- it is consistent with the transition on the matrix;
- it eliminates a muda with indirect need "Yes" (double dividend).

Before you close the plan, ask: "What do we know about this case that the criteria do not say?". If the answer changes
the order or the choice, write it in the output.

**Output Step 5:**
```
STEP 5 — INTERVENTION PLAN (matrix-aware, Jidoka-aware and source-aware)

PARETO: [causes chosen] = [X]% of the total effect — unit: [hours / requests / errors / cost] — [measure / estimate]

INTERVENTION 1 (the first to do):
• Target muda: [muda]
• Source attacked: [Long TT / WIP / Restarts]
• Intervention: [what]
• Owner: [who]
• Success metric: [how you measure]
• Target sprint: [sprint #N]
• DLI dimension impacted: [which]
• Physical flow lever: [bottleneck / WIP / variation / none]
• Matrix-aware action (transition [X]→[Y]): [consistent action type]
• Jidoka component: [flow dashboard introduced / threshold activated / quality gate moved to built-in]
• Done when: [criterion]

INTERVENTION 2: [...same fields...]
INTERVENTION 3: [...same fields...]

CHOSEN ORDER: the first intervention [creates flow visibility, if missing / moves bottleneck, WIP or variation / other].
NUANCES OF THE CASE: [what the criteria do not say — who says it — how it changes the choice].
CHOICE THAT DIFFERS FROM GUIDANCE: [none / fact, reason, accepted risk and by whom, review signal or date].
ASSUMPTIONS TO VERIFY: [number, range, does the choice change?, how and when it is measured].
DOMINANT SOURCE ATTACKED: [which source, by which interventions].
WARNINGS ATTACKED: [Method / Root cause / none raised — by which interventions].
JIDOKA CONSISTENCY: flow dashboard active? Thresholds active? Built-in quality gates active? [yes/partial/no]
MATRIX CONSISTENCY: are the interventions consistent with the [X]→[Y] transition? [yes / no: which one and why].

REACHABLE FRONTIER:
• Current variation: [stable/variable/highly variable]
• Current frontier: ~[X]/100 in the target quadrant [Y]
• Current DLI [Z] = [Z/X*100]% of the realistic frontier
• Expected post-sprint frontier: ~[X']/100 (if the sprint reduces the variation)
• Post-sprint target DLI [Z'] = [Z'/X'*100]% of the post-sprint frontier
```

**Practical examples:**

- *Quick win on the bottleneck*: the bottleneck is "manual approval by the compliance manager". Intervention: delegate
  the approval of the requests below the threshold. High leverage, low complexity → first intervention of the sprint.
  **Matrix consistency**: consistent with the Islands/Desert → Ocean transition.

- *Quick win on the WIP*: the team has 30 tickets open at the same time. Intervention: cap at 15 active tickets, the others
  go into an explicit queue. High leverage, low complexity → second intervention. **Matrix consistency**: consistent with the
  transition toward Ocean (it reduces utilization).

- *Medium intervention on the variation*: the arrivals are concentrated on Monday morning. Intervention: distribute the
  requests with appointments. Medium leverage, medium complexity → plan it in a later sprint. **Matrix
  consistency**: it RAISES the reachable frontier. It is relevant for any transition toward higher quadrants.

---

## <a name="step-6"></a>Step 6 — Re-assessment

At the end of each Sprint Kaizen (2 weeks):
1. Recalculate the DLI with the same criteria as the baseline
2. Compare: DLI pre vs DLI post
3. For each dimension, document the delta. Also compare each case family: if you remove the fast cases, the average time
   increases even when the process improves
4. Document the delta on the physical flow levers. Was the bottleneck eliminated, widened, moved? Did the WIP
   go down? Did the qualitative variation improve?
5. Document the movement on the Efficiency Matrix:
   - Did the quadrant change? Did you get closer to the target?
   - Did the movement vector shift?
   - Did the reachable frontier rise (if the variation went down)?
   - Did the DLI read as a % of the frontier improve?
6. Document the delta on the indirect needs generated: did the "chase work" go down? Estimate, in a qualitative or
   quantitative way, the team time allocated to status updates, escalations and dashboards
7. Document the lessons learned (what you learned): what worked, what did not
8. Decide the next sprint

**Output Step 6:**
```
STEP 6 — RE-ASSESSMENT — Sprint #[N]

DLI PRE: [X] → DLI POST: [Y] → DELTA: [+/-Z]

DLI DIMENSION DETAILS:
• Waste Score: [pre] → [post] (Δ [+/-])
• Flow Ratio: [pre] → [post] (Δ [+/-])
• Complexity Score: [pre] → [post] (Δ [+/-])
• Value Alignment: [pre] → [post] (Δ [+/-])

PHYSICAL FLOW LEVERS:
• Bottleneck: was [step X] → now is [step Y / eliminated / moved]
• WIP: was [value] → now is [value] (Δ [+/-])
• Variation: was [stable/variable/highly variable] → now is [...]

EFFICIENCY MATRIX:
• Quadrant pre: [...]
• Quadrant post: [...]
• Movement vector: [from → to]
• Reachable frontier pre: ~[X]
• Reachable frontier post: ~[Y] (if the variation went down, the frontier rose)
• Interpreted DLI pre: [Z]% of the frontier pre
• Interpreted DLI post: [Z']% of the frontier post

INDIRECT NEEDS:
• Chase work pre: [%]
• Chase work post: [%]
• Delta: [+/-]

LESSONS LEARNED:
• What worked: [...]
• What did not work: [...]
• What we change: [...]
• What the metrics do not say: [...]
• Assumptions verified: [assumption → measure → does the choice change?]
• Choices that differ from guidance: [review signal triggered? yes/no → action]
```
