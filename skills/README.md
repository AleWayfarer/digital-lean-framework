# Lean Advisor — AI skills

The Lean Advisor is the operational AI companion of the Digital Lean Framework. It guides a practitioner through five modes, one step at a time, always against the framework text:

1. **DLI Assessment**: Step 0 (A–E) → Step 6, including the Efficiency Matrix, internal chain and digital Jidoka
2. **Muda scan**: the 9 digital muda with evidence-based scoring
3. **Sprint Kaizen**: two-week cycles with the Lean Test
4. **Law Zero**: decision workflow before any project or technology (paths A/B/C)
5. **DLI Calculator**: composite score plus matrix, Jidoka and source-of-inefficiency layers

For the AI Adoption track, the Lean Advisor also guides the **AI Readiness Assessment** (v0.2). It is a track path, not a sixth mode: it gives a verdict for each part of a process, a proposed roadmap and a decision on lock-in.

| Package | Language | Folder |
|---|---|---|
| Claude and Gemini | English | [`claude/lean-advisor-en/`](claude/lean-advisor-en) |
| Claude and Gemini | Italian | [`claude/lean-advisor/`](claude/lean-advisor) |

The English packages answer in English and contain the English texts of the framework. Install one language per workspace: the two skills share most trigger words.

## Claude

Zip the skill folder (or download `lean-advisor-claude-en.zip` or `lean-advisor-claude-it.zip` from the latest release) and upload it as a custom skill in Claude (see Anthropic's documentation on Skills). Then start with: "Lean Advisor, I want to assess my incident management process".

## Gemini

Use the same skill. Gemini requires `SKILL.md` in the main folder of the zip: download `lean-advisor-gemini-en.zip` or `lean-advisor-gemini-it.zip` from the latest release and follow the [Gemini guide](gemini/README.md). The previous Gem package is no longer distributed, because Google is removing Gems.

## Versioning

All packages are snapshots of DLF v2.5. For the previous version (v2.4) use the packages of release [v2.4.1](https://github.com/AleWayfarer/digital-lean-framework/releases/tag/v2.4.1). The files in `references/` are copies of the texts in [`framework/it/`](../framework/it) (Italian packages) and [`framework/en/`](../framework/en) (English packages), with links to figures and PDFs pointing to this repository; when the framework changes, the packages are regenerated.

Licensed CC BY-NC-ND 4.0: you may use the skills as distributed; modified or rebranded versions may not be redistributed.
