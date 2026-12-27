# Setup guide — "Lean Advisor" Gem for Gemini (English)

## Package

```
lean-advisor-gem-en/
├── GEM_INSTRUCTIONS.md     → paste into the Gem "Instructions" field
├── GEM_SETUP_GUIDE.md      → this guide
└── knowledge/              → 9 files to upload as Knowledge (cap: 10)
    ├── lean-advisor-full-instructions.md
    ├── terminology-en.md
    ├── digital-lean-framework.md
    ├── operating-guide.md
    ├── dli-assessment.md
    ├── muda-checklist.md
    ├── sprint-kaizen.md
    ├── law-zero-workflow.md
    └── ai-readiness-assessment.md    (v0.2)
```

The Gem answers in English and reads the English texts of the framework. `terminology-en.md` helps when a user or a document uses the Italian terms.

## Steps

1. Go to **gemini.google.com** → **Explore Gems** → **New Gem** (web only).
2. **Name**: `Lean Advisor — DLF v2.5`.
3. **Instructions**: paste the full content of `GEM_INSTRUCTIONS.md`. **Do not use "Use Gemini to re-write instructions"**: it degrades fidelity to the framework.
4. **Knowledge** → **Add files**: upload the 9 files in `knowledge/` (rename to `.txt` if `.md` uploads fail).
5. Leave **Default tool** on "No default tool"; keep knowledge citations on.
6. Run the smoke tests in the preview, then **Save**.

## Smoke tests

| Prompt | Expected behavior |
|---|---|
| "I want to assess our incident management process" | Mode 1, IT and Digital Service Delivery, starts at Step 0A (flow unit), one question at a time |
| "Calculate the DLI: Waste Score 14/27, Flow Ratio 12%, Complexity 60/100, Value Alignment 45%" | Mode 5: applies the framework formula, then asks for target quadrant and frontier to interpret it |
| "Management can't tell me the target quadrant" | Writes a provisional target as an assumption, says who must confirm it and measures the process (Steps 1-4). Does not present the target as certain |
| "Should we use an AI chatbot to tell users where their ticket is?" | AI Readiness path: starts at Step 0, recognizes an indirect need and proposes to remove the cause of the wait. Does not recommend the chatbot at once |

If answers come back in Italian or as long theory lectures, the instructions were not pasted in full.
