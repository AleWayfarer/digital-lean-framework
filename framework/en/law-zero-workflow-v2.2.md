---
asset: law-zero-workflow
version: 2.2
compatible-with: DLF v2.5
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# Law Zero — 3-Path Operational Workflow

> *Never start from technology to shape the process.
> Start from the process to choose the technology.*

Law Zero is the fundamental law of the DLF. It comes before everything else. If you violate it, you make every other
principle useless.

The original sin has two faces:
1. To start from technology to shape the process
2. To transform a process digitally without first rethinking it

---

## Contents

1. [Decision Tree — Which path?](#decision-tree)
2. [Path A — You have not digitized yet](#percorso-a)
3. [Path B — You have already digitized (Remediation)](#percorso-b)
4. [Path C — Human and organizational processes](#percorso-c)
5. [Output: Decision Record](#output)
6. [Red Flags — Signals of a Law Zero violation](#red-flag)

---

## <a name="decision-tree"></a>Decision Tree — Which path?

Ask the user this first question:
> "Is the process that you want to address already digitized or not yet digitized? Or is it a mainly
> human/organizational process?"

### Classification:

| Answer | Path | Description |
|---|---|---|
| "It is not digitized yet" | **Path A** | The process exists but has no significant digital components. You are about to choose if and how to digitize. |
| "Yes, it is already digitized" | **Path B** | The process already runs on digital systems, but it does not work as it should, or it has generated complexity. |
| "It is a human / organizational process" | **Path C** | The process is about leadership, training, decision-making, culture, organization. The "technology" is a framework, a methodology, an assessment tool. |
| "A mix" | **Follow-up question** | "Which part gives you the most problems? Let's start there." Then classify that part. |

The path is a starting point, not a rail. If the work shows that you need a different path, change or combine the
paths and write the reason in the Decision Record.

---

## <a name="percorso-a"></a>Path A — You have not digitized yet

### Step A1 — UNDERSTAND

**Goal**: understand the real problem and the existing process.

Operational questions:
- "Which problem do you want to solve with digitization?"
- "How does the process work today? Describe it step by step."
- "Who lives this process every day? Have you talked with them?"
- "What does not work? Where do people lose time, make errors, get frustrated?"

**Red flag**: if the user starts to talk about tools or platforms, stop them.
> "Wait: we are at Step 1. We do not talk about technology yet.
> We talk about the process. What does not work TODAY, regardless of the tools?"

**Output**: description of the problem and of the as-is process (as it is today).

### Step A2 — OPTIMIZE

**Goal**: optimize the process regardless of technology.

Operational questions:
- "Of the steps that you described, which ones produce value for the customer/end user?"
- "Which steps are waits, approvals or handoffs that you could eliminate?"
- "If you had to cut 30% of the steps, which ones would you remove?"
- "What is the ideal process, that is, the simplest possible one that still produces the result?"

If the process is complex, activate Mode 2 (Muda Scan, the analysis of the muda, that is, of the waste).

**Output**: optimized process (to-be, that is, as it will be, simplified).

### Step A3 — CHOOSE

**Goal**: choose the technology that serves the optimized process.

Operational questions:
- "Now that the process is simplified, which steps would benefit from digital support?"
- "For each one: what must the tool do? (minimum functional requirements)"
- "Are there constraints? (budget, integration with existing systems, team skills)"
- "Are you evaluating a specific tool? If yes, why that one?"

**Red flag**: if the user has already chosen the tool and looks for confirmation, challenge the choice:
> "You chose [tool] before you defined the requirements of the optimized process.
> Are you certain that [tool] serves the process, or are you adapting the process to the tool?"

**Output**: list of functional requirements derived from the process, not from the vendor's catalog.

### Step A4 — ADAPT

**Goal**: adapt the technology to the process, never the opposite.

Operational questions:
- "Does the tool that you chose meet all the functional requirements defined?"
- "Does the tool have features that the process does NOT need? (potential overprocessing)"
- "Where the tool does not cover a requirement, what do you do? Do you adapt the process (WRONG)
  or look for an alternative/workaround?"
- "Who trains the team? Does the team understand the process before the tool?"

**Principle**: technology serves the process. If the process must change to adapt to the tool, you are
violating Law Zero. If you start anyway, with a waiver, this is the first debt to repay: write who repays it and by
when.

**Output**: implementation plan aligned with the process.

---

## <a name="percorso-b"></a>Path B — You have already digitized (Remediation)

### Step B1 — MAP

**Goal**: map the current state of the digitized process. Map how it REALLY works, not how it should
work on paper.

Operational questions:
- "Describe how the process works today, in reality. Not how it is documented: how it really works."
- "Are there workarounds (fallback solutions)? Things that people do 'outside the system'?"
- "Are there system features that nobody uses?"
- "Are there steps that exist only because the system requires them?"

**Output**: map of the real process vs. the theoretical process. Gaps highlighted.

### Step B2 — IDENTIFY

**Goal**: identify the waste generated by digitization itself.

Operational questions:
- "Which workarounds appeared AFTER digitization?"
- "Is data duplicated between systems?"
- "Are there steps that are more complex than before because the system imposes it?"
- "Are there features that you do not use but pay for?"
- "Was the process adapted to the software, or the software to the process?"

**Categorize the waste found** with the 9 Digital Muda. If necessary, activate Mode 2.

**Output**: list of the waste generated by digitization, categorized by muda.

### Step B3 — SIMPLIFY

**Goal**: simplify the process INSIDE the existing system. Do not throw everything away. Bring order back to what
you have built.

Operational questions:
- "Of the workarounds identified, which ones can you eliminate by reconfiguring the system?"
- "Of the unused features, which ones can you deactivate/remove?"
- "Of the steps imposed by the system, which ones can you bypass with configuration?"
- "Where the process was adapted to the software, can you reverse this?"

**Principle**: remediation does not mean starting again from zero. It means pruning, reordering, simplifying from the inside.

**Output**: simplification plan with specific interventions.

### Step B4 — DECIDE

**Goal**: decide what to keep, eliminate, redesign.

Operational questions:
- "For each element of the process: do we keep, eliminate or redesign it?"
- "Is the decision based on data (use, impact, costs) or on opinions?"
- "If we eliminate [X], what is the impact? Who notices?"
- "Is there a business case to redesign vs. simplify?"

**Output**: Decision Matrix with keep/eliminate/redesign for each element.

---

## <a name="percorso-c"></a>Path C — Human and organizational processes

In this path, the "technology" that you must not put before the process can be: an organizational framework, a
training methodology, a leadership model, an assessment tool, an HR (Human Resources) platform.

### Step C1 — UNDERSTAND

**Goal**: understand the real organizational need.

Operational questions:
- "Which organizational need do you want to address?"
- "Do not start from the solution: what is the PROBLEM?"
- "Which behaviors do you want to change? In whom? Why?"
- "Did this need emerge from data, feedback, direct observation?"

**Red flag**: if the user starts with "We want to implement [platform/framework]", ask:
> "Wait: why do you want to implement [X]? What is the underlying need?
> There could be a simpler solution."

**Output**: organizational need stated as a problem, not as a solution.

### Step C2 — OBSERVE

**Goal**: understand how the human process works today.

Operational questions:
- "How are decisions made today? Who decides what? How long does it take?"
- "How do people develop skills? With formal training, on the job, with coaching?"
- "How does information circulate? Meetings, email, chat, word of mouth?"
- "Where do silos form? Where do people NOT collaborate?"

**Output**: map of the as-is human process.

### Step C3 — DESIGN

**Goal**: design the intervention from the human process.

Operational questions:
- "Given the need and the current process, which intervention makes sense?"
- "Do you need a tool, or is a process change enough?"
- "Sometimes the best tool is a structured conversation, not a platform.
  Is this the case here?"
- "How will you measure that the intervention worked? Which behavior changes?"

**Output**: design of the intervention, anchored to the human process.

### Step C4 — CHOOSE

**Goal**: choose the tool ONLY if you need it, AFTER you have defined the process.

Operational questions:
- "Does the designed intervention require a tool? Which one?"
- "If yes, does the tool serve the process, or does the tool define the process?"
- "Can you start without a tool and add it later, when the process is stable?"

**Output**: decision with reasons: tool yes or no and, if yes, which one.

---

## <a name="output"></a>Output: Decision Record

At the end of each path, generate a Decision Record (the written record of the decision):

```
📋 LAW ZERO — DECISION RECORD
Date: [date]
Process: [name]
Path: [A / B / C]

CONTEXT:
[Short description of the starting point]

STEPS COMPLETED:
1. [Step 1]: [short output]
2. [Step 2]: [short output]
3. [Step 3]: [short output]
4. [Step 4]: [short output]

DECISION:
[What was decided and why]

ASSUMPTIONS AND NUANCES:
[Uncertain data and how to verify it. What we know about this case that the questions do not say]

REVIEW SIGNAL:
[The fact or the date that makes us reopen the decision]

RED FLAGS IDENTIFIED:
[Any Law Zero violations found along the path]

NEXT STEP:
[Concrete action]
```

---

## <a name="red-flag"></a>Red Flags — Signals of a Law Zero violation

If you find one of these situations, report it to the user. A signal opens a question, it does not close the decision: ask
for the reason before you conclude.

| Signal | Violation | Response |
|---|---|---|
| "We chose [tool], now we design the process" | Process adapted to the tool | "You are starting from technology. Let's go back to the process." |
| "The vendor says that we need [feature]" | Process designed by the vendor | "The vendor sells features. You need to solve a problem. What is the problem?" |
| "Everybody uses [platform], we must have it too" | Benchmark without context | "The fact that others use it does not mean that you need it. What is YOUR process?" |
| "Let's implement the [X] framework by [guru]" | Framework before the need | "Why? Which need does [framework] answer? It could be excessive." |
| "We update the system because it is old" | Modernization for its own sake | "Old is not automatically wrong. Does the process work? Does it generate waste?" |
| "Let's put AI on [process]" | AI washing (AI used as a label) | "First: is the process clean? AI on a dirty process amplifies the disorder. Then use the AI Readiness Assessment." |
