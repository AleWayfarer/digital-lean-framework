# Digital Lean Framework — Pillars and Operating Principles

**Version 2.5** · December 2026 · Author: [Alessio Setaro](https://www.linkedin.com/in/alessiosetaro/)

*Less complexity, more results.*

> Systematic application of the principles of lean thinking to the human and digital processes of organizations.
> Manifesto, architecture, five pillars, VALUE/STREAM/CLEAN/FLOW/KAIZEN operating principles, Digital Lean Index and application by domain.

DLF — Digital Lean Framework © 2026 Alessio Setaro · [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) · PDF edition in the folder [pdf/en/](https://github.com/AleWayfarer/digital-lean-framework/tree/main/pdf/en).

---

# 1. Manifesto

***Less complexity, more results.***

The Digital Lean Framework (DLF) helps you apply lean principles in a systematic way to the human and digital processes of organizations. It covers four areas: IT and digital service delivery, cybersecurity, leadership and people development, AI adoption. It also covers the end-to-end transformation programs that cross these specialist areas. Every process where complexity and waste hide is a possible field of application.

***Why "Digital"?***

*Digital Lean does not mean lean applied only to technology. It means lean for the digital era, an era in which human, organizational and technological processes are inseparable and must be treated as a single system. In the digital era, the transformation of people is the precondition for business transformation, which in turn is the precondition for technological transformation. People are not a separate domain: they are the operating system on which everything else runs.*

***Law Zero of the DLF is "process before technology", and the process is made of people.***

The DLF applies to 4 specialist operational tracks (the operational areas) + 1 transversal layer of orchestration (the level that crosses them):

**IT and Digital Service Delivery:** The IT services and the digital services that support the business. Examples: incident management, access management, data engineering, data platforms, BI (Business Intelligence), MLOps (operational management of machine learning models), observability, digital operations. The flow unit is the user's request, the data requested, the dashboard to produce, the requirement to develop. It is the largest track in post-transformation organizations: the systems are active, but the end-to-end flow is still broken.

**Cybersecurity:** The protection of business processes from a class of risks. It includes SOC (Security Operations Center), threat intelligence, vulnerability management, IAM (Identity and Access Management), cyber compliance. The flow unit is the process whose integrity must be guaranteed. Here, waste equals exposure to risk: every additional minute of throughput time is an opportunity for the attacker.

**Leadership & People:** The development of people as a lean process: training, coaching, succession, decision-making, governance, organizational dynamics. The flow unit is the learning or decision need that becomes an applied competence or a decision made. Value is measured in changed behavior, not in satisfaction with the course.

**AI Adoption:** The use of AI to accelerate processes and to open new opportunities, according to the principle "process before model". It includes prompt engineering, model deployment, AI workflow automation, agent orchestration. Its purpose is not only to remove repetitive work. It acts on three levers: efficiency, profitability and productivity. The ethical optimization of costs is added to these: people are reskilled, not removed (reskill, not kill), with a plan that is part of the adoption. The flow unit is the process to accelerate or the new capability to create. AI is the most powerful accelerator available, but also the most dangerous amplifier of complexity. For this reason, the DLF states that AI must be applied only after you clean the process. If you must start earlier, it is an adoption in debt, with a payback plan (Sec. 12.4).

Together, these 4 specialist tracks make the DLF applicable also to a transversal layer, which is above them:

**Digital Transformation Programs:** End-to-end initiatives to redesign, migrate or launch a business process, which cross several operational tracks at the same time. A typical example is the launch of a new e-commerce platform. It requires IT (new infrastructure + data), Cybersecurity (access models and audit), Leadership & People (team training) and AI Adoption (product recommendations). At program level, the DLF orchestrates the 4 underlying tracks and measures the initiative as a whole. The flow unit of the program is the business outcome of the transformed process.

***Scope note:*** *today the DLF is validated on these 4 + 1. Future versions will extend the DLF to other operational tracks (e.g. Architecture & Platform, Product & UX). They will also extend it to other transversal layers (e.g. Governance & Compliance Programs, Vendor & Partnership Programs). The extension will take place as the framework is validated in those contexts.*

The context that makes the DLF necessary:

| **Data** | **Source** |
| --- | --- |
| 70% of digital transformation projects do not reach their objectives | BCG, 2024; Gartner, 2025 |
| One third of global cloud spending is waste (~$260 billion in 2024) | Flexera State of the Cloud Report, 2025 |
| Only 15% of Italian SMEs (small and medium-sized enterprises) have adequate cyber maturity | Osservatorio Cybersecurity & Data Protection, Politecnico di Milano, 2026 |
| Only 10% of leadership programs produce measurable impacts | Voxy Global Learning & Skills Trends Report, 2025; ATD Research |

**The common denominator?** Unnecessary complexity, processes that are not optimized, technology added without cleaning first.

***The Digital Lean Framework proposes a reversal: first simplify, then digitize, then automate. Never the opposite.***

And for those who have already digitized? The DLF does not ask you to start again from zero. It asks you to go back up the process, map the waste generated by the digitization itself and simplify from the inside. Remediation (the repair of a process that is already digitized) is an integral part of the method.

# Quick glossary

*A minimum map to find your way in the rest of the framework. The complete definitions are in Section 2 (architecture), in the individual pillars (Sections 5-9) and in the full glossary at the end of the document.*

| **Term** | **Minimum definition** |
| --- | --- |
| **Law Zero** | Process before technology. It is applied as a workflow with three paths (A: not digitized; B: remediation; C: human processes). |
| **Pillar** | One of the five conceptual foundations of the framework. The pillars say how the process is made and how it behaves. |
| **Flow unit** | Who or what goes through the process and receives value from it: the patient, the ticket, the request, the decision. Never the tool or the output. |
| **Flow efficiency** | How fast value goes through the process, from the point of view of the flow unit. |
| **Resource efficiency** | How much the resources of the process are used. The lean paradox: if you push it to 100%, the flow slows down. |
| **Efficiency Matrix** | The four quadrants given by the flow × resource axes: Desert, Islands, Ocean, Perfect State. |
| **Direct need** | The "hard" value that the customer really wants. |
| **Indirect need** | The "soft" value generated by waiting or by low flow: status, escalation, reassurance. It is a symptom, not value. |
| **Muda** | Waste. An activity that consumes resources and does not produce value for the customer. The DLF codifies 9 digital muda. |
| **Practitioner** | The person who applies the framework: conducts assessments, facilitates sprints, applies Law Zero. |
| **Kaizen** | Continuous improvement in small steps. In the DLF it is organized in 2-week Sprints. |
| **DLI — Digital Lean Index** | Composite index 0-100 of the "lean health" of the process. It is the baseline (the starting point) and the KPI (Key Performance Indicator) of progress. |
| **Internal customer-supplier chain** | Every step is the customer of the previous one and the supplier of the next. The need travels backward along the chain. |

# 2. Framework architecture

## 2.1 The three reading levels

The DLF has three reading levels, in this order: cultural values, theoretical pillars, operational practice.

**Cultural values (Section 4):** the four basic dispositions without which the framework does not work:

- **teamwork**

- **communication**

- **frugality and waste elimination**

- **continuous improvement**

They are the cultural conditions, not optional, on which all the pillars and principles rest. Without the values, the tools become theater.

**Theoretical pillars (Sections 5-9):** there are five conceptual foundations:

- **Pillar 1 - Law Zero**: process before technology.

- **Pillar 2 - The internal customer-supplier chain**: the process is a chain of sub-phases. Every link is the customer of the previous one and the supplier of the next. The chain is read at different abstraction levels (main processes and sub-processes).

- **Pillar 3 - The Three Laws of Flow + Efficiency Matrix**: the three laws are the physics of the process (Little's Law, Law of Bottlenecks, Law of the Effects of Variation). The matrix is the strategic quadrant given by the flow × resource axes.

- **Pillar 4 - Direct and indirect needs and the Three sources of inefficiency**: two complementary readings.
  - The diagnostic lens of value: what the flow must really carry, and what is instead "chase work" generated by low flow.
  - The causal reading of inefficiencies: long throughput time (time to cross the process), too many flow units in process, too many restarts/handoffs (work passed from one person to another).

- **Pillar 5 - Flow visibility and anomaly management (Digital Jidoka)**: make the state of the flow visible, identify deviations from the standard, trigger the intervention. Jidoka is the Toyota principle of stopping when an anomaly emerges.

In the digital context, this pillar becomes: real-time flow dashboard, anomaly detection, digital andon (visual signal of an anomaly), built-in quality gates (quality controls integrated in the process).

*A terminology note that applies to all five pillars: the flow unit is who or what goes through the process and receives value from it. Examples: the patient in the hospital, the IT ticket, the user's request, the decision to make.*

*It is not the tool or the output, but the subject of the value. Flow units can be material, information or people (Modig & Åhlström). The nature of the unit conditions the form of the indirect needs, which are at their maximum when the unit is a person.*

*The DLI Assessment formalizes the concept in an operational way. The concept is in Section 11, the step-by-step workflow is in Section 2 of the Operating Guide.*

**Operational practice (Sections 10-12):** the "how" of applying the pillars. It includes three elements:

- **The 5 Principles**: VALUE (with the sub-principle Customer proximity and value transfer density), STREAM, CLEAN, FLOW (with the sub-principles Pull and Standardization), KAIZEN (with evolutionary capacity).

- **The Digital Lean Index**, with the layer of positioning on the matrix.

- **The application by domain**.

**Practitioner DNA (Section 13):** the 5 Superpowers of the person who applies the framework. They are not values, they are not pillars and they are not practice: they are the personal characteristics of the person who leads the work.

Without the values, the pillars do not stand. Without the pillars, the practice is applied mechanically. Without the practice, the pillars are philosophy. All of them are necessary, and in this reading order. Section 14 is transversal and can be used independently.

## 2.2 The Digital Lean Index (DLI) as part of the architecture

*The DLI is covered operationally in Section 11. But it must be placed already here, in the architecture, because it is the device that translates the pillars into measurement: without a composite metric, the pillars remain philosophy and the principles remain declarations.*

The **Digital Lean Index** is the composite index that measures the "lean health" of a process or of an organization. It serves as the baseline from which to start and as the KPI to measure progress from one Sprint Kaizen to the next.

It summarizes in a single 0-100 score four dimensions that correspond directly to the pillars and principles of the framework:

- **Waste Score**: how many of the 9 muda are present and with what intensity. It measures how well the process is serving Pillar 4 (indirect needs) and the CLEAN principle.

- **Flow Ratio**: how much of the throughput time is actual work and how much is waiting. It is the direct measure of flow physics (Pillar 3).

- **Complexity Score**: number of tools, handoffs, approvals, dependencies. It measures how lean the internal customer-supplier chain is (Pillar 2).

- **Value Alignment**: how much of the process is linked to a measurable outcome for the customer. It measures how much the VALUE principle is applied.

The DLI is not one tool among others: it is the **positioning device** of the framework. Together with the Efficiency Matrix (Pillar 3), it says where the process is today, where it can arrive and what holds it back. For this reason it is part of the architecture, not an appendix on metrics.

## 2.3 Muda, practitioner, kaizen — three operational terms of the architecture

*Three terms occur on every page of the framework. They must be defined immediately, here in the architecture, because the reader of the DLF must be able to use them with precision from the first section. The complete definition of each one is in Section 10.3 (muda), Section 13 (practitioner), Section 10.5 (kaizen).*

**Muda.** It is the lean word for *waste*: any activity that consumes resources and does not produce value for the customer. The DLF codifies **9 digital muda** (Section 10.3). Each one is mapped to the indirect need that it generates. The muda is the observable symptom on the process; the three sources of inefficiency (Pillar 4) are its causal reading. If you attack the muda at the source, you often remove several symptoms at once.

**Practitioner.** It is **the person who applies the DLF**: conducts the DLI assessment, facilitates the Sprint Kaizen, applies the Law Zero workflow, conducts the Lean Test.

The practitioner is not an external consultant imposed from above and is not a mere executor of rituals. The practitioner is a person, internal or external to the organization. This person brings the **5 superpowers of the DNA** (Section 13) and the discipline of the pillars into the operational life of the process. The success of the practitioner is their own progressive obsolescence: when the organization improves by itself (evolutionary capacity, Section 10.5.2), the framework has taken root.

**Kaizen.** Japanese word for **continuous improvement in small steps**. In the DLF, kaizen is not an extraordinary initiative: it is the **operational heartbeat** of the framework. It is organized in 2-week **Sprint Kaizen** (Section 10.5.1) with fixed rituals (planning, stand-up, review + retrospective). Every sprint attacks a physical flow lever: bottleneck, WIP (Work in Progress) or variation. If a sprint does not move any physical lever, it declares the reason. Without a reason, it is lean theater (Section 3.6, Test 2).

## 2.4 Operational documents and digital skill that support the framework

*The framework, alone, is not self-sufficient in execution. The DLF comes with a double application infrastructure: operational documents and digital skill. The framework defines the principles; the operating guide applies them.*

**Operational documents.**

The **DLF Operating Guide** is the "how to": it translates the pillars and principles of the framework into step-by-step workflows. It contains:

- the step-by-step DLI assessment (including Steps 0A-0E);

- how to conduct the Sprint Kaizen;

- the application of the Law Zero workflow;

- the complete muda checklist.

**Satellite documents:** *muda-checklist*, *dli-assessment*, *sprint-kaizen*, *law-zero-workflow*. They complete the operational toolkit. For the AI Adoption track there is also *ai-readiness-assessment*.

**Digital skill.** The **Lean Advisor skill** is the digital advisor of the framework. In guided dialogue with the practitioner, it conducts DLI assessments, muda scans (search for muda), sprint planning and Law Zero paths. It also guides the AI Readiness path. It is the framework made interactive: you use it in real time during an assessment or a sprint.

**Separation of roles: the framework defines the principles, the operating guide applies them.** The DLF (this document) establishes what the framework *is*: values, pillars, principles, metrics, diagnostic lens. The Operating Guide establishes how it is *applied*: workflows, steps, templates, checklists.

This separation is not formal, it is structural. It follows the principle of Section 3.3 (tools as temporary countermeasures): **the principles are stable, the operational tools evolve**. When better practices emerge from the field, the Guide is updated. When a deeper truth about lean emerges, the framework is updated. The double infrastructure lets the DLF stay light in theory and rich in practice.

# 3. Framework for applying lean thinking

*Before we describe how the Digital Lean Framework is applied, we must declare what the framework is. The most common error in "applied" frameworks: they borrow a school of thought, simplify it, and end up replacing it with their own set of tools. It is exactly the error that Nishida describes in the final dialogue of This is Lean: to confuse the tool with the principle, and to lose the most important thing along the way.*

## 3.1 The DLF is a vehicle of application, not an alternative school of thought

**The Digital Lean Framework does not replace lean thinking. It applies it.**

Lean thinking, in the formulation of Modig & Åhlström and in the Toyota tradition from which it comes, is an **operational strategy**. It gives priority to flow efficiency over resource efficiency, works on processes before resources, declares how the organization produces value. The DLF takes all this as its foundation: it does not discuss it and does not revise it.

The DLF makes lean thinking applicable in a repeatable way on the 4 specialist operational tracks (IT and digital service delivery, cybersecurity, leadership & people, AI adoption). It also makes it applicable on the end-to-end transformation programs that cross them. In these contexts, operational complexity can overwhelm strategic thinking. People who want to apply lean must often rebuild everything from zero.

In other words: the DLF is to lean thinking as an operational framework is to a school of thought. It codifies a path that includes the complete lean vertical: values, principles, methods, tools. In this way, the practitioner does not have to reinvent it at every assessment.

*If, while you apply the DLF, you are applying tools without the values and principles that justify them, stop!*

*You are doing lean theater. The framework without the school of thought that feeds it is the worst form of muda: muda disguised as method.*

## 3.2 The four abstraction levels of lean

To think of lean as a single thing is the source of most of the confusion. Lean lives on four distinct abstraction levels. Each level serves the one above.

| **Level** | **What it is** | **What it does in the DLF** |
| --- | --- | --- |
| **Values** | How the organization *is*. Basic dispositions. | The 4 Cultural Values (Sec. 4): teamwork, communication, frugality + waste elimination, continuous improvement. |
| **Principles** | How the organization *thinks* and *decides*. | The 5 conceptual Pillars (Sec. 5-9): Law Zero, Internal customer-supplier chain, Three Laws of Flow + Matrix, Direct and indirect needs, Flow visibility. They are directions of thought, not procedures. |
| **Methods** | What the organization *does* to apply the principles. | The 5 Operating Principles VALUE → STREAM → CLEAN → FLOW → KAIZEN (Sec. 10). The DLI Assessment, the Sprint Kaizen, the Law Zero workflow. |
| **Tools** | What the organization *has* available. | VSM (Value Stream Mapping, the mapping of the flow of value), muda checklist, DLI dashboard, kanban board, impact/complexity matrix, calculation formulas, templates. *Temporary countermeasures* to the problems of the current context. |

**The DLF embraces all four levels, not only one.** This is the difference between a framework of application and a toolbox. A toolbox lives only at level 4 and produces theater. A framework of application lives on the four levels in vertical coherence. The values orient the principles, the principles guide the methods, the methods choose the tools. All of this serves the value of the customer, which is above every level.

## 3.3 Tools as temporary countermeasures

A subtle but important point: lean tools are **temporary countermeasures** to the problems that the current context presents. This is true for kanban (work made visible on a board) and andon (visual signal of an anomaly). It is true for 5S (order of the workplace) and A3 (analysis of a problem on one sheet). It is also true for the DLI and for the DLF templates.

The tools are not the framework. They are the solutions that today work best for the specific problems of the organization that applies them. Tomorrow, in a different context, they can change. Toyota, the reference point of lean philosophy, has kept its values and principles for decades. It has continuously updated its tools.

**Operational implication:** when a DLF tool is not producing value, it is a candidate for revision or elimination. The check is simple: does the tool still serve the principles and the values? If yes, keep it. If no, replace it.

There is no devotion to any tool of the framework. There is only devotion to the value that the framework must serve.

### A framework for reasoning, not a decision tree

A decision tree gives the answer in place of the person. The DLF does the opposite: it makes facts, assumptions and consequences visible, then the person decides. In the DLF texts there are three types of rule:

| **Type** | **Examples** | **How to use it** |
| --- | --- | --- |
| **Constraint** | Laws, contracts, rights of people | It is never waived |
| **Shared method** | DLI formula, definitions, scales, required evidence | It does not change from one case to another: without a shared method, results cannot be compared. But the result must be interpreted |
| **Guidance** | Thresholds, order of priority, levels, verdicts, suggested actions | It is the starting point. You can choose something else, with a reason |

**When you choose differently from guidance, write four things:**

- the fact or the nuance that the guidance does not consider;

- the choice and its reason;

- the risk that you accept and who accepts it;

- the signal or the date that makes you review the choice.

The higher the risk, the higher the level of the person who decides.

**Only for AI there is a fourth type, the protection.** It concerns autonomy and andon, data, lock-in that is not acceptable and a gradual start when the impact is high. It can be overridden only with a waiver signed by a decision body. The waiver levels are in the AI Readiness, Step 9.

**Uncertain data does not stop the reasoning.** Write it as an assumption, with a range of values. See if the choice changes inside that range. If it changes, it is the first data to measure.

**Closing question, for every assessment, sprint or decision:** "What do we know about this case that the criteria do not say?".

## 3.4 The confusion of levels — the most common error

The most frequent error is not to apply lean badly. It is to apply it at the wrong abstraction level. Three classic antipatterns (recurring errors):

- **The tool confused with the method:** "We do lean because we use kanban boards." The kanban board is a tool. It needs a method that frames it: cap (maximum limit) on WIP, pull system (work starts only at the request of the person downstream), focus on the bottleneck. Without it, the board produces only a more colorful to-do list.

- **The method confused with the strategy:** "We are implementing the DLF." To implement the framework is a means. The strategy is to move the organization toward flow efficiency. If the implementation of the framework does not bring you closer to the strategy, it is lean theater.

- **The strategy confused with the value:** "We want to be flow-efficient." Flow efficiency is strategy. Value is what the customer really needs. If flow efficiency does not serve the need of the customer, the chosen strategy is wrong.

*The DLF is a means, not an end. If applying it is not bringing the organization closer to the value of the customer, stop. Check again the chain value → strategy → method → tool. Something broke at a higher level.*

## 3.5 What this implies for those who use the DLF

Those who apply the DLF keep in mind six operational corollaries:

- Do not ask "how do you do Value Stream Mapping (VSM)?". Ask "what are we trying to see?". The tool serves the question, not the reverse.

- Do not measure the success of the DLF by the number of assessments done or sprints completed. Measure it by the progress of the process toward the target quadrant of the Efficiency Matrix.

- When a tool of the framework is not producing value, it is a candidate for elimination. Lean tools can also become muda if applied mechanically. *They are countermeasures, not dogmas.*

- Law Zero (Section 5) says "process before technology". This section says something similar, but at a higher level. Value before strategy, strategy before method, method before tool. Never the opposite.

- If the organization has been "doing lean" for years without results, the diagnosis is almost always one: tools applied without the strategy that justifies them. More training on the tools is not necessary. It is necessary to align the organization on the strategy.

- The DLF is not an alternative to lean thinking. It is one of its vehicles of application. If the framework and lean thinking come into conflict, lean thinking wins.

## 3.6 The Lean Test — Three questions against lean theater

*Section 3 declares what the DLF is and what it opposes (lean theater). But a declaration is not enough. An operational test is necessary, which the practitioner can do regularly to recognize lean theater in the act, while it is happening, not afterward.*

*There are three questions, one for each level of the lean hierarchy (tool, method, strategy). You ask them periodically, normally at the end of the sprint, during the retrospective, before the next meeting cancels the honesty that the retrospective requires.*

The Lean Test is not a compliance checklist. It is a check of intellectual honesty. You do not write the answers in the report: you think them. If even one of the three answers is "no" or "I do not know", the framework is sliding toward lean theater. Correct it immediately, before the drift becomes culture.

### Test 1 — The orphan tool (tool → method level)

| *Take every DLF tool that you applied in this sprint: VSM, DLI, kanban, sprint planning, retrospective, dashboard, thresholds, matrix. Can you name in 30 seconds: (a) the framework principle that the tool serves; (b) the concrete value that the customer of the process receives thanks to that principle?* |
| --- |

If you cannot, the tool is **orphan**: it is a procedure that you do because it is done, disconnected from the principles and the values. It is the most common form of lean theater: the tools remain, the meaning evaporates.

**Example of an orphan tool**: "We do the Monday stand-up because the sprint requires it." (Tool without a principle.)

**Example of a connected tool**: "We do the Monday stand-up to check the deviations of the flow against the flow dashboard (Pillar 5). In this way we can intervene before the deviation becomes a structural problem that generates indirect needs for the customer."

If test 1 fails, stop using the orphan tool until you recognize its principle. ***It is better not to do it than to do it for nothing.***

### Test 2 — The cosmetic method (method → strategy level)

| *In the last 3 sprints, has one of the flow metrics of the process moved? Has the DLI gone up? Has the Flow Ratio improved? Has the position on the Efficiency Matrix moved? Has the throughput time gone down? Has chase work (status updates, escalations, reminders) decreased?* |
| --- |

Have you done 3 sprints with the complete rituals (planning, stand-up, review, retrospective), but none of the flow metrics has moved? You are doing **cosmetic method**: the rituals are there, but the process is not improving. It is the second most common form of lean theater: the machine of the framework runs without effect.

**Example of cosmetic method**: "We completed the sprints, the retrospectives were rich, the interventions were carried out. But the DLI has been stuck at 45 for 6 weeks and the Flow Ratio has not changed." (Method without effect.)

**Example of a method that produces strategy**: "After 3 sprints, the DLI went from 32 to 48 and the throughput time decreased by 30%. The quadrant went from Desert to the lower part of Islands." (Method that moves the operational strategy.)

If you have done fewer than 3 sprints, write "too early" and look at the direction of the metrics.

If test 2 fails, stop the sprints and do a **hard diagnosis**. The cause is probably one of these three:

- (a) you are attacking the symptoms and not the dominant source of inefficiency (Pillar 4);

- (b) the interventions are too small to produce a measurable effect;

- (c) management has changed priorities, but nobody has said so, and the framework is operating without a mandate.

### Test 3 — The strategy adrift (strategy → value level)

| *In the last 3 sprints, has any customer of the process, internal or final, had a tangibly better experience? Do the people who wait perceive a shorter throughput time? Does the customer have to send fewer reminders, write fewer escalations, ask "where are we with this?" fewer times?* |
| --- |

If the improvements are only in the internal metrics and *no customer notices them outside*, the strategy is **adrift from value**. You are optimizing the process, but the value is not arriving where it must arrive. It is the most subtle and most dangerous form of lean theater. It also passes test 2 (the metrics move!), but it fails where it really matters (the customer does not receive more).

**Example of a strategy adrift**: "The throughput time went from 48h to 24h, but our customers did not notice. They still receive the answer at the end of the working day. Their real problem was *predictability*, not speed."

**Example of a strategy anchored to value**: "The throughput time went from 48h to 24h and customers stopped calling us to ask for the status. 25% of the team time, the part spent on chase work, has been freed. The customer notices it, the team notices it, the metrics confirm it."

If test 3 fails, you probably made an error when you defined what the customer really wants. You are optimizing the wrong variable.

### How and when to apply the Lean Test

Recommended cadence:

- **Never less than 1 time per sprint** (at the end of the sprint, inside the retrospective, as the 6th question)

- **Always before a framework promotion** (from dev to production, from version to version)

- **Always after a request for "scaling"** ("let's extend the DLF to team X"). Scaling multiplies lean theater, if the theater is already present on a small scale

Who conducts the test: ideally the practitioner *with* the Owner (the person responsible) of the process, *without* people who have an interest in keeping the status quo. Honest answers require an honest setting. If you do the test in a plenary session with management, the answers will be cosmetic. The test itself becomes lean theater.

*Three yes answers = the framework is working as intended. One no answer = correct immediately. Two no answers = stop and reflect before the next sprint. Three no answers = the framework is in lean theater: go back to Law Zero. The number of no answers is a signal: the reason is what counts. Look for it before you choose what to do.*

# 4. The 4 Cultural Values of Digital Lean

*The values are what the framework requires from the organization, even before it requires anything from the tools. Without these four, the framework is applied but does not produce lasting results. They are the "Toyota Way" revisited for the digital context.*

The distinction between values and operating principles is important and must be declared.

The 5 operating principles (VALUE, STREAM, CLEAN, FLOW, KAIZEN) say how the framework is applied. The 4 cultural values say how to be in the framework: which dispositions the organization must embody so that the principles produce results. Without the values, the principles become procedures. With the values, they become culture.

## 4.1 Teamwork

No assessment, no sprint, no improvement is an individual act. The DLF is structurally collective: the flow unit crosses several people, several teams, several functions. Therefore the thinking that improves it must also be collective. The practitioner does not replace the team: the practitioner facilitates it.

In the digital enterprise (large organizations) the risk is high, for three reasons:

- individual tools enable isolated work;

- individual productivity metrics encourage local optimization;

- microservice architectures push toward vertical teams, which optimize their own output instead of the value along the chain.

The value "teamwork" fights this drift. The DLF explicitly asks that the assessment is conducted in a group (Owner + operators + stakeholders), that the sprint is collective, that the retrospective is shared.

## 4.2 Communication

Structured communication is vital for lean. Without it, the flow is interrupted, decisions do not travel, anomalies do not emerge, learning does not accumulate. But "communication" is not a single category. The DLF distinguishes four types: two are always value, one is value on one condition, one is muda.

**Taxonomy of lean communication:**

| **Type** | **What it is** | **Examples** | **Category** |
| --- | --- | --- | --- |
| **Ritual** | Communication with a regular cadence, predictable, with a declared purpose. | Sprint planning, Monday stand-up, sprint review, retrospective. | **Value** |
| **Structured** | Formalized and tracked communication, often asynchronous. | Decision Record (Law Zero), Value Stream Map, DLI Report, Sprint Card. | **Value** |
| **Service** | Answer to a real need of the customer that the process has not yet satisfied. | Operational help, legitimate escalation, management of a true exception. | **Value**, only if it does not replace the correction of the process |
| **Chase** | Communication generated by low flow. A symptom, not value. | "What is the status of X?", status updates, ticket status dashboards, backlog review meetings, chasing escalations. | **Muda** |

The distinction is crucial. Examples of investment in chase communication: more status meetings, more detailed dashboards, faster escalations, larger customer support to manage reminders. To invest here means to invest in muda, even if it looks like "customer service". The lever is to reduce the throughput time, not to increase the communication that hides it.

Service communication needs a note: it is value only if it does not replace the correction of the process. A service desk that answers quickly to reminders on tickets that have been open for weeks is doing chase communication, not service communication. The test is the question: "if the process closed in half the time, would this communication still exist?". **If not, it is chase communication.**

## 4.3 Frugality and waste elimination

This is the most important value to reformulate correctly. The classic Toyota Way speaks of "efficient use of resources". This formulation, taken literally, creates the efficiency paradox: if you push every resource to 100% utilization, the flow collapses and variation is amplified.

For the DLF, the value must be reformulated in an unambiguous way:

***Frugality + waste elimination.***

**Frugality** means: do not disperse energy, attention, capital and people on parallel initiatives, redundant tools, processes that do not serve value. It also means to keep capacity buffers (reserves) to absorb variation. Frugality is not maximum saturation.

**Waste elimination** means: attack the 9 muda in a systematic way (Section 10.3), with the lens of indirect needs as an amplifier (Section 8).

The distinction is clear: the saturation of resources at 100% is not efficiency, it is dispersion of flow. A team at 100% utilization does not have the capacity to absorb a peak, and therefore generates a queue. The queue is muda. Therefore, to push utilization to 100% generates muda. It is a counterintuitive value. The framework declares it openly because it is the point on which Western lean often fails.

## 4.4 Continuous improvement

Improvement is not a project. It is a habit, a cadence, a mental disposition. It does not end with the first Sprint Kaizen or with the first DLI Report. The DLF structures continuous improvement with 2-week sprints, retrospectives and re-assessment of the DLI sprint after sprint (Step 6 of the assessment). But the habit comes before the cadence: without the disposition, the cadence is theater.

In concrete terms, this value requires that:

- the retrospective produces changes, not only lists;

- the DLI Report is updated and compared with the baseline;

- the movement on the Efficiency Matrix is tracked sprint after sprint;

- the superpowers of the practitioner (Section 13) include the courage to subtract: to remove what does not work, even if it was hard to build.

## 4.5 How the methodology implements the 4 values

The framework can declare values, but if the methodology does not implement them, they remain slogans. This table links every value to the parts of the framework that realize it. It is the internal coherence test of the DLF.

| **Value** | **How the methodology implements it** | **Where it lives in the framework** |
| --- | --- | --- |
| **Teamwork** | Sprint Kaizen rituals (planning, stand-up, review, retrospective), collective by design. DLI Assessment conducted in a group (Owner + 2-3 operators + 1 stakeholder, never by the practitioner alone). VSM built in a shared session. The internal customer-supplier chain (Pillar 2) requires every step to declare to the adjacent team what it is delivering: collective communication, not individual. | Sec. 6 (Pillar 2), Sec. 10.5 (KAIZEN), Operating Guide Sec. 4 (Sprint), Sec. 2 (Assessment with WITH WHOM defined) |
| **Communication** | Monday stand-up as structured weekly communication. Decision Record (Law Zero) as communication of choices. VSM as visual communication of the process. The distinction between direct/indirect needs openly declares which communication is value and which is muda. The mini-taxonomy (4.2) frames the four types. | Sec. 4.2 (taxonomy), Sec. 8 (Pillar 4 needs), Sec. 6 (Pillar 2 chain), Sec. 10.5 (KAIZEN) |
| **Frugality + waste elimination** | CLEAN principle and elimination of the 9 muda. Law Zero prevents the accumulation of tools. The impact/complexity matrix gives priority to investments. The cap on WIP (Pillar 3 - Little's Law) prevents the dispersion of energy on parallel initiatives. The Efficiency Matrix explains why to push every resource to 100% is dispersion, not efficiency. | Sec. 7 (Pillar 3 + Matrix), Sec. 10.3 (CLEAN), Sec. 5 (Law Zero) |
| **Continuous improvement** | KAIZEN principle. 2-week sprints with review + retrospective. Step 6 of the assessment (re-assessment). DLI pre/post to track progress. Flow physics metrics monitored sprint after sprint. Movement on the Efficiency Matrix tracked over time. | Sec. 10.5 (KAIZEN), Sec. 11 (DLI + Matrix), Operating Guide Sec. 4 |

*If, while you apply the DLF, you do not see these four values emerge in your organization, stop: you are applying the tools without the system. The framework without the values is lean theater, the worst form of muda.*

# 5. Pillar 1 — Law Zero

**Process before Technology**

***Never start from technology to shape the process. Start from the process to choose the technology.***

This is the fundamental law of the Digital Lean Framework. It comes before everything else because, if it is violated, it makes any other principle useless. It is the original sin of digital transformation: to buy the tool and then adapt the process to it. To choose the platform and then force people to work as the software has decided.

**Law Zero has no exceptions.** If an urgent need forces you to start with a waiver, the process that is not simplified, or that is adapted to the tool, is a debt. It is the first debt to repay, with a person responsible and a date.

The original sin has two faces: to start from technology to shape the process, and to transform a process digitally without rethinking it first. New systems, old logic. Modern interfaces that hide obsolete flows. The complexity is the same as before: only the appearance changes.

## 5.1 Law Zero as an operational workflow

Law Zero is applied as a decision workflow with three paths:

**Path A - Process not yet digitized**

- **UNDERSTAND** the real problem and the existing process. Talk with the people who live it every day.

- **OPTIMIZE** the process independently of the technology. Eliminate waste, simplify the steps, reduce handoffs.

- **CHOOSE** the technology that serves the optimized process. Not the opposite.

- **ADAPT** the technology to the process, never the process to the technology.

**Path B - Process already digitized (Remediation)**

- **MAP** the current state of the digitized process. Describe how it really works, not how it should work on paper.

- **IDENTIFY** the muda generated by the digitization itself: workarounds, duplications, added complexity, features never used, processes adapted to the software.

- **SIMPLIFY** the process INSIDE the existing system. Do not throw everything away: put what you built back in order.

- **DECIDE** what to keep, what to eliminate, what to redesign. Use data, not opinions.

**Path C - Human and organizational processes (Leadership, People, Culture)**

Law Zero also applies to non-digital processes. Here, the "technology" that you must not put before the process can be an organizational framework, a training methodology, a leadership model, an assessment tool.

- **UNDERSTAND** the real organizational need. Do not start from the e-learning platform, the prepackaged competence model or the standardized assessment.

- **OBSERVE** how the human process works today: how decisions are made, how competences are developed, how information circulates between people.

- **DESIGN** the intervention from the human process, not from the tool. Training serves the process, not the opposite.

- **CHOOSE** the tool (if necessary) only after you define the process. Sometimes the best tool is a structured conversation, not a platform.

# 6. Pillar 2 — The Internal Customer-Supplier Chain

*Law Zero says WHERE to start (from the process, not from the technology). The internal customer-supplier chain says HOW the process is made and why every sub-phase is not an island but a link of value.*

## 6.1 The concept

Every process is a chain of sub-phases. Sub-phase B is the customer of sub-phase A: it receives from A an output to work on. It is also the supplier of sub-phase C: it delivers to C an output to work on. At the end of the chain there is the final customer, who brings the need, the flow unit. That need propagates backward along the chain. Every internal step serves the need of its own internal customer, and all together they serve the need of the final customer.

The principle is old in lean: it is the "next operation as customer" of the Toyota Production System. In the digital context, however, it is rarely codified. Every team tends to measure itself on its own outputs (sprint velocity, tickets closed, lines of code, projects delivered) instead of on the value delivered to the team downstream. The result is local optimizations that make the overall flow worse. Every team optimizes its own production and does not ask what the next phase receives.

## 6.2 Why it is a pillar, not a tool

Value Stream Mapping (STREAM Principle, Section 10.2) is a tool: it describes what happens in the process. The internal customer-supplier chain is a pillar: it declares how the process must be read, even before you map it. Without this pillar, the VSM is a description: it says where the time goes. With this pillar, the VSM becomes a norm: every step is measured on the value delivered to its own internal customer, not on the utilization of its own resource.

It is also the structural link between Law Zero and the Three Laws of Flow. Law Zero says "start from the process". The chain says "how the process that you are analyzing is made". The Three Laws explain how that process behaves physically. Without the chain, the structural piece between the "where from" and the "how it behaves" is missing.

## 6.3 The diagnostic test: three questions for every sub-phase

For every sub-phase of the process, the practitioner must be able to answer three questions. If the practitioner cannot answer, the sub-phase is not yet understood.

- **Who is my internal customer?** The step immediately downstream: name, role, team, what it receives from me. Vague answer ("then it goes to operations") = pillar not applied.

- **What am I delivering to them?** The concrete output: not an abstraction, but the actual data/document/decision/system. Does that "what" really serve the need of the final customer, or is it an internal convention that has outlived its usefulness? The test: if I remove this output, does the final customer notice?

- **Which indirect need am I generating in my internal customer?** I observe if the internal customer calls me for status, escalates, duplicates my work to check it, asks for late changes. If this happens, it is chase muda inside the chain (see Pillar 4 and Section 4.2).

## 6.4 The chain amplifies the direct/indirect needs lens

Pillar 4 (Section 8) introduces the Modig & Åhlström lens: indirect needs are a symptom of low flow and generate chase work. Applied to the internal chain, this lens shows more: every step can generate indirect needs in its own internal customer, not only in the final customer.

A concrete example. A development team delivers poor code to the QA (Quality Assurance) team. Indirect needs arise in QA: requests for clarification ("what did you want to do here?"), returns ("this does not work, fix it"), "where are you with the correction?". These needs consume the time that QA should have dedicated to serious testing. QA, overloaded, in turn delivers poor work to the operations team. Operations, in turn, generates indirect needs toward the final customer ("the deploy is late, we will keep you updated"). And so on.

***Chase muda is not only at the end of the chain: it hides in every link. The internal customer-supplier chain is the microscope of the Modig & Åhlström lens.***

Operationally, this means that the muda generated along the chain is often larger than the muda visible to the final customer. The final customer sees only the last of the returns and delays. Every link upstream has also seen its own. To attack the internal chain is therefore often more effective than to attack the interface with the final customer. You solve upstream what only becomes visible downstream.

## 6.5 Abstraction levels of the process

A process can be described at different abstraction levels. An organization can be seen as a set of a few main processes. Every main process contains various sub-processes, which in turn contain activities. "How many processes does the company have" does not have a single answer: it depends on the abstraction level chosen. The same is true for the system boundaries (see Step 0A in the Operating Guide). If you change the boundaries, the measured throughput time and the level of indirect needs detected change.

Operational implication for the internal chain: the same customer-supplier chain can be read at different levels.

- **Macro level:** the "incident response" process as a chain of teams (Help Desk → L2, the second-level support → Engineering → Communication).

- **Meso level:** inside the L2 team, the chain of roles (junior analyst → senior → team lead).

- **Micro level:** inside the activity of the L2 analyst, the chain of steps (triage → log analysis → hypothesis → test → escalation).

Every level produces a valid customer-supplier chain. The choice of the level depends on the problem that you want to see. For an initial DLI assessment, you normally start from the macro level. If a specific bottleneck emerges, you move to the meso or micro level exactly inside that bottleneck.

*To change the abstraction level is not to enlarge mechanically: it is to choose a new lens that shows different things. The choice of the level is part of the definition of the system boundaries. Declare it explicitly in the assessment (see Step 0A).*

## 6.6 How to operate in the process

In practice, the pillar is applied in Step 0D of the DLI Assessment (Operating Guide Section 2.1.4). First, you identify the flow unit (0A), the orientation on the Efficiency Matrix (0B) and the direct/indirect needs of the final customer (0C). Then you break the process into sub-phases. For every sub-phase, you fill in a matrix (internal customer / output delivered / indirect need generated). This matrix is a prerequisite of the VSM (Step 2).

Template of the internal chain matrix:

| **Sub-phase** | **Internal customer (who is downstream)** | **Output delivered** | **Indirect need generated** |
| --- | --- | --- | --- |
| E.g.: Incident Triage | L2 Analyst | Ticket with severity classification + initial logs | Requests for reclassification if the severity is imprecise |
| E.g.: Code Review | QA Team | Integrated code with review checklist | Returns if the review is formal but not substantial |
| [...] | [...] | [...] | [...] |

# 7. Pillar 3 — The Three Laws of Flow + The Efficiency Matrix

*Law Zero tells you WHERE to start. The customer-supplier chain (Pillar 2) tells you HOW the process is made. The Three Laws of Flow tell you WHAT governs the process once you are inside it, whatever technology you put on top. The Efficiency Matrix shows you WHERE the process is positioned strategically as a result of these laws.*

These laws come from manufacturing and from queueing theory, and have been studied for decades. In digital and human processes they act in the same way, but they are not yet codified for that context. They explain the efficiency paradox described by Niklas Modig and Pär Åhlström in This is Lean. If you push every resource to 100% utilization, the process does not become faster: it becomes slower. It is counterintuitive, but it is physics.

To understand them is the difference between "doing lean" and "doing lean that works".

## 7.1 Little's Law: WIP and throughput time

**Throughput Time = Work In Progress × Cycle Time**

In words: throughput time is the time that a flow unit takes to go through a process. It depends on two factors: the number of units in progress at the same time (WIP) and the average interval between two completed units (Cycle Time).

**Caution.** Cycle Time is not the processing time of a single unit. The two values are the same only if the process works on one unit at a time, without pauses. Example: four people work in parallel and each ticket requires 2 hours. The team completes one ticket every 30 minutes, so the Cycle Time is 0.5 hours. With 20 tickets in progress, the throughput time is 20 × 0.5 = 10 hours.

**Analogy: the ring road.** If there are 10 cars, each one moves fast. If there are 200, each one moves slowly. The capacity of the road does not change. The travel time of the single car, instead, increases with the number of cars present.

**Operational implication.** If you want to shorten the throughput time of a process, you have two levers:

- **reduce the Cycle Time, that is, complete units more often (difficult, requires process engineering)**

- **reduce the WIP (faster, requires discipline)**

This is true in pull manufacturing, in Kanban methods and in software development practices with WIP limits: it is always the second lever that produces results first.

**Where you see it in digital work.** Swollen backlogs (lists of work to do). Developers with 7 tasks in parallel. Teams that manage 30 open incidents at the same time. Programs with 12 projects "in progress" and 0 finished. These are all cases of WIP out of control, which increases the throughput time of the whole portfolio.

**How to measure it.** For each step of the value stream (the flow of value):

- count the units that wait or are in progress at a given moment (WIP);

- calculate the average interval between two completed units (Cycle Time): divide the hours worked by the units completed, for example 8 hours / 16 tickets = 0.5 hours;

- multiply the two values.

The result is the expected average throughput time, in hours worked. It is valid if the WIP and the completion rate are stable in the period measured. A single unit can take much longer: the difference depends on variation and bottleneck (see 7.2 and 7.3).

**The limit of the average.** Cycle Time describes the group, not how each person works. Example: two groups of four people close 16 similar tickets in 8 hours. The Cycle Time is 0.5 hours for both. In the first group each person closes 4 tickets. In the second group the people close 7, 5, 3 and 1. The second group seems efficient, but someone compensates for the others: there can be wasted talent (Unused Talent, #8). Before you use the group data, check that the work method is uniform (Method warning, DLI Assessment, Step 2).

## 7.2 The Law of Bottlenecks: Throughput is governed by the slowest sub-process

The completion rate of an end-to-end process is the same as the completion rate of its slowest sub-process. You cannot go faster than the bottleneck.

Every process made of steps in sequence has one step that is the bottleneck: the step with the lowest capacity. It governs all the rest of the system.

**Two distinctive signals of the bottleneck.**

- **Queues form** (accumulation of flow units) BEFORE the bottleneck.

- **Idle time forms** (sub-processes that wait) AFTER the bottleneck.

These two signals are sufficient to identify the bottleneck without calculations: observation and the map of the value stream are enough.

**Operational implication.** If you optimize a step that is NOT the bottleneck, you do not move the throughput of the whole process. Example: you shorten by 50% a sub-process that produces 1000 units/hour, but the bottleneck produces 100 units/hour. The system still does 100 units/hour: you have only increased the waste of capacity elsewhere.

**Strategic implication.** Apply the first improvement intervention on a process to the bottleneck. An intervention elsewhere does not increase the throughput. It can have other reasons, for example security or the workload of people: in that case, write them down.

**Where you see it in digital work.** The "weekend only" deploy (only on Saturday and Sunday) while development is continuous. The security approval that blocks the releases of 10 teams. Only one subject matter expert (a person with deep knowledge of the topic) necessary for every architectural decision. One person who does the code review for everyone. The compliance manager who signs every request manually.

**Caution.** When you remove a bottleneck, the bottleneck moves to another step. The system always has a bottleneck: the only question is where. For this reason, the removal of bottlenecks is a cyclic activity, not a single intervention.

## 7.3 The Law of the Effects of Variation: Variation amplifies throughput time, and the amplification explodes with utilization

The more the arrival times or the processing times vary, the more the average waiting time increases. The effect is amplified as utilization gets closer to 100%.

In simple terms: if arrivals and times are perfectly regular, you can push utilization very high without queues. If they are irregular, even medium utilization (70-80%) generates queues that grow out of control.

**Example.** A customer support person receives exactly 1 call every 10 minutes. Each call lasts exactly 8 minutes. Utilization is 80% and a queue never forms. Now the calls arrive "on average" 1 every 10 minutes, but sometimes 5 in the same quarter of an hour. Sometimes they last 2 minutes and sometimes 25. Five calls of 8 minutes in a quarter of an hour are 40 minutes of work: a queue forms. On average, the capacity is enough. It is variation that creates the queue.

**Where variation comes from.** In the example, customer support can work well and still have the queue. If the calls come from problems that the organization generated, different from each other, the cause is upstream. An improvement of customer support treats only the symptom. In this case, raise the Root cause warning (DLI Assessment, Step 2) and look for the cause where the problem starts.

**The efficiency paradox.** To push every resource to 100% utilization (maximum resource efficiency) seems to eliminate waste. Instead, it amplifies variation and makes throughput time explode.

**Operational implication.** To reduce variation you have three levers:

- standardize the process (reduces intrinsic variation);

- keep capacity buffers (they absorb the residual variation);

- reduce the incoming queues (reduces the sensitivity to peaks).

To reduce average utilization: cap on WIP, strict prioritization, elimination of work that does not generate value.

## 7.4 Note on the measurement of variation

In the DLF, variation is assessed qualitatively, not quantitatively. A rigorous measurement requires distribution data on arrivals and process times, which is outside the scope of a standard DLI assessment. The qualitative assessment is sufficient to identify the presence of the problem. The questions are three:

- "Are the times stable or do they vary?"

- "Are the arrivals predictable or do they come in peaks?"

- "Can the team absorb the peaks without generating a queue?"

To size the problem you need the quantitative analysis, which is a subsequent maturity level.

![Efficiency Matrix — Pillar 3: the two axes flow × resource, the four quadrants (Desert, Islands, Ocean, Perfect State).](https://raw.githubusercontent.com/AleWayfarer/digital-lean-framework/main/framework/en/img/efficiency_matrix_en.png)

*Figure 1 — The Efficiency Matrix. The two independent axes are flow efficiency × resource efficiency. The four quadrants guide the strategic reading of the process. The Desert is the only position that is never chosen deliberately. Islands and Ocean are both legitimate quadrants, depending on the operational strategy. The Perfect State is a theoretical asymptote (a limit that you approach but do not reach), pushed down by variation (see Figure 2).*

## 7.5 The Efficiency Matrix

The three laws explain the physics of the process. The Efficiency Matrix shows their strategic result: where a process is positioned on two independent dimensions. The dimensions are flow efficiency (vertical axis) and resource efficiency (horizontal axis).

**7.5.1 The four quadrants**

| **Quadrant** | **Flow** | **Resource** | **What it means** |
| --- | --- | --- | --- |
| **Desert** | Low | Low | People work badly AND resources are consumed. Nobody chooses deliberately to be here. Those who are here are here because of inertia, poor governance or bad management of flow and resource together. It is the only quadrant that the DLF declares universally as "to leave". |
| **Islands of Efficiency** | Low | High | The resources are saturated, the customer waits. It is the quadrant of low-cost companies: the customer explicitly accepts low flow in exchange for the price (low-cost airline, fast food, retail discount, self-service). It is a legitimate choice when the business model requires it. It is an anti-pattern only if it is the result of inertia or of a short-sighted measurement of utilization. |
| **Ocean of Efficiency** | High | Medium/low | Value reaches the customer fast; the resources have capacity buffers to absorb variation. It is the quadrant of premium services, of time-sensitive B2B (services between companies), of healthcare, of critical IT. It is the classic lean model, the one that chapter 7 of This is Lean describes as the standard objective. |
| **Perfect State** | High | High | Theoretical asymptote: high speed AND high utilization at the same time. Reachable only with variation ≈ 0. |

### 7.5.2 The efficiency frontier

Between Islands and Perfect State, and between Ocean and Perfect State, there is a curved frontier that limits how far up and to the right you can go. The variation of the process pushes this frontier down:

- With low variation (standardized processes, regular demand), the frontier is high and you can get close to the Perfect State.

- With high variation (non-standardized processes, demand in peaks), the frontier goes down. A large part of the top right quadrant is simply unreachable.

This is the same Law of the Effects of Variation (7.3), seen from the strategic side. Variation does not only amplify throughput time: it also limits the reachable strategic space. Operationally, a highly variable process cannot aim for the upper area of the Ocean quadrant. It can aim only for the lower part of the Ocean. To go higher, it must first reduce variation.

*The efficiency frontier is curved and goes down with variation. The Perfect State is a benchmark (a term of comparison), not a destination. The upper part of the Ocean is reachable only after you standardize and reduce variation.*

### 7.5.3 Strategic implication

The DLF does not prescribe a target quadrant. The framework helps you to:

- Position the current process on the matrix (DLI Assessment, Step 0B of the Operating Guide).

- Define the quadrant of strategic "ambition".

- Estimate qualitatively the reachable frontier, given the level of variation found.

- Produce the movement vector (from where to where) and the concrete actions to achieve it.

The Desert is the only position that the framework declares universally as "to leave". All the other quadrants are legitimate strategic choices, if they are conscious. A low-cost company that is in the Islands is in its own business model. To leave the Islands and go to the Ocean would mean a change of model. It is a strategic decision: do not take it because "the Ocean is the lean quadrant".

![Efficiency Frontier — The curve is pushed down as variation increases; the Perfect State is a theoretical asymptote.](https://raw.githubusercontent.com/AleWayfarer/digital-lean-framework/main/framework/en/img/efficiency_frontier_en.png)

*Figure 2 — The Efficiency Frontier. The curve that limits the accessible strategic space is not fixed: it depends on the level of variation of the process. Low variation → frontier close to the Perfect State. High variation → frontier pushed down: the accessible space becomes smaller. The Perfect State remains a theoretical asymptote: you never reach it fully, because variation never goes completely to zero. Implication: the lever that widens the strategic space is the reduction of variation (Law of the Effects of Variation, Section 7.3), not only utilization or speed.*

### 7.5.4 Business strategy vs operational strategy, what is inside and what is outside the framework

Modig & Åhlström distinguish precisely two levels that are often confused:

- **Business strategy:** defines *what value* the organization wants to offer to the customer. It answers the question "in which market are we, with which proposition, against which competitors, for which customers". It is the choice of the business model: premium vs low-cost, time-to-market (speed of arrival on the market) vs price, customization vs standardization.

- **Operational strategy:** defines *how* the organization achieves the business strategy. It answers the question "how do we produce value, in which order do we put flow efficiency and resource efficiency, how do we balance the two". The target quadrant on the Efficiency Matrix is a choice of operational strategy.

**The DLF is applied operational strategy. Business strategy is explicitly out of scope (outside the perimeter).** The framework does not tell the company "go to the Ocean" or "stay in the Islands". It asks the company to declare the target quadrant *as a consequence of its own business strategy*. Then it guides the organization on how to get there.

This is not a limit of the framework: it is a declared choice, for three reasons.

- **Business strategy is too big to fit inside a framework for lean application.** It concerns market, value proposition, competitive positioning, financial model. Top management must address these questions with different tools (competitive analysis, scenario planning, M&A strategy, that is, mergers and acquisitions). The DLF is about how the organization *operates*, not about what the organization *is*.

- **To force business strategy from the operational side leads to systematic errors.** If the DLF prescribed "go to the Ocean" as the default, it would condemn legitimate low-cost models (which are correctly in the Islands). If it prescribed "optimize utilization" as the default, it would contradict the efficiency paradox. The framework is honest only if it stays neutral about the target quadrant.

- **But the application of the framework can influence business strategy.** This is the subtle and important point. Business strategy is out of scope as an *input*. The outputs of the framework, however, are evidence that can and must reach the strategic level: DLI Report, position on the matrix, reachable frontier, measured chase work. An organization that applies the DLF can discover that it is in the Desert while it believes that it is in the Ocean. In that case, it has valuable evidence to discuss its own business strategy at the right level.

*The ambition of the framework is not to impose the operational strategy from above. It is to give management clean evidence for an informed discussion of the operational strategy. Through that discussion, the framework can influence (not replace) the business strategy. The DLI and the Efficiency Matrix are not business strategy KPIs. They are operational thermometers that can become input for strategic choices.*

Operational implication: in the DLI Report, the declaration of the target quadrant always belongs to management (Step 0B). The practitioner does not decide it. If management cannot declare the target quadrant, the practitioner asks for a reflection on operational strategy. This can also require a discussion of business strategy. Meanwhile, the assessment continues with a provisional target, written as an assumption: Steps 1-4 measure the process of today and remain valid. Management confirms the target before Step 5. If management does not confirm it, choose only actions that are useful with any target.

### 7.5.5 The matrix in concrete actions

Given the pair (current quadrant → target quadrant), the Lean Advisor skill indicates specific actions. The map is codified in the DLI Assessment, Step 5 (Section 11.7). The main transitions are:

| **Transition** | **Diagnosis of the how** | **Actions** |
| --- | --- | --- |
| **From Desert to any quadrant** | The Desert is the only position that is never chosen deliberately. The target direction is a strategic choice of the company. | Always: WIP cap, attack on the bottleneck, first standardization. Then specific actions according to the target. |
| **Toward Islands (low-cost model)** | Legitimate choice when the customer accepts low flow in exchange for the price. The queue is part of the product, not muda. | Push on resource utilization, explicit acceptance of low flow, management of the queue as predictable capacity. In any case, elimination of the residual indirect needs (even those who choose the Islands do not want to pay for chase muda). |
| **Toward Ocean (lean flow model)** | Choice when the customer pays for speed. From Islands toward Ocean is the hardest paradigm shift: it requires a temporary reduction of utilization to free the flow. | Strict WIP cap, capacity buffers, attack on the bottleneck, attack on variation. Explicit communication that utilization will go down: this is normal, it is not regression. |
| **Toward Perfect State** | Asymptote. The curved frontier, pushed down by variation, prevents you from reaching it fully. You get closer only if you reduce variation. | Drastic reduction of the variation of demand (more regular arrivals, pull) and of processing (standardization, automation of the deterministic parts). Open statement that it is a benchmark, not a destination. |
| **Hold (same target quadrant reached)** | Position reached, consistent with the strategy. | Sprint Kaizen to hold the position, monitoring of the flow physics metrics, codification as best practice. Caution: backsliding (a return to the previous state) under short-term cost pressure. |

# 8. Pillar 4 — Direct and Indirect Needs

*Three laws explain the physics of flow. The customer-supplier chain (Pillar 2) explains its structure. The fourth lens, not a physical law but a fundamental diagnostic tool, explains what the flow must carry: value.*

There are two types of need of the flow unit:

**Direct need.** It is the "hard" value that the customer/user really wants. For a patient in hospital: the diagnosis and the treatment. For a person who opens an IT ticket: the restored access. For a person who attends a training course: the applicable competence. For a person who waits for a software release: the feature that works.

**Indirect need.** It is the "soft" value that arises while the flow unit waits or goes through a slow process: information, reassurance, updates, contact. The waiting patient who calls to know the status of the list. The user who opens a second ticket to ask about the status of the first. The manager who calls a status meeting to understand why the project is late. The project manager who asks the teams for weekly status updates.

**The insight of Modig and Åhlström.** Indirect needs are not value, they are a symptom of low flow. When the flow is fast and predictable, indirect needs disappear: nobody calls to ask for updates if they already have the answer. When the flow is slow, indirect needs generate more muda: calls, status meetings, escalations, tracking dashboards, reassurance communications (messages to calm people who wait). All this work would not exist if the flow worked.

**Implication for the framework.** The VALUE principle does not end with the definition of value. It must also ask an explicit question: which indirect needs am I generating because the flow is low, and how much work does it cost me to serve them? The answer often points to one of the largest sources of muda in the process. It is also one of the least visible, because the person who serves an indirect need thinks that they are doing "their job".

**Digital example.** A service request process with low flow takes weeks to close a request. It therefore generates other work: tier 1 (the first level of support) explains the status again to every user who calls. Managers update internal dashboards on the status of the tickets. Escalations start because "we cannot take it anymore". Every week there is a backlog review meeting. All this work would not exist if the process closed the tickets in 8 hours. It is the chase muda generated by indirect needs.

## 8.1 The three sources of inefficiency — where indirect needs come from

Indirect needs do not arise by chance. Three structural causes produce them systematically. These causes are present in any organization that is hyper-focused on resource efficiency. They are the **three sources of inefficiency**, that is, the causal reading of the efficiency paradox. They show where to look when you diagnose a process.

| **Source of inefficiency** | **What it is** | **Indirect needs that it generates (digital)** | **Associated primary muda** |
| --- | --- | --- | --- |
| **1. Long throughput time** | The flow unit stays in the system longer than necessary. People do not handle long waits well. | Status updates, tracking dashboards, reassurance, chasing escalations, reopening of requests believed lost, second tickets to ask about the status of the first. | Waiting, Inventory |
| **2. Too many flow units in process (WIP)** | The system manages many things at the same time. People lose the overall picture, errors increase, stress goes up. | Backlog review meetings, continuous prioritization, "what is open" dashboards, scope creep and forgotten items, "project update" communications. | Overprocessing, Inventory, Unused Talent, Perfection Trap |
| **3. Too many restarts/handoffs per flow unit** | Each unit goes through many hands; each handoff is a mental restart. Distortion of information ("telephone game"), loss of context, "it is not mine" attitude. | Requests for clarification at each handoff, redeliveries between teams, redundant double-checks, escalations to "understand who has the ball", cross-team synchronization meetings. | Transport, Defects, Motion, Overproduction |

**The associations in the table are typical, not automatic.** The same muda can come from another source: check with the evidence of the case.

**The three sources are interconnected.** Modig insists on this: a system that is hyper-focused on resource efficiency tends to have all three together. If you push utilization to 100%, WIP increases, because you need a reserve of flow units so that resources are never idle. High WIP makes throughput time longer (Little's Law). Long throughput time requires coordination, restarts and management of interruptions, that is, more handoffs. Each source feeds the others.

**Why they are here, inside Pillar 4, and not among the muda.** The 9 muda (Section 10.3) are the *catalog of symptoms*: they say what you observe in the process. The three sources are the *causal reading*: they say why the muda arise and where to attack them at the root. An assessment that works only on the 9 muda risks dealing with the symptoms one by one. An assessment that combines the muda with the three sources of inefficiency sees the common causes and attacks those.

**Operationally, in the assessment:** after the practitioner identifies the dominant muda (Step 3 of the assessment), they connect each one to one or more of the three sources. If several muda trace back to the same source, the intervention priority is clear. Example: three different muda are all caused by high WIP. Do not attack the three muda one by one: attack the source, and first of all put a cap on WIP (a maximum limit). It is the logic of Toyota's "five whys", applied systematically.

*The three sources of inefficiency are the causal diagnostic lens of the DLF. The muda are the symptoms that you observe; the three sources are the causes to start from. An attack on the source often eliminates several muda at once.*

## 8.2 The lens along the internal chain

Pillar 2 (internal customer-supplier chain) and Pillar 4 (direct/indirect needs) are connected. The direct/indirect needs lens does not apply only to the final customer: it applies to each link of the internal chain. When an upstream step delivers a poor output, its internal customer (the downstream step) starts to generate indirect needs. These are requests for clarification, redeliveries, status updates, escalations. It is the same mechanism as for the final customer, but inside the organization.

Look at the indirect needs along the whole chain, not only at the end. In this way you identify the chase muda where it is generated, not only where it becomes visible. Often the volume of muda inside the chain is larger than the volume visible to the final customer. The three sources of inefficiency multiply along the chain. A link with high WIP transmits high WIP to the next one. Handoffs multiply at each passage. The throughput time is the sum of the throughput times of each link.

## 8.3 How to apply the lens in the assessment

For each process, ask two questions about the final customer and three questions for each link of the internal chain.

**On the final customer (Step 0C of the assessment):**

- What is the direct need of the flow unit? (What does the customer really want?)

- Which indirect needs am I generating? (Status updates, escalations, reassurance, follow-up: what is the chase work that exists only because the flow is low?)

**On each link of the internal chain (Step 0D of the assessment, see Pillar 2):**

- Who is my internal customer?

- What am I delivering to them? Does what I deliver serve the need of the final customer?

- Which indirect need am I generating in my internal customer?

The work generated by indirect needs is muda, even if it looks like "customer service" or "communication between teams". Count it and attack it: reduce the throughput time, do not add more people to answer.

# 9. Pillar 5 — Flow Visibility and Anomaly Management (Digital Jidoka)

*Four pillars say how the process is made and which physics governs how it works. The fifth pillar says how to see the process while it works and how to intervene when it deviates. It is the principle of jidoka, the "second face" of lean next to just-in-time, adapted to digital.*

## 9.1 What Jidoka means in the digital context

Jidoka takes the form of four concrete devices: visual management, andon, "stop the line", built-in quality.

| **Toyota Lean device** | **DLF digital form** | **Concrete examples** |
| --- | --- | --- |
| **Visual management** — make the status of the flow visible to anyone, at any time | **Real-time flow dashboards** — not status dashboards. They show the current throughput time vs baseline, WIP per step, throughput of the bottlenecks, % of units in queue vs in progress. Not "how many tickets are open" (status), but "how fast they move" (flow). | Cycle time chart in real time; cumulative flow diagram updated live; WIP indicators for each step of the value stream; flow efficiency dashboard. |
| **Andon** — visual/sound signal when an anomaly appears | **Automatic anomaly detection with explicit thresholds** — the system notifies when a metric goes out of the expected range, not when someone notices it. | Alert when WIP exceeds the cap; alert when throughput time deviates >X% from the baseline; alert when a ticket uses 80% of the time allowed by the SLA (Service Level Agreement, the agreed level of service); alert on anomalous patterns (e.g. three consecutive handoffs on the same item). |
| **Stop the line** — power to stop the process if the quality is not sufficient | **Digital stop-the-line — explicit power to block delivery** when a critical threshold is exceeded, even if "the business pushes". It is not a blind automatism, but a declared right/duty of the operational teams. | Right of the security team to block a release; delivery "no-go" if the code coverage (share of code covered by tests) < threshold; block of the backlog when WIP grows out of control; power of the PO (Product Owner) to reject a sprint review if the metrics are not clean. |
| **Built-in quality** — quality is made at the step, not downstream | **Built-in quality gates — checks integrated in the process, not at the end of the process** | Pre-merge code review; security shift-left (security checks during development, not at the end of the project); automatic tests in the pipeline; validation of AI output before it is propagated; pre-deploy visual check. |

**Andon and AI.** In processes with AI, the andon is how the AI calls the person: it signals, stops and waits for a decision. It is one part of the human in the loop (the person who keeps an active role in the process), not all of it. The person has five roles: directs, decides, validates, intervenes, improves. The andon governs the "intervenes" role. The details are in the AI Readiness Assessment, Step 3.

**Crucial point: flow dashboard vs status dashboard.** A status dashboard answers the question "what is the situation?". It is fed by the indirect needs of management and stakeholders, and it is created to serve chase communication. A flow dashboard answers the question "is the process working as it should?". It is fed by operational thresholds, and it is the first tool for intervention, not for communication. The DLF asks for flow dashboards. Status dashboards are often muda disguised as governance.

## 9.2 Jidoka and the mini-taxonomy of communication (Sec. 4.2)

Pillar 5 completes the communication taxonomy (Sec. 4.2). **Jidoka communication** (deviation alert, anomaly notification, threshold exceeded) is a specific type of communication, and you must classify it precisely:

- It is **service** communication if it signals a *real* deviation from the baseline and triggers an action (intervention, rerouting, legitimate escalation). In this case it is value.

- It is **chase** communication if it is only a "status update" disguised as an alert. These are notifications that say "here is the situation" without an expected action. Or they are redundant alerts, which repeat what the flow dashboard already shows. In this case it is muda.

The test remains the same: "if the flow were fast and predictable, would this communication still exist?". For Jidoka, add a second test: "does this communication trigger a concrete and immediate intervention, or is it only passive information?". Only in the first case is it legitimate Jidoka.

## 9.3 How Pillar 5 operates in the assessment and in the sprints

**In the DLI Assessment (Section 11), Pillar 5 has a Step 0E (Flow visibility).** The practitioner first identifies flow unit (0A), matrix (0B), needs (0C) and internal chain (0D). Then they ask:

- Does the process have real-time flow dashboards that are visible to the operational team? (Yes/partial/no)

- Are there explicit thresholds on the flow metrics, with automatic anomaly detection? (Yes/partial/no)

- Do the teams have a declared power/duty to "stop the line" on critical thresholds? (Yes/partial/no)

- Are the quality gates built-in (at the step) or at the end of the process (downstream)? (Built-in / mixed / downstream)

The overall assessment of Pillar 5 enters as a **qualitative component in the DLI Report**. It does not change the formula of the composite DLI, but it is an explicit column in the report, like the position on the matrix (see Sec. 11.6.1).

**In the Sprint Kaizen (Section 10.5.1), each sprint declares:**

- Where the flow dashboard of the sprint is (link or physical place).

- Which anomaly detection thresholds are active.

- If the sprint introduces new built-in quality gates.

If a sprint cannot answer these three questions, it operates in "blind just-in-time" mode. It tries to accelerate the flow without seeing what the flow does while it accelerates.

**Minimum visibility.** To start, three numbers updated by hand on a visible sheet are enough: throughput time, WIP, throughput. If the case is urgent, the intervention starts together with this minimum visibility.

*A sprint without flow visibility is lean theater. It is like driving faster without looking at the road: sooner or later you go off the road, and when it happens you do not have enough time to react.*

## 9.4 Anti-patterns of Digital Jidoka

Three frequent errors that the DLF identifies explicitly:

- **Status dashboards passed off as flow dashboards.** They show "how many items there are", not "how fast they move". They are not Jidoka: they serve only chase communication.

- **Alert overload (too many notifications) without calibrated thresholds.** These are systems that generate hundreds of notifications a day, and the team ignores 95% of them. It is not anomaly detection, it is noise. Calibrate the thresholds on the baseline of the process, not on the default values of the tool.

- **"Stop the line" that is never exercised.** It is declared as a theoretical right, but nobody exercises it because the business applies pressure. It is worse than the absence of the principle, because it creates the illusion that the capacity to intervene exists.

# 10. The 5 Operating Principles of the DLF

## 10.1 VALUE — Define value from the point of view of the customer

Before any initiative, ask two questions:

- Who is the flow unit? Who goes through the process and receives value from it?

- What is its direct need? And which indirect needs is the process generating?

The final customer or user defines the value, not the technology. If you cannot explain the benefit in one sentence, it is probably muda. Connect each project, tool and process to a measurable outcome (result).

But to define value only as the "outcome of the direct need" is not sufficient. Always add the question: which indirect needs are we generating because the flow is low? Reminder calls, status dashboards, backlog review meetings and escalations are all work generated by low flow. Classify them as muda, not as service.

**Value transfer density.** The resource transfers value when the flow unit *receives* something, not when the resource is busy. The distinction is crucial. A resource at 100% utilization does not imply 100% value transfer: it only means that the resource is working. If the output of that work does not reach the flow unit, it is not value, it is loss. The Flow Ratio of the DLI measures exactly this: the *density* with which the flow unit receives value along its path through the process. It does not measure the speed of the resources.

Operational implication: when you assess the activities of the process (Value Alignment of the DLI, Sec. 11.4), do not ask "is this activity necessary?". Ask "does this activity transfer value to the flow unit now?". Activities that are necessary but do not add value (governance, compliance, audit) remain necessary. Classify them as "necessary non-value", not as "value". Without this precision, the framework gives a false measure of its own flow efficiency.

**Applicable law:** Direct and indirect needs (Pillar 4) + Three sources of inefficiency (Sec. 8.1). For each process, make both explicit before any other analysis.

*Key question: "If we removed this, who would notice and why? And which 'chase' work would disappear if the flow were fast?"*

**Concrete applications.** For each area, follow the flow and ask which chase work it generates. IT Service Delivery: from the ticket to the resolution. How much status communication is generated because the flow is low? Cybersecurity: from detection to response. How many escalations and how many synchronization meetings does a long MTTR (here: Mean Time To Respond, the average time to respond) generate? Software development: from the requirement to the release. How many status update interactions does a slow delivery generate? Training: from the need to the applied competence. How much follow-up is necessary because the transfer of skills is slow? Decision-making: from data collection to the operational decision. How many "alignment" meetings are necessary because the decision is late?

### 10.1.1 Customer proximity

The real need of the customer is almost never the same as the declared need. The customer knows what they want at the moment: a report, a fast answer, a dashboard. But they can rarely express the underlying need: the decision that they must make, the uncertainty that they want to reduce, the risk that they want to control. To access the real need, you need proximity.

**Customer proximity means four concrete things:**

- Go where the customer lives the process, do not ask them in a meeting room. It is the lean gemba walk (the visit to the place of work) applied to digital. Observe the customer while they use the system, while they wait, while they try to understand where their ticket is.

- Observe what they do, do not only listen to what they say. Explicit requests ("I would like a dashboard") are often substitutes for underlying needs ("I would like to know if I need to worry").

- Identify the indirect need that they generate. The number of reminders, escalations and requests for clarification is the most reliable indicator of the gap between expressed need and real need.

- Iterate. The understanding of the need improves with prototypes and MVPs (Minimum Viable Product, the first minimum usable version), not with perfect specifications. Here the risk is the Perfection Trap (Muda #9).

The direct/indirect needs lens of Pillar 4 works only if you apply it with proximity. If you apply it from a desk, it catches only the expressed needs and not the real needs. The difference is enormous. A customer who asks "I would like more status dashboards" expresses an indirect need generated by low flow. A customer who opens several tickets to ask for the status of the same problem shows the real need: the fast closure of the process.

*Proximity is the prerequisite of the direct/indirect needs lens. Without proximity, the lens sees only what is already explicit. And that is almost always the indirect need, not the direct one.*

## 10.2 STREAM — Map the value stream

Value Stream Mapping (VSM), created in manufacturing, applies with the same effectiveness to digital and human processes. Map the end-to-end flow: where does the time go? Where does the money go? Where does the flow stop? Compare the throughput time with the processing time (the time of actual work): how much of the total time is waiting? Make the dependencies visible and map the flow of information, not only of activities.

**Applicable law:** Little's Law (7.1) + Law of Bottlenecks (7.2). For each step of the value stream, measure the average WIP (units in queue + in progress) and the Cycle Time. From these, calculate the expected Throughput Time. Also identify where a queue forms (that is, where the bottleneck is) and where there is idle time downstream.

**Applicable pillar:** The internal customer-supplier chain (Pillar 2). The VSM is not only a map of times and handoffs. For each step, declare who the internal customer is, what you deliver to them and which indirect need you generate in them. This is the normative reading of the VSM.

**Output:** Digital Value Stream Map with times, costs, handoffs, muda and WIP per step. It also contains the identified bottleneck and the signals of qualitative variation. For each step it includes the internal chain matrix (customer / output / indirect need generated).

## 10.3 CLEAN — Eliminate the 9 Digital Muda

Before you add any technology, process or tool, eliminate the muda. The 9 Digital Muda adapt the 7 classic lean wastes to the digital enterprise context. They add two specific muda: Unused Talent and the Perfection Trap.

**Applicable law:** The Three Laws give the diagnosis of structural muda. The bottleneck is throughput muda (it reduces the capacity of the system). High variation amplifies Waiting (muda #2). High WIP makes throughput time longer. When you eliminate the 9 muda, also check if the intervention reduces variation or WIP, or moves the bottleneck.

| **Muda** | **Description** | **Signals** | **Associated indirect need** |
| --- | --- | --- | --- |
| **1. OVERPROCESSING** | Tools and processes more complex than necessary. Reports with 50 KPIs when 5 are enough. Oversized architectures. | "We have always done it this way." Tools that nobody can use at 100%. Processes that require a manual. | Generates requests for clarification, training on complex tools, process documentation. |
| **2. WAITING** | Idle time between decision and action. Multiple approvals. Organizational silos. Unmanaged dependencies. | Throughput time >> processing time. Reminder emails. "I am waiting for them to answer..." | It is the main generator: reminders, status updates, tracking dashboards, escalations. |
| **3. OVERPRODUCTION** | Reports, data, dashboards, output that nobody uses. Meetings that produce nothing. | Automatic reports in the archive. Dashboards with 0 views. Recurring meetings without an agenda. | Indirectly: users ignore the outputs and ask for a "simpler report". |
| **4. DEFECTS** | Rework (work done again) caused by badly designed processes. Repetitive errors. Security incidents from wrong configurations. | "We already fixed it last week." Same errors. Recurring incidents. | Status requests about the fix, apology communications, follow-up. |
| **5. MOTION** | Context switching (continuous change from one activity to another). Unnecessary meetings. Organizational complexity. Time spent looking for information instead of using it. | More than 5 tools open. More than 30% of the time in meetings. "I do not know where to find..." | Typically no: it is muda internal to the team, it does not appear as an indirect need of the external customer. |
| **6. INVENTORY** | Unused software licenses. Accumulated tech debt (technical debt). Endless backlogs. Zombie projects. | Licenses paid and not activated. Backlog > 6 months. Projects without progress for months. | Indirectly: a swollen backlog generates "what is the status of X?" requests. |
| **7. TRANSPORT** | Unnecessary handoffs. Duplication of information between systems. Data copied manually. | Copy and paste between systems. Handoffs > 3 per process. Info in 4 different places. | Multiple handoffs generate status update requests from those who delivered. |
| **8. UNUSED TALENT** | Senior people on repetitive operational work. Skills locked in silos. Ideas that die because "it is not in my scope". | Senior people on junior tasks. "It is not my responsibility." Nobody asks "why do we do it?" | Typically no: it is internal organizational muda. |
| **9. PERFECTION TRAP** | Search for the perfect product instead of the MVP. Features that are always missing. Infinite iterations without real users. Sunk cost fallacy (to continue only because you have already spent). | "Only this feature is missing." Projects > 6 months without a real user. Specifications that change continuously. | Slow releases generate continuous "when does X arrive?" requests and infinite status reviews. |

**Note on the 8th and 9th muda:** Unused Talent is the classic 8th muda of the Western lean school, added to Ohno's original 7. The DLF adapts it to the digital context, where AI risks amplifying it. If you do not free people for high-level thinking, automation produces waste faster. The Perfection Trap is an original muda of the DLF. It comes from an observation: in digital, the feedback cycle is not physical as in manufacturing. You can therefore iterate forever without ever touching reality.

**How to read the "Associated indirect need" column.** The muda with an indirect need are particularly expensive because they generate chase muda: additional work that starts while the primary muda is in progress. **An attack on these muda gives a double dividend: it eliminates the primary muda and makes the resulting chase work disappear.**

## 10.4 FLOW — Optimize, digitize, automate

Intervene on the flow only after you have cleaned (CLEAN principle), and respect Law Zero.

*Golden rule: If the process does not work well manually, automation will only make it a faster disaster.*

**Sequence:** Simplify → Standardize → Automate → Improve

**Applicable law:** All three Laws of Flow (7.1, 7.2, 7.3) become prioritization criteria. The first FLOW intervention attacks, in order of leverage: the bottleneck (increases the throughput of the whole process); the WIP (shortens the throughput time, by Little's Law); variation (makes the throughput predictable and lowers the sensitivity to utilization).

The impact/complexity matrix therefore has one more criterion: between two interventions with equal impact/complexity, start with the one that moves one of these three physical levers. This is guidance: if the context suggests something else, write the reason (Sec. 3.3).

### 10.4.1 Pull system

Once the flow is set up, let the customer pull the value from the previous activity, do not let the supplier push it. It is the structural antidote to Overproduction (Muda #3) and one of the most powerful operational levers of lean.

**What Pull means in digital.**

- **Work on request, not on forecast.** Do not produce features that nobody asked for. Do not open tickets "preventively". Do not start projects because there is free capacity. The trigger is the request of the customer (internal or final), not the availability of the resource.

- **Small batches, frequent releases.** To push large batches to the customer is push. Small and frequent releases, aligned with the consumption of the customer, are pull. The metric is the *batch size* (the size of the batch): the smaller it is, the more the system is pull.

- **Cap on WIP as natural pull.** A system with a cap on WIP works automatically in pull: no new item can enter the step until the next step has pulled one. It is the lean logic of the kanban (a card, today often digital) applied to an enterprise system.

- **Short feedback loops.** Pull requires you to know what the customer is consuming *now*. Without continuous feedback, pull becomes a push based on assumptions, disguised as agile.

**Common Pull anti-patterns in digital:** multi-year roadmaps "pushed" from above without a pull signal from the customer; backlog grooming (review of the backlog) that produces hundreds of items "waiting to be done" independently of the request; development based on requirements collected once and never validated again; "weekly" deploys that are independent of the consumption of the customer.

*Pull is not a technique, it is a change of perspective. The system starts on demand, not on availability. The customer pulls, the supplier does not push.*

### 10.4.2 Standardization

A standard to define standards. Standardization is one of the fundamental devices to reduce process variation. It is therefore a structural precondition to combine high flow and high resource (see Pillar 3 + Efficiency Matrix). Toyota considers it the activity that makes continuous improvement possible: without a starting standard, there is nothing to improve.

**What it means to standardize in digital.**

- **Define the baseline.** A standardized process has an explicit baseline. It says how to do a code review and what a well-formed ticket contains. It says what the template of a Decision Record is and what the standard sequence is for an incident of severity X. Without a baseline, each execution is a separate case, with intrinsic variation at its maximum.

- **The standard is documented and visible.** It is not enough that the standard exists in people's heads: it must be written, accessible and referenced. Examples: a shared runbook (operational procedure), a response playbook, an assessment template.

- **The standard is the base of improvement.** When a team improves a process, it improves it *against the standard* and then updates the standard. Without this cycle, each improvement is personal and does not spread.

- **To standardize ≠ rigidity.** The standard does not prescribe how to do things once and for all. It is the starting point from which you work to improve. The standard of today will be obsolete tomorrow: it is designed to be surpassed. The commitment is to improvement, not to the current standard.

**Where standardization applies in the DLF.**

| **Domain** | **Example of digital standard** |
| --- | --- |
| IT and Digital Service Delivery | Response runbook for each severity; ticket template; standard handoff sequence; standard data ingestion pipeline; observability checklist. |
| Software development | Definition of Ready / of Done; user story template; code review conventions. |
| Cybersecurity | Incident response playbook; standard classification of threats; hardening checklist. |
| Decision-making | Decision Record template; standard RACI matrix (Responsible, Accountable, Consulted, Informed: who does what); escalation sequence. |
| Training | Program template; transfer learning checklist; standard metrics of application. |

**Standardization anti-patterns.** To standardize for control (to prevent deviations) instead of to reduce variation (to free the flow). To write standards so detailed that they become obsolete the next day. To impose standards from above instead of building them with the people who will apply them. To never update the standards, so that they crystallize obsolete practices.

*The standard is the fixed point from which you start to improve. If the organization has no standards, it cannot measure improvements and therefore does not know if it is improving.*

### 10.4.3 Manage the exponential complexity of FLOW

The complexity of applying FLOW can grow exponentially compared with the complexity of the process. For this reason the DLF proposes a structured approach:

**1. Bottleneck-aware prioritization matrix (it takes the bottleneck into account).** Classify each intervention on the flow on two axes: impact on value (low→high) and complexity of intervention (low→high). Start from the quadrant high impact + low complexity (lean quick wins). To choose the candidates, first use Pareto (80-20 rule): a few causes usually generate most of the effect. Additional rule: in the same quadrant, prefer the intervention that moves bottleneck, WIP or variation.

**2. Segmentation of the value stream.** Never optimize the flow of a whole process all at once. Divide the value stream into segments. Optimize one segment at a time, measure, then go to the next. Start from the bottleneck: it is the segment where the intervention will have the most leverage.

**3. AI as a lean accelerator.** Integrate AI only where the process is already clean and the value is clear. Automate what is repetitive, standardized and of low cognitive value. Use it also to open capabilities that are missing today (Sec. 12.4). Use AI to accelerate MVPs, prototypes, requirements, user stories, test cases, but only on processes that are already simplified. Caution: if you put AI downstream of the bottleneck, you move nothing. If you put it ON the bottleneck, and that bottleneck is a repeatable cognitive activity, then you move the throughput.

## 10.5 KAIZEN — Continuous improvement in short cycles

**Improvement is not a project, it is a habit.** The DLF structures Kaizen in sprints of 2 weeks with defined rituals.

**Applicable law:** Each Sprint Kaizen measures the delta on at least one of the three physical metrics of flow: change of the WIP, movement of the bottleneck (eliminated? moved elsewhere? by how much?) or reduction of the perceived variation (qualitative). The composite DLI summarizes, but these are the process physics metrics to keep under control sprint after sprint.

### 10.5.1 Structure of the Sprint Kaizen (2 weeks)

**Opening ritual — Sprint Planning (1h).** Write the goal of the sprint in one sentence. Choose 1-3 concrete interventions with an owner. Define the success metrics before you start. Link the sprint to the DLI (Digital Lean Index) and state which of the three physical levers (bottleneck/WIP/variation) it attacks. State the expected movement on the Efficiency Matrix. Declare the flow dashboard of the sprint and the anomaly detection thresholds (Pillar 5).

**Weekly ritual — Monday Stand-up (15 min).** What was done? What will we do this week? Which blockers and dependencies are there? Update the metrics quickly. Check the flow dashboard: is the flow deviating? Did any thresholds fire? What did they trigger?

**Closing ritual — Sprint Review + Retrospective (1h).** Compare the results with the goals (with data). Collect the lessons learned: what worked, what did not, what we change. Update the DLI. Define the next sprint. Standardize: what from this sprint becomes the new standard? What must be updated in the runbooks/templates?

**Fundamental principle:** slice the elephant. An intervention must not be larger than what a team can complete in 2 weeks. If it is larger, split it.

### 10.5.2 Evolutionary capacity — the third level of improvement

**Three levels of organizational capacity for improvement:**

| **Level** | **What it is** | **How you see it in the DLF** |
| --- | --- | --- |
| **1. Routine production capacity** | The organization can execute the standard process well. People do their work with adequate quality. | Existing process, runbooks followed, outputs produced. It is the starting point of the assessment. |
| **2. Routine learning capacity (kaizen)** | The organization can improve the process. Regular cycles of observation, improvement, standardization. | Sprint Kaizen, retrospectives, DLI sprint after sprint, update of standards. |
| **3. Evolutionary capacity, the capacity to build capacity** | The organization can build its own capacity to improve. It creates the conditions for kaizen to become systemic, autonomous, replicable. | Practitioners who train other practitioners. Pillar 5 (Jidoka) that becomes culture, not ritual. The DLF is no longer applied, but lived. |

The KAIZEN of the DLF does not end at level 2. The final objective is level 3: **"learn to fish, do not catch the biggest fish"**. The measure of the success of the DLF is not how many sprints it produces or how much the DLI goes up. It is whether the organization becomes able to improve by itself, with no more need for an external practitioner or for an explicit framework to apply.

Operationally, this changes the role of the DLF practitioner over time. At the start, the practitioner *guides* the assessment, *leads* the sprints, *measures* the DLI. As the organization absorbs the framework, the practitioner *trains* other internal people to lead it and *steps aside*. Finally, the practitioner *measures only if the organization continues to improve without their intervention*. When this happens, the DLF has reached level 3.

*The final success of the framework is its own obsolescence. It is not a paradox, it is a consequence. If the framework is alive in the organization, the organization no longer needs to apply it as an external framework: it has embodied it. It is the only way in which lean thinking is really alive.*

# 11. Digital Lean Index (DLI)

The Digital Lean Index is a composite index that measures the "lean health" of a process or of an organization. It is the baseline from which you start and the KPI that measures progress sprint after sprint.

## 11.1 The 4 dimensions of the DLI

| **Dimension** | **What it measures** | **How to calculate it** | **Range** |
| --- | --- | --- | --- |
| **Waste Score** | How many of the 9 muda are present and with what intensity | Assessment of each muda (0=absent, 1=minor, 2=moderate, 3=severe). Sum of the 9 scores. | 0 (clean) → 27 (critical) |
| **Flow Ratio** | How much of the throughput time is actual work vs. waiting | Actual work time / Total time of the end-to-end process × 100 | 0% → 100% (ideal) |
| **Complexity Score** | Number of tools, handoffs, approvals, dependencies in the process | Weighted count: tools ×1 + handoffs ×2 + approval levels ×3 + external dependencies ×2 | 0 (simple) → unlimited |
| **Value Alignment** | How much each activity is connected to a measurable outcome for the customer/user | % of activities in the process with a direct connection to a defined value outcome | 0% → 100% (ideal) |

## 11.2 Calculation of the composite DLI

The composite DLI summarizes the 4 dimensions in a single score on a 0–100 scale.

**DLI = (Normalized Waste Score × 0.30) + (Flow Ratio × 0.30) + (Inverse normalized Complexity Score × 0.20) + (Value Alignment × 0.20)**

Where:

- **Normalized Waste Score:** (1 – Waste Score / 27) × 100. The lower the Waste Score, the higher the score.

- **Inverse normalized Complexity Score:** define a reference benchmark for the type of process (e.g. max 50 points for a standard IT process), then calculate: (1 – Score / Benchmark) × 100. If the Score is higher than the Benchmark, the result is 0. Use the same Benchmark in every recalculation. Otherwise the results cannot be compared.

## 11.3 Interpretation

The thresholds steer, they do not decide. Two processes with the same DLI can need opposite actions: read the four dimensions, the reachable frontier and the context. Near a threshold, the direction is more important than the number.

| **DLI Range** | **Status** | **Typical action** |
| --- | --- | --- |
| **0–30** | Critical — systemic muda, blocked flow | Urgent intervention. Sprint Kaizen focused on quick wins. |
| **31–55** | Struggling — significant muda, partial flow | Complete assessment of the 9 muda. Remediation plan. |
| **56–75** | In progress — visible improvements, room for optimization | Continuous kaizen. Focus on FLOW and Value Alignment. |
| **76–100** | Excellent — lean process, clear value, minimum waste | Maintenance and innovation. Sharing as a best practice. |

## 11.4 Quantitative assessment of the DLI

In addition to the qualitative assessment (0-3 for each muda), the DLI includes concrete quantitative metrics for each dimension. These metrics make the DLI measurable, comparable over time and defensible in front of stakeholders.

**Waste Score - Quantitative metrics for each muda:** for each muda, add at least one measurable metric to the qualitative assessment (0-3). Examples: Overprocessing = number of steps in the process vs. value-adding steps; Waiting = % of throughput time in waiting vs. in processing; Overproduction = % of reports/dashboards with zero views in 30 days; Defects = rework rate (% of tasks reopened within 7 days); Motion = hours/week in meetings vs. hours in productive work; Inventory = % of active vs. paid software licenses, average age of the backlog; Transport = number of handoffs for each end-to-end process; Unused Talent = % of senior time on operational vs. strategic tasks; Perfection Trap = number of releases in the last 90 days, average time from the first commit to the first real user.

**Flow Ratio - Operational calculation:** measure the end-to-end throughput time of the process (from the trigger, the event that starts it, to the conclusion). Break it down into actual work time (processing time) and waiting/queue time (waiting time). Flow Ratio = processing time / throughput time × 100. By convention, count all the actual work, also the work that does not add value: you read the work that does not add value in the Value Alignment and in the Waste Score. Example: an incident response process has a throughput time of 8 hours. Of these, 2 hours are actual work and 6 hours are waiting (escalations, approvals, handoffs). Flow Ratio = 2/8 = 25%. Objective: increase it compared to the baseline by eliminating the waits. There is no threshold that is the same for all: choose the target based on the process and on the reachable frontier.

**Complexity Score - Weighted calculation:** count the elements of complexity: (number of tools involved × 1) + (number of handoffs × 2) + (approval levels × 3) + (external dependencies × 2). Example: a process with 6 tools, 4 handoffs, 3 approval levels and 2 external dependencies = 6 + 8 + 9 + 4 = 27. Suggested benchmarks: simple process < 15, medium process 15-30, complex process > 30. Normalization: (1 – Score / Benchmark max) × 100, with a minimum of 0.

**Value Alignment - Operational calculation:** classify each activity of the process as one of three types. Type A: connected directly to a value outcome for the customer/user. Type B: necessary but not value-adding (compliance, governance). Type C: not value-adding and not necessary (pure muda). Value Alignment = (type A activities / total activities) × 100. Example: a process with 20 activities, of which 8 are type A, 7 type B, 5 type C. Value Alignment = 8/20 = 40%. Type C activities are immediate candidates for elimination.

## 11.5 The three flow physics metrics

In addition to the 4 dimensions of the DLI, the framework introduces three more metrics of flow physics. The practitioner collects them in the Value Stream Map (Step 2 of the assessment) and uses them to guide the intervention plan (Step 5):

| **Metric** | **What it measures** | **How to collect it** | **Nature** |
| --- | --- | --- | --- |
| **WIP per step** | Flow units in the queue or in processing at the same time for each step | Count by observation at the time of the assessment | Quantitative |
| **Bottleneck identified** | Which step is the bottleneck of the process | Observation of incoming queues + idle time after the step | Qualitative, by observation |
| **Perceived variation** | How much the arrival times and the processing times vary | Structured questions ("are the times stable or do they vary?", "are the arrivals predictable or in peaks?") | Qualitative, declared |

These three metrics are not part of the calculation of the composite DLI (the formula does not change), but:

- They guide the intervention plan (Step 5): normally the first intervention of the next sprint attacks bottleneck, WIP or variation, in this order of priority. If the flow dashboard is missing, introduce it first (see 11.7).

- They become Sprint Kaizen metrics: each sprint declares on which of the three physical levers it acts and measures the delta at closure.

- They explain the DLI results: if the Flow Ratio is low, the three metrics explain why: tight bottleneck, high WIP, high variation.

- They determine the reachable frontier in the Efficiency Matrix (see 7.5.2): the qualitative variation observed is the key parameter that limits the accessible strategic space.

## 11.6 Positioning layer on the Efficiency Matrix

The composite DLI measures the "lean health" of the process on a 0-100 scale. The Efficiency Matrix (Pillar 3, Section 7.5) positions the process on the two independent axes flow × resource. They are complementary tools. The DLI says how lean you are in the 4 dimensions. The matrix says where you are today and where you want to go.

### 11.6.1 What the DLI Report contains

In addition to the composite DLI and the metrics of the dimensions, the Report contains a strategic positioning layer and a flow visibility layer:

| **Element** | **What it contains** |
| --- | --- |
| **Current position on the matrix** | Quadrant (Desert/Islands/Ocean/Perfect State) + qualitative high/low assessment on both axes. |
| **Target quadrant** | Declared by management in Step 0B of the assessment (the strategic "ambition": operational strategy, not business strategy, see Sec. 7.5.4). If it is provisional, it must be confirmed before you choose the actions. |
| **Movement vector** | From the current quadrant to the target quadrant. It shows the nature of the change required. |
| **Reachable frontier** | Given the level of qualitative variation observed, the ceiling that is realistically reachable in the target quadrant. E.g.: "High variation → Perfect State not accessible; the realistic top of the Ocean is qualitatively around 65/100." |
| **Interpreted DLI** | Composite DLI (number 0-100) read as a % of the reachable frontier, not as a % of the theoretical ideal. E.g.: "DLI 56 on frontier 75 → 75% of the realistic frontier." |
| **Matrix-aware actions** (consistent with the matrix) | Concrete guidance produced by the pair (current, target) — see the table in Section 7.5.5 and 11.7. |
| **Flow visibility (Pillar 5)** | Qualitative Digital Jidoka assessment: presence/absence of real-time flow dashboards, anomaly detection with thresholds, power to stop the line, built-in quality gates. Expressed as a qualitative component of the Report (it is not part of the formula of the composite DLI). |
| **Dominant source of inefficiency** | Which of the three sources (long throughput time / high WIP / many restarts) generates most of the muda observed. A causal reading that guides Step 5 toward the source, not only toward the symptoms. |

*The DLI is a general thermometer. The matrix is the strategic dial. The three flow physics metrics explain the mechanical cause. The Jidoka layer says if the process is observable while it operates. The three sources of inefficiency say where to intervene. Together they say where you are, where you want to go and what holds you back.*

## 11.7 The actions in Step 5

**Step 5 of the DLI Assessment (intervention plan) produces these elements:**

- The 3 priority actions on the 9 muda, chosen with Pareto (80-20 rule) among the causes with the largest effect.

- The physical flow lever impacted by the first action: bottleneck → WIP → variation.

- The matrix-aware actions, based on the quadrant transition.

- The source-aware actions (on the source of inefficiency). Identify the dominant source (long throughput time / high WIP / many restarts). Give priority to the interventions that act on the source, not only on the symptoms.

- The Jidoka-aware actions (on flow visibility): each sprint has a flow dashboard and at least one active anomaly detection threshold. If they are missing, normally the first action of the sprint is to introduce them. If the case is urgent, minimum visibility is enough (Sec. 9.3).

- The actions on the warnings of Step 2 (Method, Root cause): if a warning is raised, at least one of the three interventions acts on its cause.

- The declaration of the reachable frontier as the realistic ceiling of the DLI in the target quadrant.

**How these criteria combine.** They are not seven separate obligations. A single intervention can meet more than one criterion. Use them in this order:

1. **See.** Check that the minimum flow visibility exists.
2. **Choose.** With Pareto, find the few causes that have the most weight. Add the serious risks, even if they are rare.
3. **Order.** Start from the bottleneck, then WIP, then variation.
4. **Compare.** Between two similar interventions, prefer the one that acts on the dominant source, is consistent with the target quadrant and eliminates a muda with an indirect need.
5. **Reason.** Ask: "What do we know about this case that the criteria do not say?". The answer can change the order: write the reason.

# 12. Application by Domain

The DLF applies to 4 specialist operational tracks (12.1-12.4) and to 1 transversal layer of orchestration (12.5). The tracks are day-to-day specialist work areas (daily work). Use the transversal layer when an end-to-end initiative crosses more than one track. The structure (Law Zero, Internal customer-supplier chain, Needs, VALUE/STREAM/CLEAN/FLOW/KAIZEN) is the same for all: the content applied changes.

***Scope note: today the DLF focuses on these 4 + 1. The next versions will extend to other operational tracks and transversal layers.***

## 12.1 IT and Digital Service Delivery

**Law Zero:** start from the need of the service user, not from the feature of the ITSM (IT Service Management) tool. An incident response that starts from the tool produces irrelevant technical SLAs. One that starts from the need produces the SLAs of the customer.

**Internal customer-supplier chain:** L1 triage (first level of support) → L2 verification → L3 specialist → vendor/HQ (headquarters) → closure. Each step is the customer of the previous one. A ticket with too little detail in L1 loads L2 with rework. A saturated L2 loads L3 with escalations that should not occur. An L3 without authorization loads the vendor with avoidable calls. For data: data ingestion → cleansing → modeling → BI (Business Intelligence) → consumption. A poor ingestion spreads muda along the whole pipeline.

**Needs:** the direct need is the service delivered within the SLA, with adequate data quality. The indirect needs generated by a low Flow Ratio are: user reminders, manual reassignments, sync meetings for complex tickets, escalations to management, status communications. For data: manual validations, reconciliations, "data quality reports" generated after the fact.

**VALUE:** the service (or the data) delivered at the right time, in the right state, to the right user. Not "the ticket closed" but "the problem solved"; not "the data available" but "the reliable data on which people decide".

**STREAM:** map the flow from the moment when the user opens the ticket (or requests the data) to the moment when they get the service. Identify the bottleneck: usually it is a saturated L2, a vendor in a different time zone or a single person who validates the data. Identify the bounces between levels: they are the clearest signal of a broken customer-supplier chain.

**CLEAN:** eliminate duplicate tickets, automatic escalations out of control, tools that overlap, "status reports" that exist only because the service is slow. For data: eliminate dead pipelines, duplicate datasets, unused dashboards (the Perfection Trap of the "perfect dashboards" that nobody opens).

**FLOW:** check the WIP in the support levels and automate the responses to recurring patterns. For data: use data contracts (agreements on the format and quality of data) that reduce variation upstream. Integrate observability into the data layer. This is Pillar 5 (Digital Jidoka) applied to data: automatic anomaly detection and stop-the-line on the pipelines that produce corrupted data.

**KAIZEN:** hold retrospectives by ticket class (not by single ticket) and retrospectives on the critical datasets (what changed, what must be eliminated). Each Sprint Kaizen addresses a dominant muda.

## 12.2 Cybersecurity

**Law Zero:** start from the business risk, not from the vendor catalog.

**Internal customer-supplier chain:** detection → triage → analysis → containment → eradication → recovery. Each step has an internal customer (the next step) that inherits the choices of the previous one. A poor triage loads the analysis with rework. An imperfect containment forces the eradication to go back.

**Needs:** the direct need is the protection of a specific business process. The indirect needs generated by a long MTTR (here: Mean Time To Restore, the average time to restore) are significant: status reports to executives, crisis management meetings, internal and external communications, incident status dashboards. All this is work generated by the low flow of the incident response.

**VALUE:** protect the business, do not buy tools. The question is: "Which business risk are we mitigating?", not "Which product must we buy?"

**STREAM:** map the end-to-end security flow. Where is time lost? Where are the critical handoffs? Where is the bottleneck? Often it is the approval level for the response actions, or a single SME (Subject Matter Expert) who is necessary for every decision.

**CLEAN:** eliminate redundant tools, alert noise (useless notifications), compliance processes that are ends in themselves. Eliminate the Perfection Trap in the BC/DR (Business Continuity / Disaster Recovery) plans that never reach the final version.

**FLOW:** automate detection and response where the process is mature. Use AI for triage and correlation, but only on processes that are already clean. Attack the bottleneck (usually: centralized decision authority) before everything else. Apply Digital Jidoka: operations is authorized to stop the line on threats with unambiguous indicators, without an escalation to L3 for each action. Examples of indicators: URL reputation, hash IOC (Indicator of Compromise, a trace of a compromise), sender domain in threat intel.

**KAIZEN:** use the incident review as the engine of continuous improvement. Each incident is a learning opportunity, not only a problem to close.

## 12.3 Leadership & People

**Law Zero:** start from the organizational need. Do not start from the e-learning platform, from the training catalog or from the organizational model in fashion. Technology is always subordinate to the human process.

**Internal customer-supplier chain:** organizational need → design → delivery → application in the field → coaching → impact measurement. In decision-making: input collection → analysis → proposal → decision → communication → implementation. Each step is the customer of the previous one. A poor design generates a difficult delivery, which generates a low application. A poor input collection generates weak proposals, which generate postponed decisions.

**Needs:** the direct need is the applicable competence or the effective decision. The indirect needs from ineffective training are: follow-up calls, reinforcement, individual coaching for those who did not apply it. The indirect needs from a slow decision flow are: "alignment" meetings, escalations, ad hoc committees, task forces on decisions that should be routine.

**VALUE:** skills applied (not classroom hours) + decisions made in time (not alignment meetings). The metric is the behavior that changed and the decision that produced an outcome, not the certificate obtained or the slide presented.

**STREAM:** map two separate flows. For training: from the operational need to the applied competence. For the decision: from data collection to the operational decision. Identify the bottlenecks. Often they are: no immediate opportunities to apply the skill after the training; decision authority concentrated in a single role; a ritual (monthly board) for decisions that are needed every week.

**CLEAN:** eliminate generic training, content without context, useless assessments. Eliminate the Perfection Trap in the "perfect" program that never starts. Eliminate organizational rituals without a purpose, meetings without decisions, redundant approval processes, structures that create silos. Free the Unused Talent (muda #8).

**FLOW:** use micro-learning, in-context coaching (during work), continuous feedback loops. Train by process, not by product. Keep the WIP low: few concurrent training initiatives, really absorbed. For decisions: use cross-functional teams oriented to the end-to-end process and light but effective rituals. Distribute the decision rights (the power to decide) where possible.

**KAIZEN:** measure the impact on behavior and on results, not the satisfaction with the course. Run culture change sprints of 2 weeks, one behavior at a time. Use structured feedback, not surveys.

## 12.4 AI Adoption

**Law Zero:** do not start from AI to look for a problem to solve. Start from the process, identify the muda, simplify, and only then assess if AI accelerates. If the goal is a new opportunity, start from what you want to make possible and design the simple process from the beginning. For AI, Law Zero applies in its strictest version. In fact, AI that is applied badly produces results that look like a success (output produced, visible automation), while it amplifies the underlying complexity.

**Exception: adoption in debt.** Sometimes an event forces you to move before you are ready: competitors advance, a key person leaves, a supplier closes. You accept initial debt and inefficiency, if they cost less than waiting. You need a proven event, a what-if that justifies the debt, a limited scope, a budget, the signature of top management and a payback plan with deadlines. The person who signs is not the person who proposes. For the riskiest waivers, you need a decision body that accepts the risk in writing and starts strict monitoring of performance and payback. Laws, contracts and the rights of people are never waived. Law Zero is not canceled: it is postponed, with a date, and it is the first debt to repay (AI Readiness Assessment, Steps 9 and 10).

**Internal customer-supplier chain:** data → preprocessing → model → output → human validation → operational use. Each step is the customer of the previous one. Dirty data (step 1) generates a cascade of indirect needs along the whole chain. They are manual validation, exception management, continuous training for users who learn "not to trust AI".

**Needs:** the direct need is time saved, decision quality or a capacity that is missing today. The indirect needs generated by an AI that is implemented badly are: manual validation of the outputs, continuous training for users, exception management. It can be more work than before. In adoption in debt, some indirect needs help to sustain the start: accept them only with an owner, a cost and an end date.

**VALUE:** AI accelerates processes and opens new opportunities. You read the value on three levers:

- **Efficiency:** same result with less waiting, fewer errors and fewer resources.
- **Profitability:** higher margin, or processes that become profitable again.
- **Productivity:** more value results with the same team.

Add to these the ethical optimization of costs: the time that is freed is used to reskill people, not to eliminate them (reskill, not kill). It is not a brake: it is a part of the adoption plan, with new roles, budget and dates. If the work is outsourced, plan the exit from the supplier. The measures of hours saved, decision quality and cognitive load stay valid. Not "we have AI" but "AI produces this measurable result on this specific process".

**STREAM:** look for the opportunities in four points:

- **Work with low cognitive value:** where people spend time on repetitive activities.
- **Things that we cannot do today:** where we would like to offer or do something, but capacity, time or skills are missing.
- **Untapped potential:** where the demand exists, but scalability or efficiency problems stop us.
- **Unprofitable processes:** where internal waste consumes the margin. Here, remove the waste first, then assess AI.

For each point, ask yourself which limit stops the result. If the process exists, the limit is the bottleneck: if AI does not act there, it does not move the throughput. If the process is new, the limit is what makes it impossible today.

**CLEAN:** eliminate dirty data and broken processes before you automate. AI on dirty data or broken processes produces dirty results faster. Be careful of AI washing (AI for show): AI projects whose real value is to be able to say "we have AI", not to produce measurable outcomes.

**FLOW:** choose the path based on the purpose:

- **Accelerate a process:** simplify, put AI on the bottleneck, measure the flow. This also applies to tech and digital delivery: MVPs, prototypes, requirements, user stories, test cases.
- **Open an opportunity:** design the new process to be simple from the start, launch an exploratory pilot with a time limit, then scale.
- **Recover an unprofitable process:** remove the waste, recalculate the margin, then assess AI on what remains.

Among several candidates, start from the few with the largest effect (Pareto). The maximum lever is AI on the bottleneck, if the bottleneck activity is cognitive and repeatable. Apply Pillar 5 (Digital Jidoka): real-time monitoring of the AI output, anomaly detection on the quality of the answers, automatic stop-the-line when the output deviates from the expected patterns. Declare the roles of the human in the loop and the andon with which AI calls them (Sec. 9.1). Keep rules and memory outside the model and the tool, in open formats: in this way you can change one or the other.

**KAIZEN:** measure the real impact of AI on concrete metrics and its contribution to the DLI: DLI after the adoption minus DLI before. The DLI formula does not change. Always read the components: near perfection the index becomes asymptotic and moves little. Iterate every 2 weeks.

## 12.5 Digital Transformation Programs

This section is structurally different from the 4 previous ones. Sections 12.1-12.4 describe how to apply the DLF to a day-to-day specialist work area. This one describes how to apply it to an end-to-end initiative that crosses several work areas at the same time.

**Law Zero:** start from the business process to transform, not from the software demo or from the target architecture. The value is in the transformed process that produces a better business outcome, not in the technology put into production.

**Internal customer-supplier chain:** business needs → product → engineering → QA (Quality Assurance) → operations → customer. Each team is the customer of the previous one. The PO is the customer of the business; engineering is the customer of the PO; QA is the customer of engineering; operations is the customer of QA. Imprecise specifications spread bad quality along the whole chain, in the form of indirect needs (redeliveries, clarifications, escalations, cross-team sync meetings).

**Needs:** the direct need is the business outcome of the transformed process (e.g. cycle time -50%, conversion rate +30%, adoption of the new process at 90 days). The indirect needs generated by a slow program are: status meetings, program dashboards, escalations to the steering committee, communications about delays, "war rooms" on critical deliverables.

**VALUE:** the value is the business outcome, not the IT deliverables (the products delivered). Measure it in the impact on the final customer and on the business, not in the features released or in the systems put into production.

**STREAM:** map the flow of digital value from strategy to execution, across the 4 operational tracks involved. The transversal layer is the only point of view with an end-to-end and cross-track vision. Identify the bottleneck of the program: it can be in any track (code review, security approval, deployment window, change management, team training).

**CLEAN:** eliminate tech debt, overlapping tools, zombie projects, the Perfection Trap in endless specifications, "alignment" meetings that do not produce a decision. If you have already digitized and the digital process is broken: do remediation (correction) with Path B of Law Zero. If you are launching a new process: apply Law Zero upstream, before you choose the technology.

**FLOW:** use incremental releases, MVPs, feedback from the field. Use the prioritization matrix and the segmentation of the value stream. The WIP cap (number of concurrent initiatives in the program) is one of the most powerful and least used levers. Orchestrate the 4 tracks involved in an explicit way. Each track has its own sub-DLI. The program has a composite DLI weighted on the value of the business outcome.

**KAIZEN:** hold the sprint review with the business stakeholders, not only with IT. Hold the retrospective of the whole program, not only of the single tracks. Each program is an opportunity for transversal learning that feeds the 4 specialist tracks (cross-track lessons learned).

**When to use the transversal layer:** maybe you are asking yourself "do I apply the DLF to IT and Digital Service Delivery or to Digital Transformation Programs?". Ask yourself this question: is my work area the management of the service in operation, or is it an end-to-end transformation with a target business outcome? If it is the first → operational track. If it is the second → transversal layer. Often a transformation program, once completed, leaves behind an operational service. From that moment, the service lives in its operational track.

# 13. The DNA of the Framework: The 5 Superpowers of the Digital Lean Practitioner

The Digital Lean Framework is not only a set of tools: it is a way of thinking. Each way of thinking has its founding capacities. These five capacities distinguish a Digital Lean practitioner from a traditional consultant.

The superpowers are distinct from the 4 Cultural Values (Section 4). The 4 values are what the framework requires from the organization. The 5 superpowers are what the practitioner brings as a person. The values are structural, the superpowers are individual.

## 13.1 Passive Listening — Augmented Perception

Do not listen: absorb. The radar is always on. It picks up signals, micro-expressions, changes. Sometimes you know things that nobody has ever told you directly: you have simply breathed them in.

**It feeds the VALUE principle**: understand what really matters before people tell you. It is also the capacity to detect the indirect needs that nobody calls by that name and to apply proximity in a natural way.

*The shadow: deep listening wears you out. The mature superpower is to learn to filter.*

## 13.2 Experience Transfer — Cross-Pollination

Each experience, in sport, in personal life or at work, becomes an operational metaphor. The climb teaches patience. The wind teaches adaptation. Fatigue teaches you to challenge limits.

**It feeds the CLEAN principle**: the weapon against "business as usual" (the "we have always done it this way"). It brings patterns from one domain to another.

*The shadow: when each experience becomes a lesson, the risk is to read too much into it. Sometimes you only need to pedal.*

## 13.3 Instant Connections — Transversal Problem Solving

When someone brings a new problem, the connections form: experiences, ideas, intuitions that seem disconnected and that suddenly link together.

**It feeds the STREAM principle**: see the flow, the dependencies, the bottlenecks. The practitioner is not an expert in everything, but connects things to each other.

*The shadow: when the mind runs too fast, the risk is to skip listening.*

## 13.4 Systems Thinking — The Whole Picture

See the organization as a system of interconnected systems, not as separate silos. Understand that an intervention at one point has cascade effects on other points. Read the dynamics between teams, processes, technologies and people as a single flow.

**It feeds the STREAM principle at macro level and Pillar 2 (internal customer-supplier chain)**: the digital team is the only actor with a cross-functional and end-to-end vision. This is its unique value. It is also the superpower necessary to recognize that when you solve a bottleneck, the constraint moves to another point.

*The shadow: the risk of paralysis from complexity, that is, to want to understand everything before you act.*

## 13.5 Radical Simplification — The Courage to Subtract

The courage to remove, to say "this is not needed", to challenge the status quo. The superpower that goes most against the trend: in a world that adds, subtract. In a world that complicates, clean.

**It feeds the CLEAN principle**: it is the operational engine of waste elimination.

*The shadow: the risk of oversimplifying, of cutting what you do not understand yet.*

### Superpowers and Antifragility

Each superpower has its shadow. The greater the strength, the greater the shadow that it casts. But it is precisely when you learn to recognize these nuances that the superpowers become mature. The point is not to choose between the strength and the shadow, but to let them live together. When you accept that your strength includes your imperfections, you discover that true power is not control, but balance.

***If we can't accept limitations, then we're no better than the bad guys. — Iron Man***

# 14. The Digital Lean phrases

*If you automate disorder, you only get faster disorder.*

*I do not sell you another tool. I remove the ones that you do not need and I make the right ones work.*

*The best disaster recovery plan is not to need one. I simplify first, I protect later.*

*Do not start from technology to shape the process. Start from the process to choose the technology.*

*You do not need the perfect idea. You need the right idea, executed well, measured honestly, improved continuously.*

*The true superpower is to slow down, even when you already know where you are going.*

*The more things you have in progress at the same time, the more slowly each single thing comes out.*

*The bottleneck governs the system. Everything else is suboptimization.*

*When the flow is fast, the indirect needs disappear.*

*Lean is methodology, not a set of tools. It is a means, not an end.*

*Each step is the customer of the previous one and the supplier of the next one. The need travels backward along the chain.*

*The Desert is the only quadrant that nobody chooses deliberately.*

*The efficiency frontier is curved, and variation flattens it. The Perfect State is a benchmark, not a destination.*

*Less complexity, more results.*

*— Digital Lean Framework, v2.5*

# Full glossary

*Annotated index of the operational terms of the Digital Lean Framework. For each entry, the table shows the section that covers the concept in depth.*

| **Term** | **Definition** | **Section** |
| --- | --- | --- |
| **Andon (digital)** | Visual signal, sound signal or notification when an anomaly emerges from the flow metrics. Automatic anomaly detection with explicit thresholds. | 9.1 |
| **Direct need** | The "hard" value that the customer/user really wants: diagnosis, restored access, applicable competence, working feature. | 8 |
| **Indirect need** | "Soft" value generated by waiting or by low flow: status, reassurance, escalation, follow-up. It is not value, it is a symptom. | 8 |
| **Bottleneck** | The process step with the minimum capacity. It governs the throughput of the whole process. | 7.2 |
| **Evolutionary capacity** | Third level of improvement: the organization builds its own capacity to improve itself, without an external practitioner. | 10.5.2 |
| **Internal customer-supplier chain** | Each sub-phase of the process is the customer of the previous one and the supplier of the next one. The need travels backward along the chain. | 6 (Pillar 2) |
| **Service communication** | Response to a real need of the customer. Value only if it does not replace the correction of the process. | 4.2 |
| **Chase communication** | Communication generated by low flow (status, escalation, status dashboards). It is muda. | 4.2 |
| **Ritual communication** | Communication at a regular cadence, predictable, with a declared purpose (sprint planning, retrospective). Value. | 4.2 |
| **Structured communication** | Formalized and tracked communication (Decision Record, VSM, DLI Report). Value. | 4.2 |
| **Complexity Score** | One of the four dimensions of the DLI: weighted number of tools, handoffs, approvals, dependencies. | 11.1 |
| **Cycle Time** | Average interval between two completed units, in a step or in the process. It is not the processing time of a single unit. Component of Little's Law. | 7.1 |
| **Desert** | Quadrant of the matrix: low flow + low resource. The only one that is never chosen deliberately. | 7.5 |
| **DLI — Digital Lean Index** | Composite 0-100 index of the "lean health" of the process. Baseline and KPI of progress. | 11 |
| **DNA of the practitioner** | The 5 superpowers that distinguish a Digital Lean practitioner: passive listening, experience transfer, instant connections, systems thinking, radical simplification. | 13 |
| **Flow efficiency** | How fast the value goes through the process from the point of view of the flow unit. | 7.5 |
| **Flow Ratio** | One of the four dimensions of the DLI: actual work time / total time of the end-to-end process. | 11.1 |
| **Efficiency frontier** | The curve that limits the accessible strategic space on the matrix. Flattened by variation. | 7.5 |
| **Guidance** | Rule that guides: threshold, priority, level, verdict. You can choose differently, if you write the fact, the reason, the accepted risk and the review signal. | 3.3 |
| **Islands** | Quadrant of the matrix: low flow + high resource. Low-cost models where the queue is part of the product. | 7.5 |
| **Digital Jidoka** | Pillar 5: make the state of the flow visible, identify the deviations, trigger the intervention. Visual management, andon, stop-the-line, built-in quality. | 9 (Pillar 5) |
| **Kaizen** | Continuous improvement in small steps. In the DLF, 2-week sprints with fixed rituals. Each sprint declares the physical lever that it moves. | 10.5 |
| **Lean Test** | Three questions against lean theater to ask periodically: orphan tool, cosmetic method, strategy adrift. | 3.6 |
| **Law of Bottlenecks** | Second law of flow: the throughput of the whole process is the same as the throughput of the slowest sub-process. | 7.2 |
| **Law of the Effects of Variation** | Third law of flow: variation lowers the efficiency frontier. The more variation, the more the flow×resource curve flattens. | 7.3 |
| **Little's Law** | First law of flow: Throughput Time = WIP × Cycle Time. To shorten the Throughput Time, reduce the WIP. | 7.1 |
| **Law Zero** | Process before technology. Workflow with three paths: A (not digitized), B (remediation), C (human processes). | 5 (Pillar 1) |
| **Direct/indirect needs lens** | Fundamental diagnostic tool (Pillar 4): what the flow must really carry and what is chase work. | 8 |
| **Efficiency Matrix** | The four quadrants given by the flow × resource axes: Desert, Islands, Ocean, Perfect State. | 7.5 |
| **Shared method** | Formula, definitions, scales and evidence. It stays the same in every case, so that the results can be compared. | 3.3 |
| **MTTR** | Acronym with more than one meaning: mean time to respond (Respond) or to restore (Restore). The meaning depends on the process: always declare it. | 10.1, 12.2 |
| **Muda** | Waste. Activity that consumes resources without producing value. The DLF codifies 9 digital muda. | 10.3 |
| **9 Digital Muda** | Overprocessing, Waiting, Overproduction, Defects, Motion, Inventory, Transport, Unused Talent, Perfection Trap. | 10.3 |
| **Ocean** | Quadrant of the matrix: high flow + medium/low resource. Lean flow models where the customer pays for speed. | 7.5 |
| **Pareto (80-20)** | A few causes usually generate most of the effect. It helps you to choose the causes to address. It is guidance, not a fixed threshold. | 11.7 |
| **Path A / B / C** | The three operational paths of Law Zero: A process not digitized; B remediation of a process already digitized; C human and organizational processes. | 5.1 |
| **Perfection Trap** | 9th digital muda, original to the DLF: search for perfection that blocks the releases and prevents feedback from the field. | 10.3 |
| **Pillar** | One of the five conceptual foundations of the framework. The pillars say how the process is made and how it behaves. | 2.1, 5-9 |
| **Practitioner** | The person who applies the DLF: conducts assessments, facilitates sprints, applies Law Zero, does the Lean Test. | 2.3, 13 |
| **Customer proximity** | Sub-principle of VALUE: stay close, physically or through experience, to those who receive value, because you understand the real value by live observation, not by remote research. | 10.1.1 |
| **Pull system** | Antidote to overproduction: the customer pulls the value, the supplier does not push. Work on request, small batches, WIP cap, short feedback. | 10.4.1 |
| **Resource efficiency** | How much the resources of the process are used. The lean paradox: to maximize it makes the flow worse. | 7.5 |
| **Sprint Kaizen** | The basic cycle of KAIZEN in the DLF: it lasts 2 weeks, with planning, weekly stand-up, review + retrospective. | 10.5.1 |
| **Standardization** | Sub-principle of FLOW: define the explicit baseline of the process as a starting point for improvement, not as a cage. | 10.4.2 |
| **Perfect State** | High-high quadrant of the matrix. Theoretical asymptote, never fully reached because variation does not go to zero. | 7.5 |
| **Digital stop-the-line** | Explicit power to block the delivery when a critical threshold is exceeded. Jidoka device. | 9.1 |
| **Tool / Method / Strategy / Value** | The four levels of lean. Vertical consistency: values → strategy → method → tool. To confuse them is the source of lean theater. | 3.2, 3.4 |
| **Communication taxonomy** | The four categories of lean communication: ritual and structured (value), service (value only if it does not replace the correction of the process), chase (muda). | 4.2 |
| **Lean theater** | Application of the rituals and tools without the principles and values that justify them. The three types: orphan tool, cosmetic method, strategy adrift. | 3.6 |
| **Throughput Time** | Time that a flow unit takes to go through the process end-to-end. = WIP × Cycle Time (Little). | 7.1 |
| **Three sources of inefficiency** | Causal reading of the paradox: long throughput time, too many flow units in process, too many restarts/handoffs. | 8.1 |
| **Three Laws of Flow** | Little, Bottlenecks, Effects of Variation. The physics of the process, independent of technology. | 7 (Pillar 3) |
| **Flow unit** | Who or what goes through the process and receives value from it: patient, ticket, request, decision. Never the tool or the output. | 2.1, Step 0A |
| **VALUE / STREAM / CLEAN / FLOW / KAIZEN** | The five operating principles of the DLF. In this order: define value, map the flow, eliminate muda, optimize the flow, improve continuously. | 10 |
| **Value Alignment** | One of the four dimensions of the DLI: % of activities of the process connected to a defined value outcome. | 11.1 |
| **Value Stream Mapping (VSM)** | Map of the end-to-end flow with times, handoffs, muda. In the DLF it includes the internal customer-supplier chain for each step. | 10.2 |
| **Variation** | Oscillation of the process. It flattens the efficiency frontier (Law of the Effects of Variation). You reduce it with standardization and smoothing (leveling) of the arrivals. | 7.3 |
| **Constraint** | Rule that is never waived: laws, contracts, rights of people. | 3.3 |
| **Waste Score** | One of the four dimensions of the DLI: sum of the scores of the 9 muda, from 0 to 27. | 11.1 |
| **WIP — Work In Progress** | Number of flow units in processing at the same time. Component of Little's Law. To limit it (WIP cap) is the fastest operational lever on throughput time. | 7.1 |
