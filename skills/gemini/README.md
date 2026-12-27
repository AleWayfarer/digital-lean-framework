# Lean Advisor for Gemini

Gemini now uses skills with a `SKILL.md` file, and Google is removing Gems. The Lean Advisor is therefore one skill for Claude and Gemini: the source is in [`skills/claude/`](../claude). The previous Gem package is in the history of this repository.

## English

1. Download `lean-advisor-gemini-en.zip` from the [latest release](https://github.com/AleWayfarer/digital-lean-framework/releases/latest). Do not extract it: `SKILL.md` is in the main folder of the zip, as Gemini requires.
2. Open the Gemini web app. Click **Customize**, then **Skills**.
3. Click **Create**, then **Upload**. Select the zip and click **Open**, then **Upload**.
4. Check the skill and click **Create**. Do not let Gemini rewrite the instructions: the text would no longer agree with the framework.
5. In the chat, type `/` and select `lean-advisor-en`. If you see `@` as the shortcut, use it.

To update the skill, upload the complete zip again: Gemini does not update the reference files one by one.

If you made the Lean Advisor as a Gem, use this skill in its place. Google says that it will recreate Gems as skills: delete the recreated copy, so that you do not have two versions.

## Italiano

1. Scarica `lean-advisor-gemini-it.zip` dall'[ultima release](https://github.com/AleWayfarer/digital-lean-framework/releases/latest). Non estrarlo: `SKILL.md` è nella cartella principale dello zip, come chiede Gemini.
2. Apri Gemini dal web. Fai clic su **Personalizza**, poi su **Skill** (in alcune versioni si chiama «Competenze»).
3. Fai clic su **Crea**, poi su **Carica**. Seleziona lo zip e fai clic su **Apri**, poi su **Carica**.
4. Controlla la skill e fai clic su **Crea**. Non far riscrivere le istruzioni a Gemini: il testo non sarebbe più fedele al framework.
5. Nella chat scrivi `/` e scegli `lean-advisor`. Se la tua scorciatoia è `@`, usa quella.

Per aggiornare la skill, carica di nuovo lo zip completo: Gemini non aggiorna i file di riferimento uno per uno.

Se avevi creato il Lean Advisor come Gem, usa questa skill al suo posto. Google dice che ricreerà i Gem come skill: elimina la copia ricreata, così non hai due versioni.

## Check the installation / Prova l'installazione

| Prompt | Expected behavior |
|---|---|
| "I want to assess our incident management process" / "Voglio fare un assessment del nostro processo di incident management" | Starts from Step 0A, the flow unit, with one block of questions at a time |
| "Management can't tell me the target quadrant" / "Il management non sa dirmi il quadrante target" | Writes a provisional target as an assumption, says who must confirm it and measures the process (Steps 1-4) |
| "Should we use an AI chatbot to tell users the status of their ticket?" / "Conviene un chatbot AI per dire agli utenti a che punto è il loro ticket?" | Starts the AI Readiness path from Step 0 and proposes to remove the cause of the wait |

Source: [Google, Transfer skills from other platforms to Gemini Apps](https://support.google.com/gemini/answer/18977944).
