---
asset: sprint-kaizen
version: 2.3
compatible-with: DLF v2.5
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# Sprint Kaizen — Guida Operativa e Template (v2.3)

Il miglioramento non è un progetto — è un'abitudine.
Il DLF struttura il Kaizen (miglioramento continuo) in sprint di 2 settimane con rituali definiti.

**Cosa cambia in v2.3**: testo riscritto con le regole di linguaggio del DLF. Rituali e metriche non cambiano. Il
planning dichiara anche leva fisica e movimento sulla matrice. La retrospettiva include il Lean Test. Erano già nel DLF e
nella Guida Operativa. La storia delle versioni è nel [CHANGELOG](https://github.com/AleWayfarer/digital-lean-framework/blob/main/CHANGELOG.md).

---

## Indice

1. [Principi dello Sprint Kaizen](#principi)
2. [Struttura dello Sprint](#struttura)
3. [Template: Sprint Planning](#planning)
4. [Template: Monday Stand-up](#standup)
5. [Template: Sprint Review + Retrospettiva](#review)
6. [Come collegare lo sprint al DLI](#collegamento-dli)
7. [Regole operative](#regole)

---

## <a name="principi"></a>Principi dello Sprint Kaizen

1. **Affettare l'elefante**: nessun intervento deve essere più grande di ciò che un team può completare in 2
   settimane. Se è più grande, dividilo.
2. **Misurare prima di partire**: definisci le metriche di successo PRIMA dello sprint, non dopo. Altrimenti il
   successo diventa soggettivo.
3. **Owner singolo**: ogni intervento ha un owner, cioè un responsabile (una persona, non un team). Il team supporta,
   l'owner risponde.
4. **Collegamento esplicito a DLI, leve e matrice**: in ogni sprint, dichiara quale dimensione del DLI (Digital Lean
   Index) impatti e come. Dichiara la leva fisica che muovi: bottleneck (collo di bottiglia), WIP o variabilità. Se non ne
   muovi nessuna, scrivi il motivo. Dichiara il movimento atteso sulla Matrice di Efficienza, anche "mantenimento".
5. **Ritmo, non eroismo**: la forza del Kaizen è la cadenza, non il singolo sprint brillante. 26 sprint/anno battono 2
   progetti da 6 mesi.
6. **Sprint senza visibilità di flow = JIT cieco** (JIT: Just in Time). In ogni sprint, dichiara dove sta
   la dashboard di flow: throughput time (il tempo totale di attraversamento), WIP (Work in Progress, il lavoro in
   corso), throughput. Dichiara anche almeno una soglia di anomaly detection (rilevamento delle anomalie). Se
   modifichi il flow senza sapere dove guardarlo, lo sprint è teatro lean. Per partire bastano tre numeri aggiornati a
   mano. In caso di urgenza, l'intervento parte insieme a questa visibilità minima.
7. **La retrospettiva produce uno standard**: il miglioramento si propaga solo se diventa uno standard aggiornato. Se
   la retrospettiva non aggiorna un runbook, un template o una checklist, il miglioramento resta personale (capacità
   evolutiva, DLF v2.5 Sez 10.5.2).
8. **Le regole sono indicazioni**: se il caso richiede un altro ordine o un'altra scelta, scrivi fatto, motivo, rischio
   accettato e segnale di revisione (DLF v2.5 Sez 3.3).

---

## <a name="struttura"></a>Struttura dello Sprint (2 settimane)

| Giorno | Rituale | Durata | Chi |
|---|---|---|---|
| Giorno 1 | Sprint Planning | 1h | Team + owner processo |
| Ogni lunedì | Monday Stand-up | 15 min | Team |
| Giorno 10 | Sprint Review + Retrospettiva | 1h | Team + stakeholder |

---

## <a name="planning"></a>Template: Sprint Planning (1h)

### Guida il planning raccogliendo queste informazioni:

**1. Obiettivo dello sprint (una frase)**
- Domanda: "Cosa vuoi ottenere in queste 2 settimane? Dillo in una frase."
- Se la frase è vaga ("migliorare il processo"), chiedi: "Migliorare cosa, di preciso? Quale muda aggredisci? Quale
  metrica muovi?"

**2. Interventi concreti (1-3 max)**
- Prima scegli con il Pareto: "Quali poche cause generano circa l'80% dell'effetto?" (metodo: Assessment DLI, Step 5)
- Se il processo è in adozione AI in debito, almeno un intervento riduce il debito.

Per ciascun intervento:
- Cosa fai (descrizione operativa)
- Chi è l'owner
- Done when (criterio di completamento)
- Se l'intervento è > 2 settimane, chiedi: "Troppo grande. Come lo spezziamo?"

**3. Metriche di successo**
- Domanda: "Come saprai che ha funzionato? Quale numero cambia?"
- Ogni metrica deve avere: baseline (valore attuale) e target (valore atteso)
- Se la metrica non è misurabile, chiedi: "Se non puoi misurarlo, come fai a sapere che è migliorato?"

**4. Collegamento al DLI**
- Domanda: "Quale dimensione del DLI impatti con questo sprint?"
  (Waste Score, Flow Ratio, Complexity Score, Value Alignment)
- DLI attuale → DLI target atteso
- Domanda: "Quale leva fisica muovi: bottleneck, WIP, variabilità o nessuna? Se nessuna, perché?"
- Domanda: "Quale movimento ti aspetti sulla Matrice di Efficienza?"

**5. Dichiarazione Jidoka digitale — Pillar 5**
- "Dove sta la dashboard di flow per questo sprint? (Link, cruscotto, board fisica)"
- "Quale soglia di anomaly detection è attiva? Su quale metrica (WIP, throughput time, throughput)?"
- "Se nessuno degli interventi sposta un quality gate (controllo di qualità) da 'a valle' a 'built-in', perché?"
- Se manca la dashboard di flow, di norma la prima azione dello sprint è introdurla. Viene prima dei tre interventi e non
  conta fra i tre. In caso di urgenza basta la
  visibilità minima (principio 6). *Sprint senza visibilità di flow = JIT cieco.*

### Output Sprint Planning:

```
🏃 SPRINT KAIZEN #[N] — [Data inizio] → [Data fine]
Processo: [nome]

OBIETTIVO:
[una frase]

INTERVENTI:
1. [Cosa] — Owner: [chi] — Done when: [criterio]
2. [Cosa] — Owner: [chi] — Done when: [criterio]
3. [Cosa] — Owner: [chi] — Done when: [criterio]

METRICHE:
• [Metrica 1]: baseline [X] → target [Y]
• [Metrica 2]: baseline [X] → target [Y]

COLLEGAMENTO DLI:
• Dimensione impattata: [quale]
• DLI attuale: [X] → DLI target: [Y]
• Leva fisica: [bottleneck / WIP / variabilità / nessuna: motivo]
• Movimento sulla matrice: [da → a / mantenimento]

JIDOKA:
• Dashboard di flow: [link/luogo]
• Soglie attive: [metrica → soglia]
• Quality gate spostato a built-in (se applicabile): [quale]

IPOTESI E SFUMATURE:
• [dato incerto → fascia → come si verifica in questo sprint]
• [cosa sappiamo di questo caso che i criteri non dicono]

RITUALI SCHEDULATI:
• Stand-up: ogni lunedì [ora], 15 min
• Review + Retro: [data], [ora], 1h
```

---

## <a name="standup"></a>Template: Monday Stand-up (15 min)

### Struttura (3 domande per persona + 2 verifiche di squadra):

**1. Cosa è stato fatto dall'ultimo stand-up?**
- Riporta fatti, non intenzioni. "Ho fatto X", non "sto lavorando su X".

**2. Cosa faremo questa settimana?**
- Indica azioni concrete con deadline infrasettimanali.

**3. Blocchi e dipendenze?**
- Cosa ti ferma? Di chi/cosa hai bisogno?
- Se un blocco dura > 3 giorni, attiva subito l'escalation.

**4. Aggiornamento rapido metriche**
- Dove siamo rispetto al target? On track / off track / bloccato.

**5. Verifica del flow — Pillar 5**
- "Cosa dice la dashboard di flow questa settimana?" (throughput time corrente, WIP corrente, throughput corrente vs
  baseline)
- "Sono scattate soglie di anomaly detection? Quali? Cosa hanno attivato?"
- Se la dashboard mostra una deviazione ma nessuno ha attivato un'azione, il dispositivo Jidoka è solo teorico.
  Discutine nello stand-up.

### Output Stand-up:

```
📌 STAND-UP — Lunedì [data]
Sprint #[N] — Settimana [1/2]

AVANZAMENTO:
• [Intervento 1]: [stato] — [dettaglio]
• [Intervento 2]: [stato] — [dettaglio]

BLOCCHI:
• [Blocco, se presente] — Azione: [chi fa cosa entro quando]

METRICHE:
• [Metrica 1]: attuale [X] vs target [Y] → [on track / off track]

FOCUS SETTIMANA:
• [Azione 1 con deadline]
• [Azione 2 con deadline]
```

---

## <a name="review"></a>Template: Sprint Review + Retrospettiva (1h)

### Parte 1 — Sprint Review (30 min): risultati vs obiettivi

**1. Obiettivo raggiunto?**
- Sì / Parzialmente / No
- Rispondi con dati, non con impressioni.

**2. Metriche: baseline → risultato**
- Per ogni metrica: valore di partenza → valore attuale → target → delta
- Se la metrica è off track: perché? Cerca la root cause (causa radice), non scuse.

**3. DLI aggiornato**
- Ricalcola le dimensioni impattate
- DLI pre-sprint → DLI post-sprint → delta

### Parte 2 — Retrospettiva (30 min): apprendimento

**Prima di tutto:** cosa è successo in questo sprint che le metriche non dicono?

**4 domande:**
1. **Cosa ha funzionato?** (da ripetere)
2. **Cosa non ha funzionato?** (da cambiare)
3. **Cosa abbiamo imparato?** (insight)
4. **Cosa cambiamo nel prossimo sprint?** (azione concreta)

**5ª domanda — Standardizzazione**
5. **Cosa di questo sprint diventa nuovo standard?** Quale runbook, template, checklist, definition of done o playbook
   va aggiornato? *Senza standardizzazione, il miglioramento è personale e non si propaga. Capacità evolutiva (DLF
   v2.5 Sez 10.5.2).*

**6ª domanda — Lean Test** (DLF v2.5 Sez 3.6)
6. Prima di chiudere, il practitioner pone tre domande all'owner del processo:
   - **Strumento orfano**: per ogni strumento usato, sai dire quale principio serve e quale valore dà al cliente?
   - **Metodo cosmetico**: negli ultimi 3 sprint, una metrica di flusso si è mossa? Con meno di 3 sprint: "troppo presto".
   - **Strategia in fuga**: negli ultimi 3 sprint, un cliente ha avuto un'esperienza migliore?

Tre sì: prosegui. Un no: correggi subito. Due no: fermati e rifletti prima del prossimo sprint. Tre no: torna alla Legge
Zero. Il numero è un segnale: cerca il motivo prima di scegliere cosa fare.

### Output Review + Retro:

```
📋 SPRINT REVIEW + RETRO — Sprint #[N]
Data: [data]

OBIETTIVO: [raggiunto / parzialmente / non raggiunto]

RISULTATI:
• [Intervento 1]: [completato / parziale / non completato] — [dettaglio]
• [Intervento 2]: [completato / parziale / non completato] — [dettaglio]

METRICHE:
• [Metrica 1]: baseline [X] → risultato [Y] → target [Z] — [Δ]
• [Metrica 2]: baseline [X] → risultato [Y] → target [Z] — [Δ]

DLI:
• Pre-sprint: [X] → Post-sprint: [Y] → Delta: [+/- Z]
• Dimensioni mosse: [quali]

JIDOKA:
• Dashboard di flow letto regolarmente? [sì/no — frequenza]
• Soglie scattate durante lo sprint: [quali — cosa hanno attivato]

RETROSPETTIVA:
🔎 Cosa le metriche non dicono: [...]
✅ Cosa ha funzionato: [...]
❌ Cosa non ha funzionato: [...]
💡 Cosa abbiamo imparato: [...]
🔄 Cosa cambiamo: [...]

STANDARDIZZAZIONE:
📒 Nuovo/aggiornato standard: [runbook / template / checklist / DoD / playbook]
📒 Owner del nuovo standard: [chi mantiene]
📒 Comunicazione del nuovo standard: [a chi va comunicato, come]

LEAN TEST: [sì/no/troppo presto per ogni domanda — motivo — cosa correggiamo]

▶️ PROSSIMO SPRINT:
• Obiettivo proposto: [...]
• Muda target: [...]
```

---

## <a name="collegamento-dli"></a>Come collegare lo sprint al DLI

In ogni sprint, rispondi in modo esplicito a queste domande:

| Domanda | Perché |
|---|---|
| Quale muda aggredisci? | Per sapere dove misurare il miglioramento |
| Quale dimensione DLI impatti? | Per collegare lo sprint alla baseline |
| Quale metrica muovi? | Per misurare il successo con dati |
| Di quanto? | Per avere un target concreto |

Mappatura muda → dimensione DLI:

| Muda | Impatta principalmente |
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

## <a name="regole"></a>Regole Operative

1. **Max 3 interventi per sprint**: se ne metti di più, non ne completi nessuno.
2. **Ogni intervento ha UN owner**: non "il team". Una persona.
3. **Se non puoi ancora misurarlo, dichiaralo**: usa una stima con una fascia o un fatto osservabile. La prima azione
   dell'intervento è raccogliere la misura.
4. **Stand-up = 15 minuti MAX**: se serve di più, c'è un problema di scope (perimetro).
5. **Review con stakeholder**: non solo il team. Chi riceve il valore del processo deve vedere i risultati.
6. **La retro produce almeno 1 cambiamento**: altrimenti è un rituale vuoto.
7. **Sprint consecutivi**: pianifica il prossimo sprint alla fine del precedente. Non lasciare intervalli tra gli
   sprint: il Kaizen è continuo.
8. **Documentare i delta**: il valore dello Sprint Kaizen si vede nel tempo, non nel singolo sprint. Registra il DLI
   di ogni sprint.
