# Changelog

Versioning: the master framework drives the baseline version. Each operational asset carries its own version and declares the master version it is compatible with.

## DLF v2.5.1 — December 2026

A maintenance update after a trial of the Lean Advisor on a sample process. The DLI formula, weights and thresholds do not change. The assets keep their version numbers and file names.

**Clarified content**

- **AI Readiness Assessment, Step 0:** if Law Zero does not pass, propose the lean action at once and then complete the profile. The skill and the reference file gave two different indications.
- **AI Readiness Assessment, Step 2:** bank details are confidential data. The organization decides the constraint; until it decides, the data does not leave the organization.
- **AI Readiness Assessment, Step 9:** if top management proposes a waiver, another body signs it: the owners, the board of directors or the risk committee. A maximum waiver does not replace the five conditions of the adoption in debt.
- **AI Readiness Assessment, Step 10:** new reason for `not advised`: the requested autonomy exceeds the allowed one. The same part gets its own verdict at the allowed level.
- **DLI Assessment, Step 0E:** `not assessed` is a valid level when nobody can answer.
- **DLI Assessment, Step 3:** if the count of the severe muda and the evidence of the case do not agree on the dominant source, the evidence prevails.
- **DLI Assessment, interpretation table:** round the DLI to the nearest integer to choose the range.
- **DLI Assessment and Operating Guide, Root cause warning:** the warning is on also when the requests come from only one problem that the organization generated.
- **DLI Assessment, Operating Guide, Sprint Kaizen, flow dashboard:** the documents disagreed. Now the flow dashboard is the first action of the sprint, comes before the three interventions and does not count as one of them. A tool that you must build or buy counts as an intervention.
- **DLI Assessment, Steps 2 and 6:** how to treat a delay caused by a fixed date and a variation between two levels; compare the results also for each case family.
- **AI Readiness Assessment, levels:** definitions of low, medium and high for human cost, return and impact of the change. Indications for an unknown probability, an unknown lock-in factor, a value without a source and a negative contribution to the DLI.
- **Lean Advisor, length:** each report starts with a short summary and fits in approximately 10,000 characters. The detail is available on request.
- **Lean Advisor (Claude, Gemini; IT and EN):** a decision of management does not override a protection. Only the maximum waiver does; without it, the verdict does not change.
- **Lean Advisor (Claude, Gemini; IT and EN):** without a confirmed target quadrant, propose only actions that are useful with any target. If the user gives all the data in a file, complete the steps and put the open questions at the end. The report asks for the target muda, the DLI dimension and the completion criterion of each intervention.
- **Lean Advisor (IT and EN), estimates:** each saving shows the calculation and the average over all the cases. Each what-if scenario calculates the Flow Ratio again. Each judgment has only one level.

**Fixed**

- **Gemini guide, checks:** with no target quadrant, the Lean Advisor writes a provisional target as an assumption and continues. The Gem setup guide still said that it stops.

**Added**

- **EPUB editions:** the seven documents in one book, in Italian and in English (`ebook/`). They hold the v2.5.1 texts, without changes. The cover is the one of the framework PDF.

**Changed**

- **Lean Advisor, one skill for Claude and Gemini:** Gemini now accepts skills with a `SKILL.md` file and Google is removing Gems. The Gem package is replaced by a zip of the same skill, with an installation guide in `skills/gemini/`.

## DLF v2.5 — December 2026

Approved by the author on 2026-12-26. The previous version is DLF v2.4 (release v2.4.1).

| Asset | Version | Was | Compatible with |
|---|---|---|---|
| Digital Lean Framework (master) | 2.5 | 2.4 | — |
| Operating Guide | 1.5 | 1.4 | DLF v2.5 |
| DLI Assessment | 2.5 | 2.4 | DLF v2.5 · Operating Guide v1.5 |
| Muda Checklist | 2.4 | 2.3 | DLF v2.5 |
| Sprint Kaizen | 2.3 | 2.2 | DLF v2.5 |
| Law Zero Workflow | 2.2 | 2.1 | DLF v2.5 |
| AI Readiness Assessment | 0.2 | 0.1 | DLF v2.5 · Operating Guide v1.5 |
| Lean Advisor skill (Claude, Gemini; IT and EN) | — | — | DLF v2.5 |

**Changed**

- **Language of all the assets:** the texts now follow the language rules of the DLF, inspired by ASD-STE100 and adapted to Italian. One idea per sentence, active voice, one term per concept, instructions that start with the verb, acronyms explained at first use. Section numbers, DLI formula, weights and thresholds do not change. Concepts change only where "Clarified content" says so.
- **Version notes removed from the body of the texts:** the history of each asset is only in this changelog.
- **AI Readiness linked to the framework:** the master (Sez 2.4) and the Operating Guide (Sez 6.4 and 7) now point to the AI Readiness Assessment. It is a path of the AI Adoption track, not a sixth mode of the Lean Advisor.
- **Lean Advisor packages:** regenerated with the new texts.
- **DLF on a page removed from the Claude packages:** the one-page summary v2.4 (`dlf-on-a-page*.html`), deprecated on 2026-12-19, is no longer in `references/`. The skills did not use it.

**Fixed**

- **Operating Guide Sez 2.8, IT Service Request example:** the step times add up to 40.2 hours, not 48. Flow Ratio: 2.9% (was 2.5%). DLI: 32.5 (was 32.4).
- **Operating Guide Sez 2.8, "after 3 sprints" estimate:** the Flow Ratio is now consistent with a WIP of 22 (Little's Law): 5.7% (was 35%). DLI: 47.5 (was 56.3). The state stays "Struggling" and the process has not reached the Ocean quadrant yet.
- **DLI Assessment, Step 3:** correct numbers for Motion (#5), Transport (#7), Unused Talent (#8) and Perfection Trap (#9) in the map from inefficiency sources to muda.
- **Muda Checklist:** Motion and Transport are now in the canonical order in the summary map.
- **Master, cross-references:** the reachable frontier is in Sez 7.5.2 (was 10.6, which does not exist). In the glossary, Andon and Stop the line point to Sez 9.1 and Customer proximity to Sez 10.1.1.
- **DLI Assessment, Step 0:** the text now says five questions (0A-0E), not four.

**Clarified content** (the DLI formula, weights and thresholds do not change)

- **Master Sez 4.2, service communication:** it is value only if it does not replace the fix of the process. The table and one glossary entry classified it as muda, against the note in the same section and Sez 9.2.
- **Master Sez 7.1, Little's Law:** Cycle Time is the average interval between two completed units, not the processing time of one unit. The formula does not change. Example, levers, measurement steps and glossaries updated.
- **Master Sez 7.3, variability example:** one person instead of five, so utilization is 80% (it was 16%) and variability does create a queue.
- **Two warnings in Step 2 (new):** group averages can hide two problems. The Method warning is raised when people do the same type of work in different ways. The Root cause warning is raised when the requests come from problems generated upstream. If a warning is raised, at least one of the three interventions of Step 5 acts on its cause. The warnings do not enter the DLI formula. They compare methods, not people. Master Sez 7.1, 7.3 and 11.7, Operating Guide Sez 2.3 and 2.6, DLI Assessment Steps 2 and 5, Lean Advisor.
- **AI Adoption track (Master Sez 1, 9.1, 10.4.3 and 12.4; Operating Guide Sez 6.4):** AI accelerates processes and opens new opportunities; it does not only remove repetitive work. Three value levers: efficiency, profitability, productivity, plus the ethical optimization of costs (reskill, not kill). STREAM looks for opportunities in four places. FLOW has one path for each purpose.
- **Human in the loop and andon:** the person has five roles (directs, decides, validates, intervenes, improves). The andon is how AI calls the person: it covers only the role "intervenes". Without its five elements, the maximum autonomy is A1.
- **AI Readiness, less flattening:** Step 1 divides the cases into families and always shows the five factors and the limiting one.
- **AI Readiness, lock-in:** internal lock-in on few experts is assessed apart from external lock-in. Rulesets and memory stay outside the model and the tool.
- **AI Readiness, sustainability test:** if people do repetitive tasks by hand to save tokens, the cost is not sustainable. It is a blocker and a case of Unused Talent.
- **AI Readiness, adoption in debt (new verdict):** a proven event (market, key person leaving, supplier, volumes, rules) can justify a start before the organization is ready. It needs five conditions, a what-if with three scenarios, an expected DLI trajectory and a payback plan. The person who signs is not the person who proposes. Top management can sign the ordinary waiver. For the riskier rules, a decision body accepts the risk in writing (maximum waiver) and starts strict monitoring of performance and payback. Laws, contracts and the rights of people are never waived.
- **AI Readiness, no AI index:** the number is the contribution of AI to the DLI (DLI after minus DLI before), always read with its components and the main metric. The DLI formula does not change.
- **A framework to reason, not a decision tree (DLF Sec 3.3, all texts and skills):** three types of rule: constraints (laws, contracts, rights of people), common method (formulas, definitions, evidence) and guidance (thresholds, priorities, levels, verdicts). A person can choose differently from guidance if they write the fact, the reason, the accepted risk and the review signal. Uncertain data becomes an assumption with a range. Every output has a space for nuances. A missing target quadrant no longer stops the assessment. A sprint can start with minimum flow visibility. In AI Readiness, the first matching verdict is a proposal. Autonomy, andon, data and high-impact start stay as protections with a maximum waiver.
- **Full review of the texts against the "reason, not decision tree" principle:**
  - A missing target quadrant or unclear boundaries no longer stop the assessment. Both can be provisional assumptions, with a person who confirms them. Boundaries are confirmed before Step 4, the target before Step 5. Master Sez 7.5.4, Operating Guide and DLI Assessment Steps 0A and 0B, Lean Advisor.
  - Master Sez 11.7 explains how the criteria work together: see, choose, order, compare, reason. One intervention can answer more than one criterion. Muda with an indirect need are preferred when the effect is equal; Step 5 decides the order.
  - Minimum flow visibility (three numbers by hand) is now also in Master Sez 9.3 and 11.7.
  - Flow Ratio: the texts state the convention already used in the calculation. All processing time counts, also work that adds no value. Formula and results do not change.
  - Flow Ratio target: no fixed 50% for every process. The target depends on the baseline and the reachable frontier.
  - Complexity Score: 0 is the minimum also in the Master. Use the same benchmark in every recalculation.
  - Sprint Kaizen: planning declares the physical lever and the matrix movement; the retrospective includes the Lean Test. The Operating Guide lists the same eight principles and the same retrospective questions. With fewer than 3 sprints, Test 2 is "too early".
  - The map from sources to muda is the same in all texts (Perfection Trap and Overproduction added to Master Sez 8.1). It is typical, not automatic.
  - Operating Guide Sez 2.8: the example shows one assumption with a range and one nuance. Built-in quality is "downstream", not "mixed".
  - Reports and sprint cards have fields for nuances, assumptions and choices that differ from guidance.
  - AI Readiness: "blocker" and "constraint" are now two separate terms. The gate, sustainability and lean balance rules are normally blockers, as guidance.
- **AI Readiness, what-if and reskilling plan:** Step 7 compares scenarios on time, bottleneck, net cost, capacity, satisfaction after closure and break-even, with the Tier 1 example. It is a tool to reason, not a decision tree: uncertain numbers become assumptions with a range and a check in the pilot, and nuances have their own space. Step 8 makes "reskill, not kill" part of the roadmap: new role, path, budget and dates for internal people. For outsourced work, it asks for a supplier exit plan. It does not block the pilot.
- **AI Readiness, risk map:** a probability and impact grid for case families and events.
- **Pareto (80-20):** it chooses the candidate causes before the priority rule (bottleneck, WIP, variability). DLI Assessment Step 5, Operating Guide Sez 5, Sprint Kaizen, AI Readiness Step 10.
- **MTTR:** the texts say each time if it is the time to respond or to restore.
- **First action of a sprint:** if there is no flow dashboard, introducing it comes first; the physical lever (bottleneck, WIP, variability) comes right after. This was already in Master Sez 11.7. The DLI Assessment, the Operating Guide and the Lean Advisor now say it wherever they state the rule.
- **Operating Guide Sez 2.6:** the intervention plan and the DLI Report now include flow visibility (Pillar 5) and the dominant source of inefficiency, as in Master Sez 11.
- **Operating Guide Sez 2.8:** the example starts with the flow dashboard. The WIP cap is 3 tickets per analyst (was 10, above the current average of 5). Intervention 1 adds a built-in quality gate: a completeness check of the ticket at triage. WIP and waiting times of the single steps are declared illustrative.
- **Operating Guide Sez 4.3:** the Monday stand-up includes the check of the flow dashboard, as in Sprint Kaizen.
- **Operating Guide, duration of the assessment:** 4.5-6.5 hours in 3 sessions (was 4-6 hours in 2-3 sessions), equal to the sum of Steps 0-5. The Sprint Planning (1 hour) is counted apart. Session 1 includes Step 0E.
- **Reachable frontier with high variability:** the examples now say about 65, inside the 60-70 range of the rule (they said 75).
- **Wording:** the Waste Score is a sum, not a weighted average. Wrong counts removed in Master Sez 11.7 and 12. The Sprint Kaizen stand-up has 3 questions per person and 2 team checks. A repeated paragraph removed from the DLI Assessment, Step 5.

- **Decisions of the author (2026-12-26):**
  - Law Zero has no exceptions. If a waiver touches it, or if the process adapts to the tool, it is the first debt to repay. Master Sez 5 and 12.4, Operating Guide Step A4, Law Zero Workflow Step A4, AI Readiness Steps 9 and 10.
  - AI Readiness: when cost or return is missing, the small start is an MVP with a limit on cost and time.
  - AI Readiness: a decision body different from the proposer confirms a verdict less cautious than the proposed one.
  - Operating Guide Sez 5.1: strategic investment is now priority 2, before fillers (priority 3).

**PDF editions and figures**

- The seven Italian PDF editions in `pdf/it/` now hold the v2.5 texts, with a new visual identity: line drawings on the covers, page numbers in the table of contents and bookmarks. The AI Readiness Assessment v0.2 gets its first PDF edition.
- The v2.4 PDF files are removed from `pdf/it/`. They stay available in release v2.4.1.
- The Efficiency Matrix and Efficiency Frontier figures are redrawn, in Italian and English. The content does not change.

**English edition**

- The seven documents are now available in English in `framework/en/`. The Italian edition stays the canonical one: if a passage is in doubt, the Italian text prevails.
- The seven English PDF editions are in `pdf/en/`, with the same visual identity as the Italian ones.
- The English Lean Advisor packages (Claude and Gemini) now contain the English texts, no longer the Italian ones. Three files have an English name: `dli-assessment.md`, `operating-guide.md` and `law-zero-workflow.md`. The two copies of `terminology-en.md` are now equal.

**Corrected during the translation**

- Framework Sez 11.1: the Flow Ratio formula says "actual work time", as in Sez 11.4, in the glossary and in the DLI Assessment. The calculation does not change.
- Framework Sez 1 and AI Readiness Step 0: adoption in debt is no longer called an exception to Law Zero. It is a debt with a payback plan, as Sez 5 says.
- Framework, wording only: the example of a strategy anchored to value, the WIP cap in a pull system, the slow service behind status reports, the constraint that moves after a bottleneck is solved.
- Glossaries of the Framework and of the Operating Guide: the resource level of the Ocean is "medium/low", as in the tables.
- Sprint Kaizen: the Planning question speaks of "none of the interventions", because a sprint has one to three.
- DLI Assessment and Muda Checklist: the links between the two documents now work.

**Already published after v2.4.1**

- **AI Readiness Assessment v0.1, draft (2026-12-21):** new operational asset of the AI Adoption track, Italian only (`framework/it/`). For one process it assesses Law Zero, process fit, data, risk and autonomy, organizational AI maturity, total cost (economic and human), lock-in and sourcing (external or local model, buy or make), return of value (not only economic), change impact, and derives a verdict (proceed, remove the blockers, not advised), the application model and a stepwise roadmap that a skill or an agent can propose; a blocked adoption always comes with an unblocking plan, a discouraged one with the reason and the alternative. The verdict is given for each part of the process. Lock-in is assessed as a debt (risk scenarios, conditions for a positive debt, remediation plan), and a lean balance checks that adoption does not create new indirect needs or muda, with Unused Talent always read on its own. Profile only, no composite index yet. Compatible with DLF v2.4 and Operating Guide v1.4; no change to the framework text.
- **Output language rules (2026-12-22):** the four Lean Advisor packages and the AI Readiness Assessment now carry explicit language rules inspired by ASD-STE100 (Simplified Technical English), adapted to Italian and English. They apply to questions, assessments, results, plans and operational instructions.
- **AI Readiness in the Lean Advisor (2026-12-22):** the four packages now guide the AI Readiness Assessment (draft v0.1) as a path of the AI Adoption track, not as a sixth mode. Added: the reference text, the report template and the English terminology.
- **DLF on a page deprecated (2026-12-19):** the one-page summary in `docs/` (EN and IT) had fallen behind the framework text and is no longer maintained. GitHub Pages now shows only a notice that points to this repository; the links in the READMEs are removed. No change to the framework text.

## DLF v2.4.1 — packaging fix (2026-10-26)

No change to the framework text: all assets keep the versions of v2.4.

- Figures added: Efficiency Matrix and Efficiency Frontier (Italian in `framework/it/`, English in `framework/en/img/`).
- Italian PDF editions with figures added in `pdf/it/`.
- Lean Advisor packages (Claude, Gemini; IT and EN): the copy of the master framework realigned with the canonical text; links to figures and PDFs now point to this repository.
- Slides "Lean Digital: The Next Step" (EN, 41 slides) added in `talks/`.

## DLF v2.4 — first public release (2026-10-26)

| Asset | Version | Compatible with |
|---|---|---|
| Digital Lean Framework (master) | 2.4 | — |
| Operating Guide | 1.4 | DLF v2.4 |
| DLI Assessment | 2.4 | DLF v2.4 · Operating Guide v1.4 |
| Muda Checklist | 2.3 | DLF v2.4 |
| Sprint Kaizen | 2.2 | DLF v2.4 |
| Law Zero Workflow | 2.1 | DLF v2.4 |
| Lean Advisor skill (Claude, Gemini; IT and EN) | — | DLF v2.4 |
| DLF on a page | Companion 1.4 | DLF v2.4 |

Highlights of the v2.4 baseline: framework positioned explicitly as an application layer for lean thinking; four cultural values separated from the five pillars; Pillar 5 (flow visibility and digital Jidoka); three sources of inefficiency; Efficiency Matrix with reachable frontier; Lean Test against lean theater; 4 operational tracks + 1 transversal layer (Digital Transformation Programs); five practitioner superpowers.

Framework lineage: v2.0 → v2.1 → v2.2 → v2.3 → v2.4 (pre-publication, maintained privately).

## Asset history (pre-publication)

#### assessment-dli v2.4
  - Allineamento al DLF v2.4 (master modificato: struttura riorganizzata con Sez 2 Architettura, Sez 3 Framework di applicazione lean, Sez 4 Valori Culturali separati, Sez 12 estesa con transversal layer Digital Transformation Programs, Sez 13 estesa a 5 Superpoteri)
  - Cross-reference a sezioni del master aggiornati a v2.4 — in particolare il framing "framework di applicazione del lean thinking" che in v2.3 era Sez 2, in v2.4 è Sez 3
  - Allineamento a Guida Operativa v1.4 (era v1.3)
  - Nessuna modifica concettuale agli Step 0-6, alla formula DLI composito, ai layer del Report DLI
  - Report DLI rinominato da "Report DLI v2.3" a "Report DLI v2.4" per coerenza con master

#### assessment-dli v2.3
  - Step 0A esteso → unità di flusso + confini del sistema + livello di astrazione (DLF Sez 6.5)
  - Step 0E nuovo — Visibilità del flusso (Pillar 5 Jidoka digitale). Valutazione 4 dispositivi (visual mgmt, anomaly detection, stop-the-line, built-in quality)
  - Step 3 esteso → mappatura dei muda dominanti alle tre fonti di inefficienza (lungo throughput time / WIP alto / molti riavvii)
  - Step 5 esteso → azioni Jidoka-aware (dashboard di flow e soglie come parte dello sprint) e fonte-aware (intervento sulla fonte di inefficienza dominante)
  - Report DLI con nuove colonne: Visibilità del flusso (Pillar 5) + Tre fonti di inefficienza dominanti
  - Framework: framing "framework di applicazione del lean thinking", strategia d'impresa vs operativa, PULL e Standardizzazione esplicitate
  - Formula DLI composito INVARIATA. Pillar 5 e fonti entrano come layer nel Report, non come fattori del composito

#### assessment-dli v2.2
  - Step 0B esteso → bidimensionale, posizionamento sulla Matrice di Efficienza (quadrante attuale + target + frontiera raggiungibile)
  - Step 0D nuovo — Catena cliente-fornitore interno (Pillar 2). Compilazione matrice per sotto-fase (cliente interno / output / bisogno indiretto generato)
  - Step 5 esteso → matrice-aware. Oltre alle azioni bottleneck/WIP/variabilità, azioni concrete in funzione della transizione di quadrante (Da → A) e dichiarazione frontiera raggiungibile come tetto realistico del DLI
  - Step 6 esteso → tracking del movimento sulla matrice di efficienza e aggiornamento della frontiera raggiungibile
  - Formula DLI composito INVARIATA rispetto a v2.0/v2.1. Cambia solo l'interpretazione (DLI letto come % della frontiera raggiungibile, non % dell'ideale teorico)

#### assessment-dli v2.1
  - Step 0 espanso con sotto-step 0C — identificazione bisogni diretti e indiretti
  - Step 2 espanso con raccolta WIP per step, identificazione bottleneck, variabilità qualitativa
  - Step 5 con nuova regola di prioritizzazione (bottleneck → WIP → variabilità) come primo criterio
  - Formula DLI composito invariata (le tre metriche di fisica del flusso non entrano nel composito ma orientano il piano)

#### muda-checklist v2.3
  - Allineamento al DLF v2.4 (master modificato, struttura: 5 Pillar + 5 Principi Operativi + 4 Valori Culturali + 5 Superpoteri + 4+1 Domini)
  - Fix ordinamento muda 8/9 — coerente con master v2.4 Sez 10.3 (#8 Unused Talent classico, #9 Perfection Trap originale DLF)
  - Nessuna modifica a scoring, domande diagnostiche, metriche quantitative, mappatura bisogno indiretto, mappatura tre fonti
  - Cross-reference al master aggiornati a v2.4

#### muda-checklist v2.2
  - Aggiunta annotazione "Fonte di inefficienza tipica" per ciascuno dei 9 muda (lungo throughput time / WIP alto / molti riavvii)
  - Riferimento al framework v2.3 (Sez 8.1 — Le tre fonti di inefficienza)
  - Aggiunto raccordo con Pillar 5 Jidoka (per i muda visibili solo in mancanza di dashboard di flow)
  - Nessuna modifica a scoring, domande diagnostiche o metriche quantitative

#### muda-checklist v2.1
  - Aggiunta annotazione "Bisogno indiretto associato" per ciascuno dei 9 muda
  - Aggiunta nota di lettura sui muda con bisogno indiretto SÌ (doppio dividendo)
  - Nessuna modifica a scoring, domande diagnostiche o metriche quantitative

#### sprint-kaizen v2.2
  - Allineamento al DLF v2.4 (master modificato — struttura riorganizzata, Pillar 5 Sez 9 invariato, KAIZEN Sez 10.5 invariato)
  - Nessuna modifica concettuale ai rituali sprint, ai 6 principi, alle metriche di sprint
  - Cross-reference al master aggiornati a v2.4

#### sprint-kaizen v2.1
  - Sprint Planning esteso → dichiarazione del dashboard di flow e delle soglie di anomaly detection attive (Pillar 5 DLF Sez 9)
  - Monday Stand-up esteso → verifica delle deviazioni del flow (non solo task done/todo)
  - Sprint Review + Retrospettiva esteso → "standardizzazione" come output esplicito (cosa di questo sprint diventa nuovo standard? Quale runbook/template si aggiorna?)
  - Principio aggiuntivo: "Sprint senza dashboard di flow = JIT cieco — non parte"

#### legge-zero-workflow v2.1
  - Allineamento esplicito al DLF v2.4 (master modificato, struttura: 5 Pillar + 5 Principi Operativi + 4 Valori Culturali + 5 Superpoteri + 4+1 Domini)
  - Nessuna modifica concettuale ai 3 percorsi (A non digitalizzato / B remediation / C processi umani)
  - Nessuna modifica al Decision Record template
  - Aggiunto front-matter di compatibilità con master v2.4
