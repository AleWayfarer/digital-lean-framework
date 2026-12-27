---
asset: sprint-kaizen
version: 2.3
compatible-with: DLF v2.5
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# Sprint Kaizen — Operating Guide and Templates (v2.3)

Improvement is not a project: it is a habit.
The DLF structures Kaizen (continuous improvement) in 2-week sprints with defined rituals.

**What changes in v2.3**: text rewritten with the DLF language rules. Rituals and metrics do not change. The
planning also declares the physical lever and the matrix movement. The retrospective includes the Lean Test. They were already in the DLF and
in the Operating Guide. The version history is in the [CHANGELOG](https://github.com/AleWayfarer/digital-lean-framework/blob/main/CHANGELOG.md).

---

## Contents

1. [Principles of the Sprint Kaizen](#principi)
2. [Sprint Structure](#struttura)
3. [Template: Sprint Planning](#planning)
4. [Template: Monday Stand-up](#standup)
5. [Template: Sprint Review + Retrospective](#review)
6. [How to link the sprint to the DLI](#collegamento-dli)
7. [Operating rules](#regole)

---

## <a name="principi"></a>Principles of the Sprint Kaizen

1. **Slice the elephant**: no intervention must be larger than what a team can complete in 2
   weeks. If it is larger, split it.
2. **Measure before you start**: define the success metrics BEFORE the sprint, not after. Otherwise
   success becomes subjective.
3. **Single owner**: each intervention has an owner, that is, one responsible person (a person, not a team). The team supports,
   the owner answers for the result.
4. **Explicit link to DLI, levers and matrix**: in each sprint, declare which dimension of the DLI (Digital Lean
   Index) you impact and how. Declare the physical lever that you move: bottleneck, WIP or variation. If you do not
   move any, write the reason. Declare the expected movement on the Efficiency Matrix, even if it is "hold".
5. **Rhythm, not heroism**: the strength of Kaizen is the cadence, not the single brilliant sprint. 26 sprints/year beat 2
   projects of 6 months.
6. **Sprint without flow visibility = blind JIT** (JIT: Just in Time). In each sprint, declare where
   the flow dashboard is: throughput time (the total time to go through the process), WIP (Work in Progress, the work
   under way), throughput. Also declare at least one anomaly detection threshold. If
   you change the flow and do not know where to look at it, the sprint is lean theater. To start, three numbers updated by
   hand are enough. If the case is urgent, the intervention starts together with this minimum visibility.
7. **The retrospective produces a standard**: improvement spreads only if it becomes an updated standard. If
   the retrospective does not update a runbook, a template or a checklist, the improvement stays personal (evolutionary
   capacity, DLF v2.5 Sec. 10.5.2).
8. **The rules are guidance**: if the case requires another order or another choice, write the fact, the reason, the accepted
   risk and the review signal (DLF v2.5 Sec. 3.3).

---

## <a name="struttura"></a>Sprint Structure (2 weeks)

| Day | Ritual | Duration | Who |
|---|---|---|---|
| Day 1 | Sprint Planning | 1h | Team + process owner |
| Every Monday | Monday Stand-up | 15 min | Team |
| Day 10 | Sprint Review + Retrospective | 1h | Team + stakeholders |

---

## <a name="planning"></a>Template: Sprint Planning (1h)

### Guide the planning and collect this information:

**1. Sprint goal (one sentence)**
- Question: "What do you want to achieve in these 2 weeks? Say it in one sentence."
- If the sentence is vague ("improve the process"), ask: "Improve what, exactly? Which muda do you attack? Which
  metric do you move?"

**2. Concrete interventions (1-3 max)**
- First choose with the Pareto: "Which few causes generate about 80% of the effect?" (method: DLI Assessment, Step 5)
- If the process is in AI adoption in debt, at least one intervention reduces the debt.

For each intervention:
- What you do (operational description)
- Who is the owner
- Done when (completion criterion)
- If the intervention is > 2 weeks, ask: "Too large. How do we split it?"

**3. Success metrics**
- Question: "How will you know that it worked? Which number changes?"
- Each metric must have: baseline (current value) and target (expected value)
- If the metric is not measurable, ask: "If you cannot measure it, how do you know that it improved?"

**4. DLI link**
- Question: "Which dimension of the DLI do you impact with this sprint?"
  (Waste Score, Flow Ratio, Complexity Score, Value Alignment)
- Current DLI → expected target DLI
- Question: "Which physical lever do you move: bottleneck, WIP, variation or none? If none, why?"
- Question: "Which movement do you expect on the Efficiency Matrix?"

**5. Digital Jidoka declaration — Pillar 5**
- "Where is the flow dashboard for this sprint? (Link, dashboard, physical board)"
- "Which anomaly detection threshold is active? On which metric (WIP, throughput time, throughput)?"
- "If none of the interventions moves a quality gate (quality check) from 'downstream' to 'built-in', why?"
- If there is no flow dashboard, normally the first action of the sprint is to introduce it. It comes before the three
  interventions and does not count as one of them. If the case is urgent, the
  minimum visibility is enough (principle 6). *Sprint without flow visibility = blind JIT.*

### Sprint Planning Output:

```
🏃 SPRINT KAIZEN #[N] — [Start date] → [End date]
Process: [name]

GOAL:
[one sentence]

INTERVENTIONS:
1. [What] — Owner: [who] — Done when: [criterion]
2. [What] — Owner: [who] — Done when: [criterion]
3. [What] — Owner: [who] — Done when: [criterion]

METRICS:
• [Metric 1]: baseline [X] → target [Y]
• [Metric 2]: baseline [X] → target [Y]

DLI LINK:
• Dimension impacted: [which]
• Current DLI: [X] → target DLI: [Y]
• Physical lever: [bottleneck / WIP / variation / none: reason]
• Matrix movement: [from → to / hold]

JIDOKA:
• Flow dashboard: [link/place]
• Active thresholds: [metric → threshold]
• Quality gate moved to built-in (if applicable): [which]

ASSUMPTIONS AND NUANCES:
• [uncertain data → range → how to check it in this sprint]
• [what we know about this case that the criteria do not say]

SCHEDULED RITUALS:
• Stand-up: every Monday [time], 15 min
• Review + Retro: [date], [time], 1h
```

---

## <a name="standup"></a>Template: Monday Stand-up (15 min)

### Structure (3 questions per person + 2 team checks):

**1. What was done since the last stand-up?**
- Report facts, not intentions. "I did X", not "I am working on X".

**2. What will we do this week?**
- State concrete actions with deadlines within the week.

**3. Blockers and dependencies?**
- What stops you? Who/what do you need?
- If a blocker lasts > 3 days, start the escalation immediately.

**4. Quick metrics update**
- Where are we compared with the target? On track / off track / blocked.

**5. Flow check — Pillar 5**
- "What does the flow dashboard say this week?" (current throughput time, current WIP, current throughput vs
  baseline)
- "Did any anomaly detection thresholds fire? Which ones? What did they trigger?"
- If the dashboard shows a deviation but nobody started an action, the Jidoka device is only theoretical.
  Discuss it in the stand-up.

### Stand-up Output:

```
📌 STAND-UP — Monday [date]
Sprint #[N] — Week [1/2]

PROGRESS:
• [Intervention 1]: [status] — [detail]
• [Intervention 2]: [status] — [detail]

BLOCKERS:
• [Blocker, if present] — Action: [who does what by when]

METRICS:
• [Metric 1]: current [X] vs target [Y] → [on track / off track]

FOCUS OF THE WEEK:
• [Action 1 with deadline]
• [Action 2 with deadline]
```

---

## <a name="review"></a>Template: Sprint Review + Retrospective (1h)

### Part 1 — Sprint Review (30 min): results vs goals

**1. Goal reached?**
- Yes / Partially / No
- Answer with data, not with impressions.

**2. Metrics: baseline → result**
- For each metric: starting value → current value → target → delta
- If the metric is off track: why? Look for the root cause, not for excuses.

**3. Updated DLI**
- Recalculate the impacted dimensions
- Pre-sprint DLI → post-sprint DLI → delta

### Part 2 — Retrospective (30 min): learning

**First of all:** what happened in this sprint that the metrics do not say?

**4 questions:**
1. **What worked?** (to repeat)
2. **What did not work?** (to change)
3. **What did we learn?** (insight)
4. **What do we change in the next sprint?** (concrete action)

**5th question — Standardization**
5. **What from this sprint becomes the new standard?** Which runbook, template, checklist, definition of done or playbook
   must be updated? *Without standardization, improvement is personal and does not spread. Evolutionary capacity (DLF
   v2.5 Sec. 10.5.2).*

**6th question — Lean Test** (DLF v2.5 Sec. 3.6)
6. Before closing, the practitioner asks the process owner three questions:
   - **Orphan tool**: for each tool used, can you say which principle it serves and which value it gives to the customer?
   - **Cosmetic method**: in the last 3 sprints, has a flow metric moved? With fewer than 3 sprints: "too early".
   - **Strategy adrift**: in the last 3 sprints, has a customer had a better experience?

Three yes: continue. One no: correct it immediately. Two no: stop and reflect before the next sprint. Three no: go back to Law
Zero. The number is a signal: look for the reason before you choose what to do.

### Review + Retro Output:

```
📋 SPRINT REVIEW + RETRO — Sprint #[N]
Date: [date]

GOAL: [reached / partially / not reached]

RESULTS:
• [Intervention 1]: [completed / partial / not completed] — [detail]
• [Intervention 2]: [completed / partial / not completed] — [detail]

METRICS:
• [Metric 1]: baseline [X] → result [Y] → target [Z] — [Δ]
• [Metric 2]: baseline [X] → result [Y] → target [Z] — [Δ]

DLI:
• Pre-sprint: [X] → Post-sprint: [Y] → Delta: [+/- Z]
• Dimensions moved: [which]

JIDOKA:
• Flow dashboard read regularly? [yes/no — frequency]
• Thresholds fired during the sprint: [which — what they triggered]

RETROSPECTIVE:
🔎 What the metrics do not say: [...]
✅ What worked: [...]
❌ What did not work: [...]
💡 What we learned: [...]
🔄 What we change: [...]

STANDARDIZATION:
📒 New/updated standard: [runbook / template / checklist / DoD / playbook]
📒 Owner of the new standard: [who maintains it]
📒 Communication of the new standard: [who must be informed, how]

LEAN TEST: [yes/no/too early for each question — reason — what we fix]

▶️ NEXT SPRINT:
• Proposed goal: [...]
• Target muda: [...]
```

---

## <a name="collegamento-dli"></a>How to link the sprint to the DLI

In each sprint, answer these questions explicitly:

| Question | Why |
|---|---|
| Which muda do you attack? | To know where to measure the improvement |
| Which DLI dimension do you impact? | To link the sprint to the baseline |
| Which metric do you move? | To measure success with data |
| By how much? | To have a concrete target |

Mapping muda → DLI dimension:

| Muda | Mainly impacts |
|---|---|
| Overprocessing | Complexity Score, Waste Score |
| Waiting | Flow Ratio, Waste Score |
| Overproduction | Waste Score, Value Alignment |
| Defects | Waste Score, Flow Ratio |
| Motion | Complexity Score, Waste Score |
| Inventory | Waste Score, Complexity Score |
| Transport | Complexity Score, Flow Ratio |
| Unused Talent | Value Alignment, Waste Score |
| Perfection Trap | Flow Ratio, Value Alignment |

---

## <a name="regole"></a>Operating Rules

1. **Max 3 interventions per sprint**: if you add more, you do not complete any.
2. **Each intervention has ONE owner**: not "the team". One person.
3. **If you cannot measure it yet, declare it**: use an estimate with a range or an observable fact. The first action
   of the intervention is to collect the measurement.
4. **Stand-up = 15 minutes MAX**: if you need more, there is a scope problem.
5. **Review with stakeholders**: not only the team. The people who receive the value of the process must see the results.
6. **The retro produces at least 1 change**: otherwise it is an empty ritual.
7. **Consecutive sprints**: plan the next sprint at the end of the previous one. Do not leave gaps between
   sprints: Kaizen is continuous.
8. **Document the deltas**: the value of the Sprint Kaizen is visible over time, not in the single sprint. Record the DLI
   of each sprint.
