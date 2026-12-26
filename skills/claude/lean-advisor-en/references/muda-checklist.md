---
asset: muda-checklist
version: 2.4
compatible-with: DLF v2.5
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# Muda Checklist — The 9 Digital Muda (v2.4)

Operating guide for the assessment of the 9 Digital Muda of the DLF (muda: waste). For each muda you find: definition,
diagnostic questions, signals, 0-3 scoring, quantitative metrics, **associated indirect need**, **typical source of
inefficiency**.

**What changes in v2.4**: text rewritten with the DLF language rules. Corrected the order of Motion and
Transport in the muda → source mapping. Scores, questions and metrics do not change. The version history is in the
[CHANGELOG](https://github.com/AleWayfarer/digital-lean-framework/blob/main/CHANGELOG.md).

The **typical source of inefficiency** (DLF Sec. 8.1) tells you which cause the muda usually comes from: long throughput time
(the total time to go through the process), high WIP (Work in Progress, the work under way) or many restarts. After the
scores, identify the source that generates the most severe muda. Direct the interventions there. The associations are typical, not
automatic: verify them with the evidence of the case.

**Summary mapping muda → source:**

| Muda | Typical source of inefficiency |
|---|---|
| 1. Overprocessing | High WIP (too many activities managed together) |
| 2. Waiting | Long throughput time |
| 3. Overproduction | Many restarts (and/or absence of pull) |
| 4. Defects | Many restarts (loss of context at each handoff) |
| 5. Motion | Many restarts (continuous change of tool and context) |
| 6. Inventory | Long throughput time + high WIP |
| 7. Transport | Many restarts (structural handoff) |
| 8. Unused Talent | High WIP (with the overload, people cannot apply their skills) |
| 9. Perfection Trap | High WIP (too many iterations open together) |

When the effect is equal, prefer the muda with **indirect need YES**. The final order of the interventions is decided in Step 5
of the DLI Assessment. If you eliminate one of these muda, you also eliminate the chase
work that it generates: this is the double dividend.

**Link to the framework**: this checklist operates within the context of the **5 Pillars** of DLF v2.5:
- Law Zero
- Internal chain
- Three Laws + Matrix
- Direct/indirect needs + Three sources of inefficiency
- Flow visibility (Jidoka)

If you start from the checklist and do not know the framework, read Sections 5-9 of the DLF first. You identify the muda with more
precision when you know three things:
- where the bottleneck of the process is;
- which chase work the muda generate;
- which source of inefficiency they come from.

**How to use this checklist:**
Proceed one muda at a time, in order. For each one:
1. Read the definition (it is for you: you do not need to repeat all of it to the user)
2. Ask the diagnostic questions (2-3 at a time, not all together)
3. Listen to the answers and look for the signals
4. Ask for the 0-3 score OR suggest it based on the evidence
5. If the score is > 0, ask: "What concrete evidence supports it?"
6. If the quantitative metric is available, collect it

**Scoring:**
- 0 = Absent: no evidence of this waste
- 1 = Minor: present but marginal, limited impact
- 2 = Moderate: present and visible, significant impact
- 3 = Severe: systemic, heavy impact on flow and value

The score summarizes, it does not explain. Next to the number, always write evidence and context. If you are between two scores, write
both and the data that separates them. For the calculation, use the one that the evidence supports better.

---

## Muda 1 — OVERPROCESSING

**Definition**: tools and processes more complex than necessary. Oversized architectures. Reports with 50 KPIs (Key
Performance Indicators) when 5 are needed.

**Diagnostic questions:**
- "How many steps does the process have? How many of these directly produce value
  for the final customer/user?"
- "Are there tools or features that the team uses at 20% of their capability?"
- "Is there process documentation that nobody reads or follows?"
- "Is there anything in the process that exists only because 'we have always done it this way'?"
- "If you had to explain the process to a new team member, how many minutes would you need?"

**Typical signals:**
- Tools that nobody can use at 100%
- Processes that need a manual to be followed
- Reports with dozens of KPIs, of which people look at 3
- Steps that exist "to be safe" without a real risk to mitigate

**Quantitative metric**: number of steps in the process vs. steps with direct value.
Formula: value steps / total steps. If < 50%, it is a signal of overprocessing: check how many
steps are necessary by law or for control.

**Associated indirect need**: **Yes.** Complex tools and redundant processes generate requests for clarification,
continuous training on use and process documentation. The documentation, in turn, requires maintenance. The
primary muda generates chase work (knowledge management, support, training). With a simple process, this
work would not exist.

---

## Muda 2 — WAITING

**Definition**: idle time between decision and action. Multiple approvals.
Organizational silos. Unmanaged dependencies.

**Diagnostic questions:**
- "When [flow unit] enters the process, how much time passes before
  someone actually works on it?"
- "How many approval levels are there? Which are really necessary?"
- "Do you sometimes have to chase someone to move the process forward? How often?"
- "Are there moments when the work stops because it waits for another function/team?"

**Typical signals:**
- Throughput time >> processing time (time spent working on the unit)
- Recurring reminder emails
- "I am waiting for them to reply..."
- Work queues that grow

**Quantitative metric**: % of throughput time spent waiting vs. in processing. Formula: waiting time / throughput
time × 100. If > 70%, waiting is usually the main problem.

**Associated indirect need**: **Yes. It is the main generator of indirect needs.** Waiting activates all the
typical types of "chase work": reminders, status update requests, tracking dashboards, escalations, backlog
review meetings. If you eliminate Waiting, you directly eliminate the whole "status service". This service often
costs the team more time than the primary muda. The double dividend is at its maximum.

---

## Muda 3 — OVERPRODUCTION

**Definition**: output that nobody uses. Automatic reports, dashboards with 0 views,
meetings that produce nothing, documentation that nobody reads.

**Diagnostic questions:**
- "Are there reports or dashboards that are generated automatically? Who looks at them?"
- "How many recurring meetings are there? How many have an agenda and produce decisions?"
- "Is there documentation that is produced for the process but never consulted?"
- "If you stopped generating [output X] tomorrow, who would notice?"

**Typical signals:**
- Automatic reports in an archive without readers
- Dashboards with 0 views in the last 4 weeks
- Recurring meetings without an agenda and without decisions
- Documentation produced "because the process requires it"

**Quantitative metric**: % of reports/dashboards with zero views in 30 days.
For meetings: % of meetings without documented decisions in the last month.

**Associated indirect need**: **Indirectly.** Overproduction does not generate direct "chase work" on the
external customer: it is a waste that the process produces by itself. But it has a secondary effect: people systematically
ignore the outputs produced in excess. This leads to requests such as "we need a simpler report".
Or: "nobody looks at this dashboard, can we have a useful one?". With less and better production
from the start, this repair work would be smaller.

---

## Muda 4 — DEFECTS

**Definition**: rework (work done again) caused by badly designed processes. Repetitive errors. Security incidents
caused by wrong configurations. Training without impact.

**Diagnostic questions:**
- "How many times do you have to redo work that was already done? How frequently?"
- "Are there errors that repeat cyclically (every week/month)?"
- "What is the rework rate in the process? (reopened tasks, bugs that return, recurring incidents)"
- "Has the training of the last year produced a visible change in behaviors?"

**Typical signals:**
- "We already fixed it last week" (and it returns)
- Same errors, same root causes
- Recurring incidents with the same category
- Training delivered without behavioral follow-up

**Quantitative metric**: rework rate = % of tasks reopened within 7 days.
For cybersecurity: % of incidents with a recurring root cause.
For training: % of participants who apply it after 30 days (if measurable).

**Associated indirect need**: **Yes.** Each defect generates communication work around the correction:
status requests about the repair, apologies to the customer, post-mortems, follow-ups, reliability
reports to management. This work is less visible than the primary muda (the rework), but overall it is
significant. It costs the most when the defects are recurring: the chase work becomes a permanent
routine.

---

## Muda 5 — MOTION (Unnecessary movement)

**Definition**: context switching (continuous change of context). Unnecessary meetings. Organizational complexity. Time
spent looking for information instead of using it.

**Diagnostic questions:**
- "How many different tools does the team use daily? More than 5?"
- "What percentage of the time is in meetings vs. in productive work?"
- "How much time is lost looking for information (files, data, the right people)?"
- "How many times a day does the team have to change context between different activities?"

**Typical signals:**
- More than 5 tools open at the same time
- More than 30% of the time in meetings
- Recurring "I do not know where to find..."
- Continuous context switching between projects/tools/priorities

**Quantitative metric**: hours/week in meetings vs. hours in productive work.
Secondary: number of active tools per user/day.

**Associated indirect need**: **Typically no.** Motion is a waste internal to the team that lives the process. The
external customer does not perceive it directly, so it does not generate external "chase" requests. But pay attention
to the secondary effect: **team burnout**. Burnout generates turnover, repeated onboarding and loss of
knowledge. It is an indirect cost that becomes visible in the medium term, not immediate "chase work".

---

## Muda 6 — INVENTORY (Stock)

**Definition**: unused software licenses. Accumulated tech debt (technical debt). Endless backlogs. Zombie
projects.

**Diagnostic questions:**
- "How many software licenses are active? How many are actually used?"
- "How is the backlog? Are there items older than 6 months that do not move?"
- "Are there projects that have been 'in progress' for months without visible progress?"
- "How much tech debt is there? Is it ever addressed or only accumulated?"

**Typical signals:**
- Licenses paid for and not activated/used
- Backlog > 6 months without cleanup
- Zombie projects: no progress for months but not canceled
- Tech debt that grows without a payback plan

**Quantitative metric**: % of software licenses active vs. paid for.
Secondary: average age of the backlog (in days). Number of projects without
documented progress in the last 90 days.

**Associated indirect need**: **Indirectly.** The swollen backlog generates recurring requests from people who have
items in the queue: "what is the status of my request X?", "is this feature still in the pipeline?", "is my project
abandoned?". The older and less readable the backlog is, the more time it takes to find the answers. Unused
licenses do not generate direct chase work. But they cost money and take administrative attention (audits, renewals,
value assessment).

---

## Muda 7 — TRANSPORT (Unnecessary transport)

**Definition**: unnecessary handoffs. Duplication of information
between systems. Data copied manually.

**Diagnostic questions:**
- "How many handoffs are there in the end-to-end process?"
- "Does the same information exist in several systems? How many?"
- "Is there manual copy-paste of data between systems?"
- "How many people/teams touch [flow unit] from start to end?"

**Typical signals:**
- Copy-paste between systems (the classic "Excel export → import into the other tool")
- More than 3 handoffs per end-to-end process
- Same information in 4 different places
- Email as a data transport system

**Quantitative metric**: number of handoffs per end-to-end process.
Secondary: number of systems in which the same information is duplicated.

**Associated indirect need**: **Yes.** Each handoff creates a point where a status request can start: "I
passed the request to X, what is its status?". Data duplications between systems generate reconciliation requests
("so which data is correct?"). With N handoffs in sequence, the flow unit can receive N×K status
requests while it goes through the process. K is the frequency with which the person who handed it over wants to know its status. If
you reduce the handoffs, you reduce this work in proportion.

---

## Muda 8 — UNUSED TALENT

**Definition**: senior people on repetitive operational work. Skills locked
in silos. Ideas that die because "it is not in my scope." Teams that execute
without understanding why.

**Note**: this is the classic 8th muda of the Western lean school, adapted here to the digital context. AI risks
amplifying it. If you do not free people for high-level thinking, automation produces waste faster.

**Diagnostic questions:**
- "How much time do the senior people of the team spend on operational vs. strategic tasks?"
- "Are there skills in the team that are not used because 'it is not their role'?"
- "Does the team know WHY it does what it does, or does it execute without context?"
- "When someone has an improvement idea, is there a channel to propose it?
  Does anyone listen to it?"

**Typical signals:**
- Senior people on junior tasks
- "It is not my responsibility" as a usual answer
- Nobody asks "why do we do it?"
- Ideas that find no space because they are outside the formal scope
- Automation of tasks that could free time for strategic thinking, but only moved people to other
  operational tasks
- People who do repetitive tasks by hand to consume fewer tokens: AI costs too much because of the way it was adopted
- Only one expert who can do the work, without a written standard

**Quantitative metric**: % of senior time on operational vs. strategic tasks.
Secondary: number of improvement ideas proposed by the team in the last 90 days.

**Associated indirect need**: **Typically no.** It is an internal organizational muda. The "damage" is in the person or
in the talent that is not valued, not in a flow that generates external chase requests. But the side effects
are significant in the medium term: disengagement (loss of involvement), loss of talent (turnover),
decline of the organizational culture, departure of the most capable people to more stimulating contexts. It is not chase
work, but it is a strategic cost.

---

## Muda 9 — PERFECTION TRAP

**Definition**: looking for the perfect product instead of the MVP (Minimum Viable Product, the smallest usable
product). Features that are always missing. Infinite iterations without real users. Sunk cost fallacy: continuing only
because you have already invested.

**Note**: this is an ORIGINAL muda of the DLF. It comes from an observation: in digital work, the feedback cycle is not physical
as it is in manufacturing. You can iterate forever without ever touching reality.

**Diagnostic questions:**
- "Is there any project or initiative that has been 'almost ready' for more than 3 months?"
- "How many releases have there been in the last 90 days?"
- "How much time passes from the first commit/draft to the first real user?"
- "Are there specifications or requirements that change continuously and never reach 'done'?"
- "Has anyone ever said 'only this feature is missing'... more than once?"

**Typical signals:**
- "Only this feature is missing" (recurring)
- Projects > 6 months without a real user
- Specifications that change continuously
- Sunk cost: "We have invested too much to give up"
- Perfection as an excuse not to release

**Quantitative metric**: number of releases in the last 90 days.
Secondary: average time from the first commit/draft to the first real user.
If the ratio releases/90 days is < 1 and the time-to-user is > 90 days,
the Perfection Trap is probable.

**Associated indirect need**: **Yes.** Slow or absent releases generate a continuous flow of requests: "when
does X arrive?", "are you still on time?", "will we make the deadline?". They also generate endless status reviews,
"date alignment" meetings and delay communications. The primary muda (perfectionism that does not release)
therefore generates a powerful secondary muda: the communication of the delays. This work grows with the accumulated
delay.

---

## Final Output — Muda Assessment Report

```
📊 MUDA ASSESSMENT REPORT
Process: [name]
Date: [date]

| # | Muda | Score (0-3) | Evidence | Quantitative metric | Indirect need |
|---|---|---|---|---|---|
| 1 | Overprocessing | [X] | [evidence] | [value steps / total = X%] | Yes |
| 2 | Waiting | [X] | [evidence] | [% of time waiting = X%] | Yes (main) |
| 3 | Overproduction | [X] | [evidence] | [% of reports with 0 views = X%] | Indirectly |
| 4 | Defects | [X] | [evidence] | [rework rate = X%] | Yes |
| 5 | Motion | [X] | [evidence] | [% of time in meetings = X%] | No |
| 6 | Inventory | [X] | [evidence] | [% of unused licenses = X%] | Indirectly |
| 7 | Transport | [X] | [evidence] | [N end-to-end handoffs] | Yes |
| 8 | Unused Talent | [X] | [evidence] | [% of senior time on operational tasks = X%] | No |
| 9 | Perfection Trap | [X] | [evidence] | [releases/90 days = N] | Yes |

TOTAL WASTE SCORE: [sum]/27

TOP 3 MUDA BY IMPACT:
1. [Muda X] (score [N]) — impact on: [which DLI dimension] — indirect need: [yes/no]
2. [Muda Y] (score [N]) — impact on: [which DLI dimension] — indirect need: [yes/no]
3. [Muda Z] (score [N]) — impact on: [which DLI dimension] — indirect need: [yes/no]

NUANCES OF THE CASE: [what the scores do not say — how it changes the choice]

READING NOTE:
When the effect is equal, prefer the muda with indirect need "Yes".
The final order of the interventions is decided in Step 5.
If you eliminate them, you also eliminate the chase work (status updates,
escalations, tracking dashboards, etc.). This is the double dividend.
```

After the Muda Assessment, continue with Step 4 (DLI Calculation) of the
[DLI Assessment](dli-assessment.md).
