---
asset: assessment-dli
version: 2.5
compatible-with: DLF v2.5 · Guida Operativa v1.5
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# Assessment DLI — Guida Operativa Completa (v2.5)

Questo file guida il Lean Advisor nell'intero assessment del Digital Lean Index (DLI), dallo Step 0 allo Step 6. Segui
gli step in ordine. Non saltarne nessuno in silenzio: se uno step non serve, scrivi il motivo.

**Come leggere le regole.** L'assessment serve a ragionare, non a decidere al posto della persona. Formula, definizioni e
prove restano uguali per tutti. Soglie, priorità e azioni sono indicazioni: puoi scegliere altro, se scrivi fatto, motivo,
rischio accettato e segnale di revisione (DLF Sez 3.3). Un dato incerto è un'ipotesi con una fascia, non un blocco.

**Cosa cambia in v2.5**: testo riscritto con le regole di linguaggio del DLF. Corretti i numeri di quattro muda
nella mappa muda → fonte dello Step 3. Step 0-6, formula del DLI e soglie non
cambiano. Soglie e priorità sono dichiarate come indicazioni. La storia delle versioni è nel
[CHANGELOG](https://github.com/AleWayfarer/digital-lean-framework/blob/main/CHANGELOG.md).

---

## Indice

1. [Step 0 — Orientamento Strategico](#step-0)
   - 0A — Identificare l'Unità di Flusso, Confini, Astrazione
   - 0B — Posizionamento sulla Matrice di Efficienza
   - 0C — Identificare bisogni diretti e indiretti
   - 0D — Catena cliente-fornitore interno
   - 0E — Visibilità del flusso (Pillar 5 Jidoka digitale)
2. [Step 1 — Selezione del Processo](#step-1)
3. [Step 2 — Digital Value Stream Map](#step-2)
4. [Step 3 — Muda Assessment](#step-3) **(fonte-aware)**
5. [Step 4 — Calcolo DLI](#step-4)
6. [Step 5 — Piano di Intervento](#step-5) **(matrice-aware, Jidoka-aware e fonte-aware)**
7. [Step 6 — Ri-assessment](#step-6)
8. [Formula DLI Composito](#formula)
9. [Tabella di Interpretazione](#interpretazione)

---

## <a name="step-0"></a>Step 0 — Orientamento Strategico

Prima di qualsiasi calcolo, rispondi a **cinque** domande fondamentali.

### 0A — Identificare l'Unità di Flusso, i Confini, il Livello di Astrazione

> Chi o cosa attraversa il processo? Quali sono i confini del processo che stai analizzando? A che livello di astrazione lo stai guardando?

Lo Step 0A dichiara tre cose:
- l'unità di flusso: chi o cosa attraversa il processo;
- i confini del sistema: dove inizia e dove finisce ciò che chiami "il processo";
- il livello di astrazione: macro, meso o micro.

I confini e il livello sono **scelte strategiche esplicite**, non assunzioni a priori.

**Unità di flusso.**

Domande da porre:
- "Descrivi il processo che vuoi analizzare in una frase."
- "Chi o cosa entra nel processo e chi o cosa ne esce trasformato?"
- "Se dovessi seguire un singolo 'oggetto' dall'inizio alla fine, cos'è?"

L'unità di flusso NON è lo strumento (il ticket, l'alert, il corso). È il valore che attraversa il processo.

| Dominio | Unità di flusso corretta | Unità di flusso SBAGLIATA |
|---|---|---|
| Cybersecurity | Il processo di business da garantire integro | L'alert, l'incidente, il ticket |
| IT and Digital Service Delivery | La richiesta dell'utente (il bisogno) | Il ticket IT |
| Leadership & People: formazione | Il bisogno di competenza → competenza applicata | Il corso, le ore di aula |
| Leadership & People: selezione | Il candidato → collaboratore produttivo | Il CV, la posizione aperta |
| Leadership & People: decisioni | La decisione da prendere | Il report, il meeting |
| AI Adoption | Il processo da accelerare o la nuova capacità da creare | Il modello, il prompt, la licenza |
| Digital Transformation Programs | Il processo di business da trasformare | Il progetto IT, la feature |

Se l'utente confonde l'unità di flusso con lo strumento, correggi:
> "Attenzione: stai descrivendo lo strumento (il ticket), non l'unità di flusso.
> L'unità di flusso è ciò che ha valore per il cliente del processo. Chi è il
> cliente? Di cosa ha bisogno?"

**Confini del sistema.**

Puoi leggere lo stesso processo con confini diversi. Ogni scelta produce un throughput time diverso e bisogni
indiretti diversi. Il throughput time è il tempo totale di attraversamento: lavorazione più attesa. Dichiara i confini
in modo esplicito prima di procedere.

Domande da porre:
- "Dove dichiariamo che il processo inizia? Il primo evento di avvio osservabile (es. apertura ticket), il bisogno latente del cliente (quando ha cominciato ad averne bisogno), o un punto intermedio?"
- "Dove dichiariamo che il processo finisce? Chiusura formale, validazione in produzione, conferma del cliente, assenza di problema per N giorni?"
- "Cosa stiamo cercando di vedere? Il processo come lo descrive il management, o il processo come lo vive il cliente?"

Confini diversi → throughput time diverso → piani d'intervento diversi. Non c'è una scelta giusta a priori. C'è una
scelta coerente con ciò che si vuole ottimizzare.

**Livello di astrazione.**

Domande da porre:
- "A che livello stiamo guardando il processo? Catena di team (macro), catena di ruoli dentro un team (meso), catena di attività dentro un ruolo (micro)?"
- "Per un primo assessment, di norma si sceglie il livello macro. Se emerge un bottleneck (collo di bottiglia) specifico, si scende di livello."

Output Step 0A:
- Unità di flusso: [cosa]
- Confini dichiarati: [da X a Y, con razionale]
- Livello di astrazione: [macro / meso / micro]

RED FLAG: se l'utente non sa rispondere alla domanda "dove inizia e dove finisce il processo", discuti prima i confini.
La discussione è già un output di valore. Se il dubbio resta, scrivi confini provvisori come ipotesi, con chi li conferma
e quando. Usa gli stessi confini per tutto l'assessment e confermali prima dello Step 4. Se cambiano, rifai le misure.

### 0B — Posizionamento sulla Matrice di Efficienza

> Dove sta il processo oggi sulla Matrice di Efficienza (flow × resource), e
> dove vuole essere il management (quadrante target)?

Lo Step 0B posiziona il processo sulla Matrice di Efficienza del Pillar 3 (DLF v2.5 Sezione 7.5). La matrice ha due
dimensioni indipendenti: flow (quanto scorre l'unità di flusso) e resource (quanto sono utilizzate le risorse).

Chiedi al management due cose:
- dove sta oggi il processo (quadrante attuale);
- dove vuole essere (quadrante target, cioè l'ambizione strategica).

L'output formale è: posizione attuale + target sulla matrice + frontiera raggiungibile preliminare.

**I quattro quadranti:**

| Quadrante | Flow | Resource | Tipologia di scelta |
|---|---|---|---|
| **Deserto** | Basso | Basso | Nessuno lo sceglie deliberatamente. Bisogna sempre uscirne. |
| **Isole** | Basso | Alto | Modello low-cost: il cliente paga il prezzo e accetta il flow basso. Scelta legittima (es. low-cost airline, fast food, retail discount). |
| **Oceano** | Alto | Medio/basso | Modello flow lean: il cliente paga la velocità. Lean classico. Servizi premium, B2B time-sensitive, sanità, IT critico. |
| **Stato Perfetto** | Alto | Alto | Asintoto teorico: ci si avvicina senza arrivarci. È un benchmark, non una destinazione realistica. |

**Domande per posizionare il processo ATTUALE:**
- "Quanto del throughput time è effettivamente lavoro vs attesa? (Flow alto/basso)"
- "Le risorse del team sono sature al 100% o hanno buffer di capacità? (Resource alto/medio/basso)"
- "Quando arriva un picco, cosa succede: si accumula coda (resource alto) o
  si riallocano risorse (resource medio con buffer)?"
- "Le metriche operative oggi misurano l'utilizzo o la velocità del flusso?"

**Domande per dichiarare il quadrante TARGET:**
- "Qual è il modello di business del processo? Il cliente paga la velocità o il prezzo?"
- Se il cliente paga la velocità, di solito il target è l'Oceano
- Se accetta il flow basso in cambio del prezzo, di solito il target è Isole
- Se il modello è misto, dividi il processo in famiglie di casi e scrivi un target per ciascuna
- Se il quadrante attuale è Deserto → il target è qualunque quadrante diverso

**Non c'è una scelta giusta a priori. C'è una scelta coerente con il modello di business.** Il framework non prescrive
il quadrante: aiuta a far emergere la scelta consapevole.

**Se il management non sa ancora dichiarare il target**, non fermare l'assessment. Scrivi un target provvisorio come
ipotesi, con chi lo conferma e quando. Gli Step 1-4 misurano il processo di oggi e restano validi. Prima di scegliere gli
interventi (Step 5), conferma il target o scegli azioni utili con qualunque target.

**Frontiera raggiungibile (preliminare):** la frontiera raggiungibile è il tetto realistico del processo. Osserva la
variabilità del processo e valuta questo tetto in modo qualitativo. Più alta è la variabilità, più bassa è la
frontiera. Esempi:
- Variabilità bassa → frontiera ALTA (ci si può avvicinare allo Stato Perfetto, ~90+)
- Variabilità media → frontiera MEDIA (parte alta del quadrante target, ~75-85)
- Variabilità alta → frontiera BASSA (solo parte bassa del quadrante target, ~60-70)

Questa valutazione è preliminare. Raffinala nello Step 2, quando hai mappato il VSM e raccolto i dati di fisica del
flusso. Il VSM (Value Stream Map) è la mappa del flusso di valore.

**RED FLAG**: se l'utente dichiara come target lo "Stato Perfetto" senza qualificarlo, intervieni:
> "Lo Stato Perfetto è un asintoto teorico: è un benchmark, non una destinazione. Ridichiariamo il target come Oceano,
> o come Isole se il modello è low-cost. Usiamo lo Stato Perfetto come direzione, non come obiettivo raggiungibile."

### 0C — Identificare bisogni diretti e indiretti

> Qual è il bisogno *diretto* dell'unità di flusso? Quali bisogni *indiretti*
> il processo sta generando perché il flow è basso?

Questa lente diagnostica fondamentale viene da *This is Lean* di Modig e Åhlström. Distingue due cose: il valore che
l'unità di flusso vuole davvero e il "lavoro di trazione" che il processo genera quando funziona male.

**Definizioni operative:**

- **Bisogno diretto**: il valore "duro" che il cliente/utente vuole davvero. Per un ticket IT: l'accesso ripristinato.
  Per un incidente di sicurezza: la mitigazione del rischio di business. Per una richiesta di formazione: la
  competenza applicabile.

- **Bisogno indiretto**: il valore "soft" che nasce *mentre l'unità di flusso aspetta o attraversa un processo lento*.
  Sono informazione, rassicurazione, aggiornamento, contatto. Quando il flow è veloce, questo bisogno sparisce. Quando
  il flow è lento, genera lavoro aggiuntivo: chiamate di sollecito, status update, dashboard di tracking, escalation,
  riunioni di review del backlog.

**Il punto chiave**: i bisogni indiretti non sono valore, sono **sintomo di flow basso**. Il lavoro che generano è
muda (spreco), anche se sembra "servizio al cliente".

**Domande da porre:**

- "Qual è il bisogno diretto dell'unità di flusso? Cosa vuole davvero
  ottenere il cliente del processo?"
- "Mentre il processo è in corso (lavorazione o attesa), il cliente
  contatta qualcuno per chiedere aggiornamenti? Quanto spesso?"
- "Ci sono dashboard, report di stato, riunioni di review backlog, o
  comunicazioni di status che esistono solo per gestire l'attesa?"
- "Ci sono escalation che si attivano quando il processo si dilunga? Quante?"
- "Se il processo chiudesse in metà del tempo attuale, quale di questi
  lavori sparirebbe?"

L'ultima domanda è la più utile. Separa il lavoro *generato* dal flow basso dal lavoro strutturale al processo.

**Red flag**: se l'utente dice "ma il customer support è valore per il cliente!", correggi:
> "C'è una distinzione importante. Il cliente chiede lo stato perché non sa a che punto è il suo ticket. Rispondergli
> NON è valore: è muda, generato da un processo che non gli ha ancora dato risposta. Se il ticket si chiudesse in 4
> ore invece che in 4 giorni, nessuno chiamerebbe per chiedere lo stato. Quel lavoro di support sparirebbe."

**Cosa farne**: usa i bisogni indiretti identificati per leggere il Muda Assessment (Step 3). Dai priorità di
intervento ai muda con bisogno indiretto associato. Se li elimini, elimini anche il lavoro di trazione. Vedi il campo
"Bisogno indiretto associato" nella Muda Checklist del DLF v2.5.

**Output 0C:**
```
0C — BISOGNI
• Bisogno diretto: [una frase]
• Bisogni indiretti generati: [elenco]
• Lavoro di trazione stimato: [% del tempo del team allocato a servire
  bisogni indiretti, se quantificabile]
• Muda più impattati dai bisogni indiretti: [da identificare nello Step 3]
```

### 0D — Catena cliente-fornitore interno

> Scomponi il processo nelle sue sotto-fasi. Per ognuna identifica: chi è il cliente interno, cosa gli consegni, quale
> bisogno indiretto generi in lui.

Lo Step 0D rende operativo il Pillar 2 del DLF v2.5 (Sezione 6). Eseguilo prima del VSM (Step 2), perché stabilisce
come leggere il processo e non solo cosa succede. Senza questo step, il VSM rischia di descrivere bene un processo
letto male. Il processo va letto come "catena di anelli di valore", non come "lista di task".

**Procedura operativa:**

1. Elenca le sotto-fasi del processo (di solito 4-8 step principali).
2. Per ciascuna sotto-fase, identifica il **cliente interno**, cioè lo step a valle: nome, ruolo, team. Se la risposta
   è vaga ("poi va in operations"), il pillar non è applicato: chiedi una risposta specifica.
3. Per ciascuna sotto-fase, identifica l'**output consegnato** al cliente interno: dato, documento, decisione,
   sistema. Indica l'oggetto concreto, non un'astrazione.
4. Per ciascuna sotto-fase, identifica il **bisogno indiretto generato** nel cliente interno: richieste di
   chiarimento, riconsegne, escalation, duplicazione di lavoro, status update.
5. Per ciascuna sotto-fase, applica il **test diagnostico Pillar 2**: "Se elimino questo output, il cliente finale se
   ne accorge?". Se la risposta è no, l'output è una convenzione interna che non serve più. Consideralo candidato
   all'eliminazione.

**Template della matrice catena interna:**

| Sotto-fase | Cliente interno | Output consegnato | Bisogno indiretto generato |
|---|---|---|---|
| [es. Triage Incident] | [Analista L2] | [Ticket classificato + log iniziali] | [Re-classificazione se severity imprecisa] |
| [es. Analisi L2] | [Specialista risoluzione] | [Diagnosi documentata] | [Domande per chiarimenti se diagnosi superficiale] |
| [...] | [...] | [...] | [...] |

**RED FLAG**: se una sotto-fase non ha un cliente interno chiaramente identificabile, è candidata come waste (spreco)
strutturale: Overprocessing o Inventory. Chiedi: se nessuno a valle riceve davvero qualcosa di utile, perché quella
sotto-fase esiste?

**Cosa farne**: completa la matrice della catena interna prima del VSM (Step 2). Il VSM ne estende le informazioni con
tempi, WIP (Work in Progress, il lavoro in corso) e variabilità. La matrice è cruciale anche per lo Step 3 (Muda
Assessment). I bisogni indiretti GENERATI internamente sono spesso più numerosi di quelli visibili al cliente finale.

**Output 0D:**
```
0D — CATENA CLIENTE-FORNITORE INTERNO
• Numero di sotto-fasi documentate: [N]
• Sotto-fasi senza cliente interno chiaro: [elenco — candidati a eliminazione]
• Bisogni indiretti generati lungo la catena: [conteggio totale per anello]
• Anelli più "rumorosi" (alto volume di bisogni indiretti generati): [elenco]
```

### 0E — Visibilità del Flusso — Pillar 5 Jidoka digitale

> Il processo è osservabile mentre funziona? Esistono soglie esplicite di anomaly detection (rilevamento delle
> anomalie)? Esiste un potere/dovere di "stop the line" (fermare il flusso)? I quality gate (controlli di qualità)
> sono built-in, cioè dentro il processo, o a valle?

Lo Step 0E applica il Pillar 5 del DLF (Sez 9 — Jidoka digitale). Il principio: un processo da migliorare deve essere
visibile mentre funziona, non solo a posteriori. Senza visibilità, ogni intervento è cieco: è "JIT senza Jidoka" (JIT:
Just in Time). È una delle cause principali per cui le iniziative lean falliscono.

**Le quattro domande di valutazione Jidoka digitale:**

| Dispositivo | Domanda | Livelli |
|---|---|---|
| Visual management | Esistono dashboard di flow real-time (throughput time corrente vs baseline, WIP per step, throughput dei bottleneck)? O solo dashboard di stato ("quanti ticket aperti")? | Sì = flow / Parziale / Solo stato / No dashboard |
| Andon / Anomaly detection | Esistono soglie esplicite su WIP, throughput time, SLA (Service Level Agreement, il livello di servizio concordato) con notifica automatica? O le anomalie emergono solo quando sono già gravi? | Soglie esplicite automatiche / Soglie ma manuali / Solo SLA / No soglie |
| Stop the line | Il team ha potere/dovere dichiarato di fermare il delivery se la qualità non regge? E nei fatti viene esercitato? | Dichiarato + esercitato / Dichiarato ma mai esercitato / Non esiste |
| Built-in quality | I quality gate sono al passo (pre-merge, in pipeline, pre-deploy) o a fine processo (UAT, User Acceptance Test, finale; audit a posteriori)? | Built-in / Misti / A valle |

Se nessuno sa rispondere a una domanda, scrivi `non valutato` e chi può rispondere. Non dedurre il livello.

Domande di approfondimento:
- "Se il flow devia significativamente *adesso*, qualcuno lo saprebbe nei prossimi 5 minuti? 30 minuti? Domani? La settimana prossima?"
- "Le dashboard esistenti sono alimentate per il team operativo (azione) o per il management (status)? Test: se la dashboard sparisse, il team operativo perderebbe la capacità di intervento?"
- "Quando un'anomalia viene rilevata, c'è un'azione automatica/predefinita o si avvia una catena di email e riunioni?"
- "Il framework di sicurezza, il QA (Quality Assurance) e la compliance sono integrati nel processo o sono controlli a fine processo?"

**RED FLAG dashboard di stato vs flow**: se la risposta a Visual Management è solo "abbiamo dashboard di stato",
dichiara il gap in modo esplicito: "Avete visibilità di status, non di flow. Per il DLF questo è un gap del Pillar 5.
Va affrontato nello Step 5, prima dei tre interventi."

**RED FLAG alert overload**: se l'utente dice "abbiamo decine di alert al giorno", chiedi quanti alert portano davvero
a un'azione. Se la risposta è "il 5-10%", non è anomaly detection: è rumore. Tara le soglie sulla baseline reale del
processo, non sui default del tool.

**RED FLAG stop-the-line teorico**: a volte il team dichiara di avere il "potere di bloccare il delivery", ma sotto la
pressione del business non lo esercita mai. È peggio dell'assenza del principio, perché crea l'illusione che il
dispositivo esista. In questo caso, dichiara in modo esplicito la deviazione tra teoria e pratica.

**Output 0E:**
```
0E — VISIBILITÀ DEL FLUSSO (Pillar 5)
• Visual management: [Sì = flow / Parziale / Solo stato / No dashboard]
• Anomaly detection: [livello con esempi di soglie]
• Stop the line: [Dichiarato+esercitato / Dichiarato non esercitato / Assente]
• Built-in quality: [Built-in / Misti / A valle]
• Gap Jidoka dominante: [quale dei 4 è più critico — orienta lo Step 5]
```

**Output complessivo Step 0:**
```
STEP 0 — ORIENTAMENTO STRATEGICO
• Processo: [nome]
• Unità di flusso: [cosa]
• Confini dichiarati: [da X a Y, con razionale]
• Livello di astrazione: [macro / meso / micro]
• Quadrante attuale sulla matrice: [Deserto/Isole/Oceano/Stato Perfetto]
• Quadrante target dichiarato: [...]
• Vettore di movimento: [da → a]
• Frontiera raggiungibile preliminare: [qualitativa, es. "~65 dato variabilità alta"]
• Bisogno diretto: [una frase]
• Bisogni indiretti generati: [elenco]
• Lavoro di trazione stimato: [% del tempo team]
• Matrice catena interna: [N sotto-fasi documentate]
• Visibilità del flusso (Jidoka): [4 livelli + gap dominante]
```

---

## <a name="step-1"></a>Step 1 — Selezione del Processo

Domande da porre:
- "Qual è il nome del processo?"
- "Dove inizia esattamente? (trigger di ingresso)"
- "Dove finisce esattamente? (output finale / condizione di completamento)"
- "Chi è l'owner del processo?"
- "Chi sono gli stakeholder principali?"
- "Quante persone/team sono coinvolti?"

**Output Step 1:**
```
STEP 1 — SELEZIONE
• Processo: [nome]
• Inizio: [trigger]
• Fine: [output/condizione]
• Owner: [chi]
• Stakeholder: [chi]
• Team coinvolti: [quanti, quali]
```

---

## <a name="step-2"></a>Step 2 — Digital Value Stream Map

Guida l'utente a mappare il processo end-to-end. Non serve un tool visuale: basta una lista strutturata.

Lo Step 2 raccoglie anche tre dati per leggere il processo con le Tre Leggi del Flusso (DLF v2.5, Sezione 7 — Pillar
3):

- **WIP per step** (Legge di Little): unità in coda o in lavorazione nello stesso momento
- **Bottleneck** (Legge dei Colli di Bottiglia): lo step che limita il processo, identificato con l'osservazione
- **Variabilità qualitativa** (Legge dell'Effetto della Variabilità): valutazione qualitativa, NON quantitativa

Per ogni STEP del processo, raccogli:
1. **Nome dello step**
2. **Chi lo esegue** (persona/team/sistema)
3. **Tool utilizzato** (se digitale)
4. **Tempo di lavorazione** (processing time — quanto dura il lavoro effettivo)
5. **Tempo di attesa** (waiting time — quanto si aspetta prima/dopo)
6. **Handoff** (a chi passa e come)
7. **Punto di decisione?** (sì/no — se sì, quali le opzioni)
8. **WIP medio**: unità in coda + in lavorazione, contate al momento dell'assessment. Esempio: "in media 15 ticket in
   coda + 3 in lavorazione = WIP 18"
9. **Variabilità qualitativa**: stabile / variabile / molto variabile, sia nei tempi di lavorazione sia negli arrivi

Suggerisci di procedere così:
> "Partiamo dall'evento di avvio. Cosa succede quando [unità di flusso] entra nel processo? Chi fa cosa? Con quale
> tool? Quanto tempo ci mette? Quanti sono già in coda davanti? I tempi sono stabili o variano? Poi cosa succede?"

Procedi uno step alla volta. Non chiedere tutto il processo in una volta sola.

### Identificazione del bottleneck

Dopo aver mappato tutti gli step, identifica il **bottleneck** del processo. Usa due segnali osservabili (Legge dei
Colli di Bottiglia):

1. **Dove si forma coda?** Cerca lo step con il WIP più alto, o lo step davanti al quale si accumula lavoro in attesa.
   Quello step è candidato bottleneck.
2. **Dove ci sono tempi morti a valle?** Se i sotto-processi dopo quello step aspettano, il bottleneck è confermato.

> Se l'utente ha difficoltà a identificare il bottleneck, chiedi:
> - "Se un'unità di flusso entrasse adesso, in quale step rimarrebbe in coda
>   più a lungo?"
> - "Se quello step lavorasse il doppio più veloce, il throughput del
>   processo raddoppierebbe? (se sì, è il bottleneck)"

Se il ritardo nasce da una data fissa, per esempio una riunione ogni due settimane, chiedi anche: "Senza quell'attesa il
throughput time scende?". Se sì, trattala come il vincolo, anche se il throughput non cambia.

**Attenzione**: il bottleneck non è sempre uno step di "lavoro" classico. Può essere:
- una **persona** (unica autorità di decisione);
- un **livello di approvazione**;
- un **rito** (es. board mensile che sblocca decisioni);
- un **sistema** (es. finestra di deployment settimanale);
- un **vincolo esterno** (es. SLA di fornitore).

### Valutazione della variabilità

> **IMPORTANTE — Natura della valutazione.** Nel DLF valuti la variabilità in modo **qualitativo, NON quantitativo**.
> Una misurazione rigorosa richiede dati di distribuzione su arrivi e tempi di processo: analisi statistica,
> coefficiente di variazione, eventualmente formula di Kingman. Questo è fuori dallo scope di un assessment DLI
> standard.
>
> La valutazione qualitativa basta a identificare la *presenza* del problema e a orientare gli interventi. Per
> *dimensionare* il problema serve l'analisi quantitativa. È un livello di maturità successivo del lean practitioner.

Domande qualitative da porre:

- "I tempi di lavorazione sono stabili o variano molto? Tra il tempo medio
  e il tempo massimo, quanto è la differenza?"
- "Gli arrivi sono prevedibili (cadenza regolare) o a picchi (es. tutti il
  lunedì, fine mese, dopo un rilascio)?"
- "Quando arriva un picco, cosa succede: si genera coda visibile?"
- "Le interruzioni esterne (escalation, urgenze, richieste fuori scope)
  sono rare o frequenti?"

Classifica la variabilità in tre livelli qualitativi:

- **Stabile**: tempi e arrivi prevedibili, pochi picchi, poche interruzioni.
- **Variabile**: scostamenti significativi rispetto alla media, picchi
  riconoscibili ma assorbibili.
- **Molto variabile**: scostamenti grandi, picchi imprevedibili, interruzioni esterne frequenti. Le code probabilmente
  crescono fuori controllo.

Se il caso sta fra due livelli, scegli il più variabile e scrivi perché.

### Decisione: gruppo, metodo o causa a monte

Le medie del gruppo possono nascondere due problemi. Prima di chiudere lo Step 2, poni due domande.

**Domanda 1 — "A parità di tipo di lavoro, le persone seguono lo stesso metodo e hanno tempi simili?"**
- **Sì**: usa il Cycle Time del gruppo e lavora sul gruppo.
- **No**: accendi il **warning Metodo**. Il dato del gruppo non basta: qualcuno può compensare gli altri. Confronta i
  modi di lavorare. Valuta con attenzione Unused Talent (#8) nello Step 3. Poi definisci uno standard con il team.
  Se il metodo lo conosce una sola persona, segnala anche il **lock-in interno**: con il turnover la conoscenza si perde.

**Domanda 2 — "Le richieste nascono da problemi che abbiamo generato noi, anche diversi tra loro?"**
- **No**: lavora sul processo.
- **Sì**: accendi il **warning Causa radice**. Il processo può funzionare bene e curare solo il sintomo. Classifica le
  richieste per origine. Poi cerca la causa a monte, dove il problema nasce.

I due warning possono essere accesi insieme. Non entrano nella formula del DLI: orientano lo Step 5. Se mancano i dati
per rispondere, scrivi "non valutato".

> **Attenzione**: confronta i metodi, non valutare le persone. Raccogli i dati in forma aggregata o anonima. Se serve
> una misura per persona, verificala prima con le funzioni HR e legale.

Alla fine, calcola le metriche aggregate:
- **Throughput time totale** = somma di tutti i tempi (lavorazione + attesa)
- **Processing time totale** = somma solo dei tempi di lavorazione
- **Numero di handoff totali**
- **Numero di tool coinvolti**
- **Numero di livelli di approvazione**
- **Dipendenze esterne**
- **WIP totale**: somma dei WIP per step. In alternativa, usa il WIP del bottleneck come stima del WIP del sistema
- **Bottleneck identificato**: step + descrizione
- **Variabilità complessiva**: stabile / variabile / molto variabile

Questi numeri servono per:
- Il calcolo DLI (Step 4): throughput time, handoff, tool, approvazioni, dipendenze
- Il piano d'intervento (Step 5): WIP, bottleneck e variabilità orientano la priorità degli interventi

**Output Step 2:**
```
STEP 2 — VALUE STREAM MAP
[Tabella step-by-step con colonne: nome, chi, tool, processing, waiting,
 handoff, decisione, WIP, variabilità]

METRICHE AGGREGATE:
• Throughput time: [X ore/giorni]
• Processing time: [X ore/giorni]
• Handoff: [N]
• Tool: [N]
• Livelli approvazione: [N]
• Dipendenze esterne: [N]

METRICHE DI FISICA DEL FLUSSO (orientano lo Step 5, non entrano nel DLI):
• WIP totale: [valore]
• Bottleneck identificato: [step] — segnali: [coda davanti / tempi morti dopo]
• Variabilità complessiva: [stabile / variabile / molto variabile]
  (valutazione qualitativa)

WARNING (orientano lo Step 5, non entrano nel DLI):
• Metodo: [acceso / spento / non valutato] — evidenza: [differenze tra i modi di lavorare]
• Causa radice: [acceso / spento / non valutato] — evidenza: [origine delle richieste]
```

---

## <a name="step-3"></a>Step 3 — Muda Assessment (fonte-aware)

Per questo step, usa la [Muda Checklist](muda-checklist.md). Segui la guida dettagliata per ciascun muda.

Scoring: 0 = assente, 1 = lieve, 2 = moderato, 3 = grave. Sostieni ogni punteggio con almeno una evidenza concreta.

**Lettura fonte-aware**: assegna il punteggio ai 9 muda. Poi collega i muda dominanti (score ≥ 2) alle **tre fonti di
inefficienza** (DLF v2.5 Sez 8.1). Le tre fonti sono la lettura causale: spiegano *perché* i muda emergono e *dove*
intervenire per eliminarli alla radice.

**Mappa muda → fonte di inefficienza:**

| Fonte di inefficienza | Muda tipicamente generati |
|---|---|
| **1. Lungo throughput time** — l'unità di flusso resta nel sistema più del necessario | Waiting (#2), Inventory (#6) |
| **2. Troppe unità di flusso in processo (WIP alto)** — il sistema gestisce molte cose contemporaneamente | Overprocessing (#1), Inventory (#6), Unused Talent (#8), Perfection Trap (#9) |
| **3. Troppi riavvii/handoff per unità di flusso** — perdita di contesto a ogni passaggio | Transport (#7), Defects (#4), Motion (#5), Overproduction (#3) |

La mappa è tipica, non automatica: verifica l'associazione con le evidenze del caso.

Le tre fonti sono interconnesse. Un sistema concentrato solo sulla resource efficiency tende ad averle tutte e tre
insieme. Di solito, però, *una è dominante*: quella che genera la maggioranza dei muda gravi osservati.
Se il conteggio e le prove del caso non coincidono, valgono le prove: scrivi quali e perché.

**Output Step 3:**
```
STEP 3 — MUDA ASSESSMENT (fonte-aware)
• Score 9 muda: [tabella muda → score → evidenze]
• Muda dominanti (score ≥ 2): [elenco]
• Mappa muda → fonte di inefficienza: [tabella]
• Fonte di inefficienza dominante: [Lungo throughput time / WIP alto / Molti riavvii]
• Razionale: [perché questa è dominante — quali muda risalgono ad essa]
```

La fonte dominante orienta lo Step 5. Con gli interventi prioritari aggredisci la fonte, non solo i sintomi (i singoli
muda).

---

## <a name="step-4"></a>Step 4 — Calcolo DLI

> **Nota**: le 4 dimensioni del DLI composito sono Waste Score, Flow Ratio, Complexity Score e Value Alignment. Le tre
> metriche di fisica del flusso dello Step 2 (WIP, bottleneck, variabilità) NON entrano nel calcolo del DLI. Orientano
> il piano d'intervento dello Step 5 e diventano metriche di sprint per il Kaizen. Sono complementari al DLI, non lo
> sostituiscono.

### 4 Dimensioni

**1. Waste Score**
- Input: somma dei punteggi dei 9 muda (range 0-27)
- Normalizzazione: (1 - WasteScore/27) × 100
- Risultato: 0 (critico) → 100 (pulito)

**2. Flow Ratio**
- Input: dal Value Stream Map (Step 2)
- Formula: (Processing time / Throughput time) × 100
- Processing time: tutto il lavoro effettivo, anche quello non a valore. Il lavoro non a valore si legge nel Value
  Alignment e nel Waste Score
- Risultato: 0% → 100% (ideale)

**3. Complexity Score**
- Input: dal Value Stream Map (Step 2)
- Formula: (N tool × 1) + (N handoff × 2) + (livelli approvazione × 3) + (dipendenze esterne × 2)
- Benchmark di riferimento:
  - Processo semplice: < 15
  - Processo medio: 15-30
  - Processo complesso: > 30
- Normalizzazione inversa: (1 - Score/Benchmark_max) × 100
  - Benchmark_max: definire con l'utente (default 50 per processo IT standard). Usa lo stesso valore in ogni ricalcolo
  - Se Score > Benchmark_max, il risultato è 0 (non negativo)

**4. Value Alignment**
- Classifica ogni attività nel Value Stream Map:
  - **Tipo A**: collegata direttamente a outcome di valore per il cliente/utente
  - **Tipo B**: necessaria ma non a valore (compliance, governance, admin)
  - **Tipo C**: non a valore e non necessaria (waste puro)
- Formula: (attività Tipo A / totale attività) × 100
- Se chi possiede il processo classifica un'attività in modo diverso da queste definizioni, usa il suo dato, scrivi anche il
  DLI con la definizione e chiedi conferma
- Le attività Tipo C sono candidati immediati per eliminazione

### <a name="formula"></a>Formula DLI Composito

```
DLI = (Waste Score norm. × 0.30) + (Flow Ratio × 0.30) +
      (Complexity Score norm. inv. × 0.20) + (Value Alignment × 0.20)
```

Range: 0-100.

### <a name="interpretazione"></a>Tabella di Interpretazione

Le soglie orientano, non decidono. Leggi sempre le quattro dimensioni, la frontiera e il contesto. Vicino a una soglia
conta la direzione più del numero. Per scegliere la fascia arrotonda il DLI all'intero più vicino (da 0,5 in su): 30,4 è
nella prima fascia, 30,5 nella seconda.

| DLI | Stato | Azione tipica |
|---|---|---|
| 0-30 | **CRITICO** — waste sistemico, flow bloccato | Intervento urgente. Sprint Kaizen su quick win. |
| 31-55 | **IN DIFFICOLTÀ** — waste significativo, flow parziale | Assessment completo dei 9 muda. Piano di remediation. |
| 56-75 | **IN PROGRESSO** — miglioramenti visibili | Kaizen continuo. Focus su FLOW e Value Alignment. |
| 76-100 | **ECCELLENTE** — processo lean | Mantenimento e innovazione. Best practice da condividere. |

**Output Step 4:**
```
STEP 4 — DLI SCORECARD
• Waste Score: [raw]/27 → normalizzato: [X]/100
• Flow Ratio: [X]%
• Complexity Score: [raw] (benchmark: [Y]) → normalizzato: [X]/100
• Value Alignment: [X]% ([N] attività tipo A su [N] totali)

DLI COMPOSITO: ([W]×0.30) + ([F]×0.30) + ([C]×0.20) + ([V]×0.20) = [TOTALE]/100
STATO: [Critico/In difficoltà/In progresso/Eccellente]
AZIONE PROPOSTA: [dalla tabella, adattata al caso — motivo]
```

---

## <a name="step-5"></a>Step 5 — Piano di Intervento

Dai risultati del Muda Assessment e del DLI, identifica i 3 waste con l'impatto maggiore.

Per ciascun intervento:
1. **Muda target**: quale dei 9 muda aggredisci
2. **Intervento concreto**: cosa fai (in una frase)
3. **Owner**: chi è responsabile
4. **Metrica di successo**: come misuri che ha funzionato
5. **Sprint target**: in quale sprint lo fai
6. **Dimensione DLI impattata**: quale delle 4 dimensioni migliora
7. **Leva fisica del flusso**: quale delle tre leve muovi: bottleneck, WIP, variabilità (o nessuna, se applicabile)
8. **Done when**: criterio di completamento

Principio "affettare l'elefante": se un intervento richiede > 2 settimane, dividilo in sotto-interventi da 2 settimane
ciascuno.

### Pareto (regola 80-20) — Scegli i candidati

Poche cause generano di solito la maggior parte dell'effetto. Usa il Pareto prima della regola di priorità:

1. Elenca le cause: muda, step, tipi di richiesta o famiglie di casi.
2. Misura l'effetto di ciascuna con una sola unità: ore perse, richieste, errori o costo.
3. Ordinale dalla più grande alla più piccola e somma le quote.
4. Prendi le poche cause che arrivano a circa l'80% dell'effetto. Sono gli interventi candidati.

Esempio: su 100 richieste, 50 nascono da un modulo poco chiaro, 30 da accessi scaduti e 20 da dodici cause diverse. Le
prime due cause fanno l'80%: parti da lì.

- **L'80-20 è un orientamento**, non una soglia fissa.
- **I rischi gravi non si scartano.** Persone, dati, sicurezza e leggi restano candidati anche se il caso è raro.
- **Se le cause pesano tutte allo stesso modo**, il Pareto non aiuta: cerca una causa comune a monte.
- **Se mancano i dati**, usa una stima dichiarata e raccogli la misura nel primo sprint.

Il Pareto dice quali cause affrontare. La regola di priorità qui sotto dice in quale ordine.

### Regola di priorità — Bottleneck → WIP → Variabilità

Se hai più interventi candidati a parità di impatto sul DLI, parti da questo ordine. Deriva dalle Tre Leggi del Flusso:

**1. PRIMO — Aggredisci il bottleneck.** È la leva con il rapporto impatto/effort (sforzo) più alto. Se ottimizzi uno
step che NON è il bottleneck, il throughput del processo non cambia. Un intervento può eliminare il bottleneck,
allargarlo o spostarlo dove pesa meno. In questi casi, di norma, viene prima degli altri.

**2. SECONDO — Riduci il WIP.** Per la Legge di Little, ridurre il WIP accorcia direttamente il throughput time. Metti
un cap (limite massimo) a quanto può essere "in corso" nello stesso momento. Usa un sistema pull invece di push: il
lavoro entra quando c'è capacità. Limita backlog e progetti concorrenti.

**3. TERZO — Riduci la variabilità.** Standardizza il processo. Crea buffer di capacità che assorbono i picchi.
Elimina le interruzioni esterne. L'effetto è a medio termine: il sistema diventa prevedibile e meno sensibile
all'utilizzo.

Gli interventi che non muovono nessuna delle tre leve sono validi, ma vanno dopo. Esempio: eliminare un report inutile
riduce il muda di Overproduction e migliora il Value Alignment. **Di norma il primo intervento dello sprint muove una
delle tre leve fisiche.** Se manca la visibilità del flusso, si crea prima quella (vedi "Azioni Jidoka-aware").

**L'ordine è un'indicazione.** Un altro intervento può venire prima, per esempio per un rischio sulle persone, un cliente in
difficoltà o un team che ha bisogno di un primo risultato. Scrivi il motivo e quando torni al bottleneck.

### Matrice di prioritizzazione

Classifica ogni intervento candidato su 2 assi:
- Impatto sul valore: basso / medio / alto
- Complessità di intervento: bassa / media / alta

Parti dal quadrante alto impatto + bassa complessità (quick win lean, cioè risultati rapidi). **Se più
interventi stanno nello stesso quadrante**, scegli quello che muove la leva fisica più alta nell'ordine bottleneck →
WIP → variabilità.

### Azioni matrice-aware

La regola di priorità bottleneck → WIP → variabilità è il primo livello dello Step 5. Il secondo livello sono le
azioni concrete, che dipendono dalla transizione di quadrante dichiarata nello Step 0B. Usa questa mappa Da → A:

| Transizione | Diagnosi | Azioni concrete |
|---|---|---|
| **Da Deserto a qualunque** | Il Deserto è l'unica posizione che nessuno sceglie deliberatamente. Bisogna uscirne. | Sempre: cap WIP, attacco al bottleneck, prima standardizzazione. Poi azioni specifiche secondo il target. |
| **Verso Isole** (low-cost) | Scelta legittima quando il cliente accetta il flow basso in cambio del prezzo. La coda è parte del prodotto. | Spinta sull'utilizzo delle risorse, accettazione esplicita del flow basso, gestione della coda come capacità prevedibile. Elimina comunque i bisogni indiretti residui. |
| **Verso Oceano** (flow lean) | Scelta quando il cliente paga la velocità. Il passaggio da Isole a Oceano è il cambio di paradigma più duro: richiede una riduzione temporanea dell'utilizzo. | Cap WIP rigoroso, buffer di capacità, attacco al bottleneck e alla variabilità. Comunica in modo esplicito che l'utilizzo si abbasserà: è normale, non è una regressione. |
| **Verso Stato Perfetto** | Asintoto. La variabilità abbassa la frontiera e impedisce di arrivarci pienamente. | Riduzione drastica della variabilità di domanda (smoothing, cioè distribuzione uniforme degli arrivi; pull) e di lavorazione (standardizzazione, automazione delle parti deterministiche). Dichiara apertamente che è un benchmark, non una destinazione. |
| **Mantenimento** | Posizione raggiunta in coerenza con la strategia. | Sprint Kaizen di mantenimento, monitoraggio delle metriche di fisica del flusso, codifica come best practice. Attenzione al ritorno alle vecchie abitudini sotto pressione di breve termine. |

**Verifica di compatibilità**: controlla se ogni intervento è coerente con la transizione verso il quadrante target. Se non
lo è, cambialo oppure scrivi perché serve e per quanto tempo. Esempi:
- Transizione Isole → Oceano + intervento "saturare ulteriormente il team" = INCOERENTE (peggiora il flow)
- Transizione Isole → Oceano + intervento "cap WIP" = COERENTE (libera flow)
- Transizione Deserto → Isole + intervento "spingere utilizzo" = COERENTE (modello low-cost)

### Dichiarazione della frontiera raggiungibile

Considera la variabilità rilevata nel processo (qualitativa). Poi dichiara in modo esplicito la **frontiera
raggiungibile**, cioè il tetto realistico del DLI nel quadrante target. Questo serve a:
- Interpretare correttamente il DLI: leggi il numero come % della frontiera, non come % dell'ideale teorico
- Calibrare le aspettative del management: lo Stato Perfetto è inaccessibile finché la variabilità non scende
- Orientare lo sprint successivo: se lo sprint riduce la variabilità, la frontiera si alza

Esempio: "Frontiera raggiungibile con variabilità alta: ~70/100. DLI attuale 32 → 46% della frontiera realistica. DLI
target post-sprint 56 → 80% della frontiera realistica."

### Azioni Jidoka-aware

Il terzo livello dello Step 5 è il Pillar 5 (Jidoka digitale): controlla che gli interventi dello sprint siano coerenti con
esso. Usa tre indicazioni:

**Indicazione 1 — Visibilità del flusso minima**: ogni sprint ha una dashboard di flow (non di stato) accessibile al
team operativo. Controlla il gap dominante dello Step 0E. Se manca il visual management di flow, di norma **la prima azione dello sprint è introdurre la dashboard
di flow**. Viene prima dei tre
interventi e non conta fra i tre: non toglie il posto a una causa. Non puoi accelerare il flow se non lo vedi mentre funziona.

Per partire basta poco: tre numeri aggiornati a mano su un foglio visibile (throughput time, WIP, throughput). Se
serve costruire o comprare uno strumento, quello è un intervento e conta fra i tre. Se c'è
un'urgenza, l'intervento può partire insieme a questa visibilità minima.

**Indicazione 2 — Anomaly detection con soglie**: in ogni sprint, dichiara almeno una soglia di anomaly detection attiva
sulle metriche di flow (WIP, throughput time, throughput). Tara le soglie sulla baseline, non sui default del tool.

**Indicazione 3 — Quality gate built-in**: controlla i quality gate rilevati nello Step 0E. Se sono solo a valle, di norma almeno
uno dei 3 interventi dello sprint ne sposta uno da "a valle" a "built-in". Esempio: controllo pre-merge invece di
UAT finale.

### Azioni fonte-aware

Incrocia la fonte di inefficienza dominante (Step 3) con i muda target. **Gli interventi prioritari aggrediscono la
fonte, non solo i sintomi.**

| Fonte dominante | Azione strutturale prioritaria |
|---|---|
| Lungo throughput time | Riduci il throughput time complessivo: elimina le attese (waiting), riduci gli handoff inutili, esegui in parallelo le attività indipendenti. |
| WIP alto | Metti un cap esplicito al WIP di ogni step. Usa un sistema pull al posto di push. Blocca i nuovi item finché il WIP corrente non scende. |
| Molti riavvii/handoff | Riduci gli handoff (unisci gli step ridondanti). Definisci tra gli step una Definition of Done vincolante (cosa il cliente interno *deve* ricevere). Standardizza il passaggio (template, runbook). |

### Azioni sui warning dello Step 2

Se un warning è acceso, di norma almeno uno dei tre interventi agisce sulla sua causa. L'ordine degli interventi non
cambia.

| Warning acceso | Azione |
|---|---|
| **Metodo** | Confronta i modi di lavorare con il team. Scegli il metodo migliore, scrivilo come standard e trasferiscilo a tutti. Con lock-in interno, rendi autonoma almeno una seconda persona. |
| **Causa radice** | Classifica le richieste per origine. Coinvolgi chi possiede il processo a monte. Scegli le cause con il Pareto. |

### Criterio di scelta finale

Un solo intervento può rispondere a più criteri: non servono tre interventi per tre indicazioni. Usa i criteri in
quest'ordine: vedere, scegliere, ordinare, confrontare, ragionare (DLF Sez 11.7).

Tra due interventi simili, preferisci quello che soddisfa più condizioni:
- attacca la fonte dominante;
- muove una leva fisica (bottleneck/WIP/variabilità);
- è coerente con la transizione sulla matrice;
- elimina un muda con bisogno indiretto "Sì" (doppio dividendo).

Prima di chiudere il piano chiedi: "Cosa sappiamo di questo caso che i criteri non dicono?". Se la risposta cambia
l'ordine o la scelta, scrivilo nell'output.

**Output Step 5:**
```
STEP 5 — PIANO DI INTERVENTO (matrice-aware, Jidoka-aware e fonte-aware)

PARETO: [cause scelte] = [X]% dell'effetto totale — unità: [ore / richieste / errori / costo] — [misura / stima]

INTERVENTO 1 (il primo da fare):
• Muda target: [muda]
• Fonte di inefficienza aggredita: [Lungo TT / WIP / Riavvii]
• Intervento: [cosa]
• Owner: [chi]
• Metrica di successo: [come misuri]
• Sprint target: [sprint #N]
• Dimensione DLI impattata: [quale]
• Leva fisica del flusso: [bottleneck / WIP / variabilità / nessuna]
• Azione matrice-aware (transizione [X]→[Y]): [tipo azione coerente]
• Componente Jidoka: [dashboard di flow introdotta / soglia attivata / quality gate spostato a built-in]
• Done when: [criterio]

INTERVENTO 2: [...stessi campi...]
INTERVENTO 3: [...stessi campi...]

ORDINE SCELTO: il primo intervento [crea la visibilità di flusso, se manca / muove bottleneck, WIP o variabilità / altro].
SFUMATURE DEL CASO: [cosa i criteri non dicono — chi lo dice — come cambia la scelta].
SCELTA DIVERSA DALL'INDICAZIONE: [nessuna / fatto, motivo, rischio accettato e da chi, segnale o data di revisione].
IPOTESI DA VERIFICARE: [numero, fascia, la scelta cambia?, come e quando si misura].
FONTE DOMINANTE AGGREDITA: [quale fonte, da quali interventi].
WARNING AGGREDITI: [Metodo / Causa radice / nessuno acceso — da quali interventi].
COERENZA JIDOKA: dashboard di flow attiva? Soglie attive? Quality gate built-in attivi? [sì/parziale/no]
COERENZA MATRICE: interventi coerenti con la transizione [X]→[Y]? [sì / no: quale e perché].

FRONTIERA RAGGIUNGIBILE:
• Variabilità attuale: [stabile/variabile/molto variabile]
• Frontiera attuale: ~[X]/100 nel quadrante target [Y]
• DLI attuale [Z] = [Z/X*100]% della frontiera realistica
• Frontiera attesa post-sprint: ~[X']/100 (se lo sprint riduce la variabilità)
• DLI target post-sprint [Z'] = [Z'/X'*100]% della frontiera post-sprint
```

**Esempi pratici:**

- *Quick win sul bottleneck*: il bottleneck è "approvazione manuale del responsabile compliance". Intervento: delegare
  l'approvazione delle richieste sotto-soglia. Alta leva, bassa complessità → primo intervento dello sprint.
  **Coerenza matrice**: coerente con la transizione Isole/Deserto → Oceano.

- *Quick win sul WIP*: il team ha 30 ticket aperti contemporaneamente. Intervento: cap a 15 ticket attivi, gli altri
  vanno in coda esplicita. Alta leva, bassa complessità → secondo intervento. **Coerenza matrice**: coerente con la
  transizione verso Oceano (riduce l'utilizzo).

- *Intervento medio sulla variabilità*: gli arrivi sono concentrati il lunedì mattina. Intervento: distribuire le
  richieste con appuntamenti. Media leva, media complessità → da pianificare in uno sprint successivo. **Coerenza
  matrice**: ALZA la frontiera raggiungibile. È rilevante per qualunque transizione verso quadranti più alti.

---

## <a name="step-6"></a>Step 6 — Ri-assessment

Alla fine di ogni sprint Kaizen (2 settimane):
1. Ricalcola il DLI con gli stessi criteri della baseline
2. Confronta: DLI pre vs DLI post
3. Per ogni dimensione, documenta il delta. Confronta anche ogni famiglia di casi: se togli i casi veloci, la media
   dei tempi sale anche quando il processo migliora
4. Documenta il delta sulle leve fisiche del flusso. Il bottleneck si è eliminato, allargato, spostato? Il WIP si è
   ridotto? La variabilità qualitativa è migliorata?
5. Documenta il movimento sulla Matrice di Efficienza:
   - Il quadrante è cambiato? Ci si è avvicinati al target?
   - Il vettore di movimento si è spostato?
   - La frontiera raggiungibile si è alzata (se si è ridotta la variabilità)?
   - Il DLI letto come % della frontiera è migliorato?
6. Documenta il delta sui bisogni indiretti generati: il "lavoro di trazione" è sceso? Stima, in modo qualitativo o
   quantitativo, il tempo del team allocato a status update, escalation e dashboard
7. Documenta le lesson learned (cosa hai imparato): cosa ha funzionato, cosa no
8. Decidi il prossimo sprint

**Output Step 6:**
```
STEP 6 — RI-ASSESSMENT — Sprint #[N]

DLI PRE: [X] → DLI POST: [Y] → DELTA: [+/-Z]

DETTAGLIO DIMENSIONI DLI:
• Waste Score: [pre] → [post] (Δ [+/-])
• Flow Ratio: [pre] → [post] (Δ [+/-])
• Complexity Score: [pre] → [post] (Δ [+/-])
• Value Alignment: [pre] → [post] (Δ [+/-])

LEVE FISICHE DEL FLUSSO:
• Bottleneck: era [step X] → ora è [step Y / eliminato / spostato]
• WIP: era [valore] → ora è [valore] (Δ [+/-])
• Variabilità: era [stabile/variabile/molto variabile] → ora è [...]

MATRICE DI EFFICIENZA:
• Quadrante pre: [...]
• Quadrante post: [...]
• Vettore di movimento: [da → a]
• Frontiera raggiungibile pre: ~[X]
• Frontiera raggiungibile post: ~[Y] (se la variabilità si è ridotta, la frontiera si è alzata)
• DLI interpretato pre: [Z]% della frontiera pre
• DLI interpretato post: [Z']% della frontiera post

BISOGNI INDIRETTI:
• Lavoro di trazione pre: [%]
• Lavoro di trazione post: [%]
• Delta: [+/-]

LESSON LEARNED:
• Cosa ha funzionato: [...]
• Cosa non ha funzionato: [...]
• Cosa cambiamo: [...]
• Cosa le metriche non dicono: [...]
• Ipotesi verificate: [ipotesi → misura → la scelta cambia?]
• Scelte diverse dall'indicazione: [segnale di revisione scattato? sì/no → azione]
```
