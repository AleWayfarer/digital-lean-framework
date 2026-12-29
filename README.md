# Digital Lean Framework (DLF)

**Less complexity, more results.**

The Digital Lean Framework applies lean thinking to the human and digital processes of organizations outside manufacturing: IT and digital service delivery, cybersecurity, leadership and people development, AI adoption, and the transformation programs that cut across them.

DLF is an **application layer for lean thinking, not a new school of thought**. It carries the full lean vertical (values → principles → methods → tools) into digital work, and it gives practitioners a way to check that the vertical holds. If a tool cannot be traced back to a principle and a value, it is lean theater.

DLF is a framework to reason with, not a decision tree: it makes facts, assumptions and consequences visible, then people decide.

🇮🇹 [Leggi in italiano](README.it.md)

---

## The framework in one minute

**Law Zero: process before technology.** First simplify, then digitize, then automate. Never the other way around.

| Layer | What it contains |
|---|---|
| **4 cultural values** | Teamwork · Communication · Frugality and waste elimination · Continuous improvement |
| **5 pillars** | 1. Law Zero · 2. Internal customer-supplier chain · 3. Three Laws of Flow + Efficiency Matrix · 4. Direct and indirect needs + three sources of inefficiency · 5. Flow visibility and anomaly management (digital Jidoka) |
| **5 operating principles** | VALUE → STREAM → CLEAN → FLOW → KAIZEN |
| **9 digital muda** | Overprocessing · Waiting · Overproduction · Defects · Motion · Inventory · Transport · Unused Talent · Perfection Trap |
| **Digital Lean Index (DLI)** | Composite 0–100 score: 0–30 Critical · 31–55 Struggling · 56–75 In progress · 76–100 Excellent, read against the reachable frontier, not an ideal |
| **Efficiency Matrix** | Flow × resource quadrants: Desert · Islands · Ocean · Perfect State. Only the Desert must always be left; the target quadrant is a strategic choice |
| **Sprint Kaizen** | Two-week improvement cycles with a mandatory **Lean Test**: orphan tool, cosmetic method, strategy adrift |
| **Application surface** | 4 operational tracks (IT and Digital Service Delivery, Cybersecurity, Leadership & People, AI Adoption) + 1 transversal layer (Digital Transformation Programs) |

## What is in this repository

```
digital-lean-framework/
├── docs/                    DLF on a page: deprecated since 2026-12-19, only a notice remains
├── framework/
│   ├── it/                  Canonical edition (Italian): master framework, Operating Guide, 5 operational assets
│   └── en/                  English edition: the same seven documents
├── pdf/                     PDF editions with figures (it/, en/)
├── ebook/                   EPUB editions: the seven documents in one book (IT, EN)
├── talks/                   Slides: "Lean Digital: The Next Step" (EN, 41 slides)
├── skills/
│   ├── claude/              Lean Advisor skill for Claude and Gemini (lean-advisor-en, lean-advisor)
│   └── gemini/              How to install the skill in Gemini
├── CHANGELOG.md · CITATION.cff · LICENSE.md
```

| Asset | Version | Purpose |
|---|---|---|
| Digital Lean Framework | 2.5 | Manifesto, architecture, pillars, principles, DLI, application by track |
| Operating Guide | 1.5 | Step-by-step application: assessment, sprints, Law Zero workflow, muda checklist |
| DLI Assessment | 2.5 | Step 0 → Step 6 assessment path, DLI formulas and thresholds |
| Muda Checklist | 2.4 | Diagnostic questions, scoring and indirect needs for the 9 muda |
| Sprint Kaizen | 2.3 | Rituals, templates and the Lean Test |
| Law Zero Workflow | 2.2 | Decision workflow with three paths (A: not digitized · B: remediation · C: human processes) |
| AI Readiness Assessment | 0.2 | AI Adoption track: how ready a process is for AI and which application model fits, with cost, lock-in, return of value, change impact and roadmap |

The author has approved DLF v2.5. The previous version, DLF v2.4, is in release [v2.4.1](https://github.com/AleWayfarer/digital-lean-framework/releases/tag/v2.4.1).

The texts are in [framework/en/](framework/en/). The Italian edition in [framework/it/](framework/it/) is the canonical one.

PDF editions with figures: [pdf/en/](pdf/en/) in English, [pdf/it/](pdf/it/) in Italian. They hold the v2.5 texts, plus the AI Readiness Assessment v0.2.

EPUB editions, with the seven documents in one book: [English](ebook/DLF_v2.5_EN.epub), [Italian](ebook/DLF_v2.5_IT.epub). They hold the v2.5.1 texts, under the same license.

Slides: [Lean Digital: The Next Step](talks/dlf-pitch-lean-digital-the-next-step.pdf), a 41-slide introduction to DLF v2.4 in English.

## The Lean Advisor (AI skill)

The Lean Advisor is an operational AI companion that walks a practitioner through a DLI assessment, a muda scan, a Sprint Kaizen, a Law Zero decision, or a DLI calculation, one step at a time and always against the framework text.

Available in English and Italian, as one skill for Claude and Gemini. Install instructions in [skills/README.md](skills/README.md).


## License

DLF — Digital Lean Framework © 2026 Alessio Setaro, licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International](https://creativecommons.org/licenses/by-nc-nd/4.0/).

You may share the material with attribution, for non-commercial purposes, without modifications. Commercial use, adapted versions, translations, and training or consulting offerings built on DLF require written permission. See [LICENSE.md](LICENSE.md).

## Feedback

Field reports, questions and errata are welcome through [Issues](../../issues). The framework text is maintained by the author only, so pull requests are not accepted: see [CONTRIBUTING.md](CONTRIBUTING.md).

## Author

**Alessio Setaro** · Digital Lean Advisory · [LinkedIn](https://www.linkedin.com/in/alessiosetaro/)

If you reference DLF in your work, please cite it (see [CITATION.cff](CITATION.cff)).
