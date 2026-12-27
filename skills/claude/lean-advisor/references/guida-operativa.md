# Digital Lean Framework — Guida Operativa

**Versione 1.5** · Dicembre 2026 · Allineata a DLF v2.5 · Autore: [Alessio Setaro](https://www.linkedin.com/in/alessiosetaro/)

*Meno complessità, più risultati.* — Il manuale che spiega come applicare il DLF.

DLF — Digital Lean Framework © 2026 Alessio Setaro · [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)

---

# Come usare questa guida

Questa è la Guida Operativa del Digital Lean Framework (DLF). Non riscrive il framework: è il manuale di istruzioni per applicarlo. Il DLF v2.5 dice COSA fare. Questa guida dice COME farlo, passo dopo passo.

## Principio guida

*Se dopo aver letto una sezione della guida, il lettore non sa ESATTAMENTE cosa fare come primo passo, la sezione ha fallito.*

## Struttura ricorrente

Ogni sezione operativa segue la stessa struttura in 7 elementi:

| **Elemento** | **Descrizione** |
| --- | --- |
| **COSA FARE** | L'azione concreta da eseguire |
| **COME FARLO** | Istruzioni passo-passo, metodo, sequenza |
| **CON CHI** | Ruoli coinvolti e responsabilità |
| **QUANTO TEMPO** | Stima realistica (non ottimistica) |
| **COSA NE ESCE** | Output atteso con esempio concreto |
| **COME SI MISURA** | Metrica di successo |
| **TEMPLATE** | Checklist o template di supporto |

## Sequenza consigliata

Se è la prima volta che applichi il DLF, segui questa sequenza:

- **Legge Zero (Sezione 1)**: classifica il processo. Poi decidi il percorso.

- **Assessment DLI (Sezione 2)**: misura la salute lean del processo. L'assessment include le tre metriche di fisica del flusso e il posizionamento sulla Matrice di Efficienza.

- **Muda Scan (Sezione 3)**: identifica gli sprechi specifici e i bisogni indiretti che generano.

- **Sprint Kaizen (Sezione 4)**: struttura gli interventi in sprint da 2 settimane. Per ogni sprint indica la leva fisica impattata e il movimento atteso sulla Matrice di Efficienza.

- **Matrice FLOW (Sezione 5)**: prioritizza gli interventi sul flusso in modo bottleneck-aware, cioè partendo dal collo di bottiglia. Nota: la Matrice FLOW è la matrice impatto/complessità di prioritizzazione. NON è la Matrice di Efficienza del Pillar 3 (vedi glossario).

Le Sezioni 6 e 7 sono di riferimento. La Sezione 6 contiene le guide rapide per i 4 operational tracks e il transversal layer. La Sezione 7 contiene le istruzioni per il Lean Advisor AI.

## Glossario rapido

| **Termine** | **Significato** |
| --- | --- |
| **DLF** | Digital Lean Framework |
| **DLI** | Digital Lean Index: indice composito di salute lean (0-100) |
| **Muda** | Spreco: qualsiasi attività che consuma risorse senza creare valore |
| **Value Stream** | Flusso di valore: la sequenza di attività dal trigger all'output |
| **Kaizen** | Miglioramento continuo a piccoli passi |
| **Flow Ratio** | % del tempo totale che è effettivamente lavoro (non attesa) |
| **Legge Zero (Pillar 1)** | Il processo prima della tecnologia |
| **Catena cliente-fornitore interno (Pillar 2)** | Ogni step del processo è cliente del precedente e fornitore del successivo. L'esigenza del cliente finale (unità di flusso) si propaga lungo tutta la catena |
| **Tre Leggi del Flusso (Pillar 3)** | Le tre leggi fisiche che governano qualsiasi processo: Legge di Little, Legge dei Colli di Bottiglia, Legge dell'Effetto della Variabilità |
| **Matrice di Efficienza (Pillar 3)** | Matrice strategica flow × resource. Flow è la velocità con cui l'unità di flusso attraversa il processo. Resource è il livello di utilizzo delle risorse. Ha quattro quadranti: Deserto, Isole, Oceano, Stato Perfetto. La variabilità abbassa la sua frontiera curva |
| **Quadranti della matrice** | Deserto (basso flow, basso resource: da uscire), Isole (basso flow, alto resource: scelta low-cost legittima), Oceano (alto flow, resource medio/basso: lean classico), Stato Perfetto (asintoto teorico) |
| **Frontiera raggiungibile** | Il tetto realistico di posizionamento nella matrice, dato il livello di variabilità qualitativa del processo. Più alta la variabilità, più bassa la frontiera |
| **Bisogni diretti/indiretti (Pillar 4)** | Bisogno diretto: il valore "duro" che l'unità di flusso vuole. Bisogno indiretto: il valore "soft" che nasce mentre l'unità di flusso attende (informazione, status, escalation). È un sintomo di flow basso |
| **Lavoro di trazione** | Il lavoro generato dai bisogni indiretti. Non sarebbe necessario se il flow fosse veloce |
| **WIP / Cycle Time / Throughput Time** | WIP (Work in Progress): il lavoro in corso, cioè le unità in coda e in lavorazione. Cycle Time: l'intervallo medio tra due unità completate. Throughput Time: il tempo totale di attraversamento del processo |
| **Bottleneck** | Collo di bottiglia: lo step del processo con la capacità minore. Governa il throughput (le unità completate per unità di tempo) dell'intero processo |
| **Variabilità qualitativa** | Valutazione qualitativa (stabile/variabile/molto variabile) di quanto i tempi di arrivo e di lavorazione variano |
| **Prossimità al cliente** | Sotto-principio di VALUE: il bisogno reale si comprende solo standoci vicino. È il gemba walk (osservare il lavoro dove avviene) applicato al digitale |
| **Tassonomia comunicazione** | Quattro tipi: rituale e strutturata (valore), di servizio (valore solo se non sostituisce la correzione del processo), di trazione (muda) |

# 1. Legge Zero — Workflow Operativo

*Non partire mai dalla tecnologia per plasmare il processo. Parti dal processo per scegliere la tecnologia.*

**Come leggere le regole di questa Guida.** Servono a ragionare, non a decidere al posto tuo. Leggi, contratti e diritti delle persone sono vincoli. Formule, definizioni e prove sono il metodo comune. Tutto il resto (soglie, priorità, percorsi) è un'indicazione: puoi scegliere altro, se scrivi fatto, motivo, rischio accettato e segnale di revisione (DLF Sez 3.3).

**COSA FARE:** Classifica il processo in uno dei 3 percorsi (A, B, C). Segui i 4 step del percorso scelto. In ogni step, rispondi alle domande indicate. Alla fine compila un Decision Record strutturato, cioè la scheda della decisione.

| **Elemento** | **Dettaglio** |
| --- | --- |
| **CON CHI** | Owner del processo + 1-2 persone che vivono il processo ogni giorno |
| **QUANTO TEMPO** | 45-90 minuti per la prima sessione (classificazione e primi 2 step). 30-60 minuti per gli step successivi. Totale: 2-3 ore distribuite su 1-2 sessioni. |
| **COSA NE ESCE** | Un Decision Record: percorso scelto, evidenze raccolte, decisione motivata, prossimo passo. |
| **COME SI MISURA** | Il processo ha un Decision Record completato prima di qualsiasi scelta tecnologica o metodologica. |

## 1.1 Decision Tree — Quale percorso?

Poni questa prima domanda:

*Il processo che vuoi affrontare è già digitalizzato, non ancora digitalizzato, o è un processo prevalentemente umano/organizzativo?*

| **Risposta** | **Percorso** | **Descrizione** |
| --- | --- | --- |
| Non ancora digitalizzato | **Percorso A** | Il processo esiste, ma non ha componenti digitali significative. Stai per decidere se e come digitalizzare. |
| Sì, già digitalizzato | **Percorso B** | Il processo è su sistemi digitali, ma genera complessità, workaround (soluzioni di ripiego) e sprechi. Serve una remediation, cioè un risanamento. |
| Umano / organizzativo | **Percorso C** | Il processo riguarda leadership, formazione, decision-making, cultura. La "tecnologia" è un framework, una metodologia, uno strumento HR. |
| Un mix | **Follow-up** | Chiedi: "Qual è la parte che dà più problemi?" e classifica quella parte. |

Il percorso è un punto di partenza, non un binario. Se durante il lavoro ne serve un altro, cambia o combina i percorsi e scrivi il motivo nel Decision Record.

## 1.2 Percorso A — Non hai ancora digitalizzato

Esegui i 4 step in sequenza. Se uno step non serve, scrivi il motivo.

### Step A1 — COMPRENDI

**Obiettivo:** comprendi il problema reale e il processo esistente. Parla con chi lo vive ogni giorno.

- Quali sono i pain point quotidiani delle persone che lo vivono?

- Qual è l'obiettivo del processo? Quale outcome di business serve?

- Quali sono i workaround attualmente in uso?

### Step A2 — OTTIMIZZA il processo (senza tecnologia)

**Obiettivo:** elimina gli sprechi, semplifica i passaggi e riduci gli handoff (i passaggi di mano). Fallo a prescindere dalla tecnologia.

- Quali step sono ridondanti o non aggiungono valore?

- Quanti handoff ci sono? Si possono ridurre?

- Quali sono i tempi di attesa? Si possono eliminare?

### Step A3 — SCEGLI la tecnologia

**Obiettivo:** scegli la tecnologia che serve il processo ottimizzato. Non il contrario.

- Quale tecnologia supporta il processo ottimizzato, senza imporre modifiche?

- Le funzionalità che il vendor mostra servono al processo o lo stravolgono?

- Esiste una soluzione più semplice che copre l'80% del bisogno?

### Step A4 — ADATTA la tecnologia

**Obiettivo:** adatta la tecnologia al processo, mai il processo alla tecnologia. Se parti in deroga e il processo si adatta allo strumento, è il primo debito da sanare: scrivi chi lo sana ed entro quando.

- Quale customizzazione minima serve per allineare la tecnologia al processo ottimizzato?

- Stai disattivando funzioni che non servono?

- Hai il piano di formazione sul processo (non sul tool)?

## 1.3 Percorso B — Hai già digitalizzato (Remediation)

### Step B1 — MAPPA lo stato attuale

- Come funziona davvero il processo digitalizzato? (Non come dovrebbe funzionare sulla carta)

- Quali sono i workaround che le persone usano?

- Quali parti del sistema sono usate al 100%, e quali a meno del 20%?

### Step B2 — IDENTIFICA il waste della digitalizzazione

- Quali funzionalità sono state aggiunte ma non vengono usate?

- Quanti tool fanno la stessa cosa?

- Dove la digitalizzazione ha creato più handoff invece di ridurli?

- Dove la digitalizzazione ha aumentato la complessità senza valore?

### Step B3 — SEMPLIFICA dentro il sistema

- Quali workflow possono essere accorciati senza buttare via il sistema?

- Quali integrazioni possono essere disattivate?

- Quali approvazioni possono essere automatizzate o eliminate?

### Step B4 — DECIDI cosa tenere/eliminare/riprogettare

- Cosa funziona e va mantenuto?

- Cosa è waste puro e va eliminato?

- Cosa va riprogettato (e merita investimento)?

## 1.4 Percorso C — Processi umani e organizzativi

### Step C1 — COMPRENDI il bisogno organizzativo

- Qual è il bisogno organizzativo reale? Non partire dalla soluzione.

- Quali comportamenti vuoi cambiare? In chi? Perché?

**RED FLAG:** Se qualcuno dice "Vogliamo implementare [piattaforma/framework]", rispondi: "Perché? Qual è il bisogno sottostante? Potrebbe esserci una soluzione più semplice."

### Step C2 — OSSERVA il processo umano

- Come si prendono le decisioni oggi? Chi decide cosa? Quanto ci vuole?

- Come circolano le informazioni? Meeting, email, chat, passaparola?

- Dove si creano i silos?

### Step C3 — PROGETTA l'intervento

- Dato il bisogno e il processo attuale, quale intervento ha senso?

- Serve uno strumento o basta un cambiamento di processo?

- A volte lo strumento migliore è una conversazione strutturata, non una piattaforma.

### Step C4 — SCEGLI lo strumento (solo se serve)

- L'intervento progettato richiede uno strumento? Se sì, lo strumento serve il processo o lo definisce?

- Puoi partire senza strumento e aggiungerlo dopo, quando il processo è rodato?

## 1.5 Template: Decision Record

Alla fine di qualsiasi percorso, compila questo template:

| **Campo** | **Contenuto** |
| --- | --- |
| **Data** | [data della decisione] |
| **Processo** | [nome del processo analizzato] |
| **Percorso** | [A / B / C] |
| **Contesto** | [breve descrizione del punto di partenza] |
| **Step percorsi** | [sintesi di ciascuno dei 4 step con output] |
| **Decisione** | [cosa si è deciso e perché] |
| **Ipotesi e sfumature** | [dati incerti e come verificarli; cosa sappiamo di questo caso che le domande non dicono] |
| **Segnale di revisione** | [il fatto o la data che ci fa riaprire la decisione] |
| **Red Flag identificati** | [violazioni della Legge Zero intercettate] |
| **Prossimo passo** | [azione concreta con owner e data] |

## 1.6 Red Flag — Segnali di violazione

| **Segnale** | **Violazione** | **Risposta** |
| --- | --- | --- |
| Abbiamo scelto [tool], ora progettiamo il processo | Processo adattato al tool | Stai partendo dalla tecnologia. Torniamo al processo. |
| Il vendor dice che [feature] ci serve | Vendor-driven design | Il vendor vende funzionalità. Tu hai bisogno di risolvere un problema. Qual è? |
| Tutti usano [piattaforma] | Benchmark senza contesto | Il fatto che altri la usino non significa che serva a te. Qual è il TUO processo? |
| Mettiamo l'AI su [processo] | AI washing | Prima domanda: il processo è pulito? L'AI su un processo sporco amplifica il disordine. |
| Aggiorniamo perché è vecchio | Modernizzazione fine a sé stessa | Vecchio non è automaticamente sbagliato. Il processo funziona? Genera waste? |

# 2. Assessment DLI — Guida Completa

L'Assessment DLI è il percorso strutturato in 7 step (da 0 a 6) che misura la salute lean di un processo. Produce una baseline numerica, il DLI composito, su scala 0-100. Usa la baseline come punto di partenza e come riferimento per misurare il progresso. Lo Step 0 ha 5 sotto-step. Tra questi, lo Step 0B posiziona il processo sulle due dimensioni della Matrice di Efficienza.

**COSA FARE:** Porta il processo attraverso tutti i 7 step dell'assessment DLI. Parti dalla definizione dell'unità di flusso. Calcola il DLI composito. Chiudi con il piano di intervento matrice-aware, cioè coerente con la posizione attuale e target sulla Matrice di Efficienza.

| **Elemento** | **Dettaglio** |
| --- | --- |
| **CON CHI** | Owner del processo, 2-3 operatori che vivono il processo, 1 stakeholder di business. Per lo Step 0B invita chi può dichiarare il quadrante target. Se non è disponibile, usa un target provvisorio. |
| **QUANTO TEMPO** | Assessment completo (Step 0-5): 4.5-6.5 ore distribuite su 3 sessioni. Step 0-1: 75-105 min (con 0C bisogni, 0D catena interna e 0E visibilità del flusso). Step 2: 75-105 min. Step 3: 60-90 min. Step 4-5: 60-90 min (incluse le azioni matrice-aware). Step 6: 30 min (a fine sprint). |
| **COSA NE ESCE** | Report DLI completo: baseline, muda assessment, DLI scorecard, metriche di fisica del flusso, posizionamento sulla matrice di efficienza con frontiera raggiungibile, matrice della catena interna, piano di intervento matrice-aware. |
| **COME SI MISURA** | DLI composito calcolato e documentato. Quadrante attuale e target dichiarati. Piano di intervento con owner, metriche, sprint target, leva fisica del flusso impattata e transizione di quadrante. |

## 2.1 Step 0 — Orientamento Strategico

Prima di qualsiasi calcolo, rispondi a cinque domande fondamentali. Se un sotto-step non serve, scrivi il motivo:

- 0A: senza unità di flusso e confini del sistema, il Flow Ratio non ha senso

- 0B: senza posizionamento sulla matrice, non sai in che direzione andare

- 0C: senza la lente dei bisogni diretti/indiretti, rischi di confondere valore e lavoro di trazione

- 0D: senza la catena cliente-fornitore interno, la mappa del valore descrive il processo ma non dice come deve essere letto

- 0E: senza visibilità del flusso e quality gate built-in (controlli di qualità integrati nel processo), applichi un JIT (Just-in-Time) cieco. Questo è il Pillar 5, Jidoka digitale

### 0A — Identificare l'Unità di Flusso e i Confini del Sistema

*Chi o cosa attraversa il processo, e quali sono i confini di ciò che chiami "il processo"?*

Lo Step 0A ha due output: l'unità di flusso e i confini del sistema. L'unità di flusso è chi o cosa attraversa il processo. I confini dicono dove inizia e dove finisce il processo che stai analizzando. I confini sono parte della definizione del processo. Il DLF li tratta come **scelta strategica esplicita**, non come dato di fatto assunto a priori.

**Perché i confini sono una scelta.** Puoi leggere lo stesso processo con confini diversi. Ogni scelta produce un throughput time diverso e bisogni indiretti diversi. Esempio IT Service Request (richiesta di servizio IT):

- **Confini stretti:** dal momento in cui l'utente apre il ticket al momento in cui il ticket è chiuso. Throughput time = es. 24h. Bisogni indiretti = "a che punto è il mio ticket?".

- **Confini medi:** dal momento in cui l'utente *capisce di aver bisogno* (es. quando non riesce ad accedere) al momento in cui *l'accesso è ripristinato e validato in produzione*. Throughput time = es. 48h (include il tempo di "cosa devo fare" e la validazione). Bisogni indiretti = "come faccio mentre aspetto?" + "è davvero risolto?".

- **Confini ampi:** dalla prima volta che l'utente si è accorto del problema fino a quando il problema *non si ripresenta nelle 4 settimane successive*. La prima volta può essere, per esempio, una lentezza percepita 2 settimane prima del ticket vero. Throughput time = mesi. Bisogni indiretti = workaround, comunicazioni di rassicurazione, gestione della frustrazione cronica.

Il risultato è: tre processi diversi, tre throughput time diversi, tre piani di intervento diversi. **Dichiara esplicitamente la scelta dei confini** prima di procedere oltre. Non c'è una scelta giusta a priori. C'è una scelta coerente con ciò che vuoi vedere e con ciò che vuoi migliorare.

**Livello di astrazione del processo.** Puoi descrivere lo stesso processo a livelli diversi di astrazione (DLF v2.5, Sez 6.5). Macro = il processo end-to-end (dall'inizio alla fine) come catena di team. Meso = dentro un team, la catena di ruoli. Micro = dentro un ruolo, la catena di attività. La scelta del livello è parte della scelta dei confini: dichiarala.

**L'unità di flusso.** L'unità di flusso NON è lo strumento (il ticket, l'alert, il corso). È il valore che attraversa il processo entro i confini scelti.

| **Dominio** | **Unità di flusso corretta** | **Unità SBAGLIATA** |
| --- | --- | --- |
| **Cybersecurity** | Il processo di business da garantire integro | L'alert, l'incidente, il ticket |
| **IT and Digital Service Delivery** | La richiesta dell'utente (il bisogno) | Il ticket IT, la query SQL, il report |
| **Leadership & People** | Bisogno di competenza o decisione → competenza applicata o decisione presa | Il corso, il CV, il report, il meeting |
| **Digital Transformation Programs** | L'iniziativa di redesign / migrazione end-to-end di un processo di business | Il progetto IT, la feature, il deliverable singolo |
| **AI Adoption** | Il processo da accelerare o la nuova capacità da creare | Il modello, il prompt, l'API call |

**Domande da porre per dichiarare unità di flusso E confini:**

- Chi o cosa attraversa il processo? (Unità di flusso)

- Dove dichiari che il processo inizia? Con il primo trigger osservabile (apertura ticket), con il bisogno latente del cliente (quando ha cominciato ad avere bisogno) o in un punto intermedio?

- Dove dichiari che il processo finisce? Con la chiusura del ticket, la validazione in produzione, la conferma del cliente, l'assenza di problema per N giorni?

- A che livello di astrazione stai guardando? Macro (catena team), meso (catena ruoli), micro (catena attività)?

**RED FLAG sui confini:** se l'interlocutore non sa rispondere alla domanda "dove inizia e dove finisce il processo?", discuti prima i confini. La discussione è già un output di valore: chiarisce cosa il management vuole davvero ottimizzare. Se il dubbio resta, scrivi confini provvisori come ipotesi, con chi li conferma e quando. Usa gli stessi confini per tutto l'assessment e confermali prima del calcolo del DLI (Step 4). Se cambiano, rifai le misure.

**OUTPUT STEP 0A:** Unità di flusso: [cosa] │ Confini dichiarati: [inizio → fine, con razionale] │ Livello di astrazione: [macro / meso / micro]

### 0B — Posizionamento sulla Matrice di Efficienza

Valuta dove si trova oggi il processo (quadrante attuale). Poi fai dichiarare dove deve arrivare (quadrante target, l'"ambizione" strategica).

**Output formale:** posizione attuale + target sulla matrice.

**Nota importante:** il quadrante target è una scelta di **strategia operativa**, conseguenza della strategia d'impresa. Il framework NON discute la strategia d'impresa (DLF v2.5, Sez 7.5.4). Il practitioner, cioè chi applica il DLF, non sceglie il quadrante al posto del management: ne facilita la dichiarazione. Se il management non sa ancora dichiararlo, scrivi un target provvisorio come ipotesi, con chi lo conferma e quando. Gli Step 1-4 restano validi. Conferma il target prima dello Step 5, o scegli azioni utili con qualunque target.

**I quattro quadranti:**

| **Quadrante** | **Flow** | **Resource** | **Significato strategico** |
| --- | --- | --- | --- |
| **Deserto** | Basso | Basso | Posizione mai scelta deliberatamente. Va sempre abbandonata. |
| **Isole** | Basso | Alto | Modello low-cost: il cliente accetta flow basso in cambio del prezzo. Scelta legittima se consapevole. |
| **Oceano** | Alto | Medio/basso | Modello lean classico: valore veloce, buffer di capacità. Scelta per servizi premium e sensibili al tempo. |
| **Stato Perfetto** | Alto | Alto | Asintoto teorico. Benchmark, non destinazione realistica. |

**Domande da porre per posizionare il processo ATTUALE:**

- Quanto del throughput time è lavoro effettivo e quanto è attesa? (Flow alto/basso)

- Le risorse del team sono sature al 100% o hanno buffer di capacità? (Resource alto/medio/basso)

- Quando arriva un picco, cosa succede: si accumula coda (resource alto) o si riallocano risorse (resource medio con buffer)?

- Oggi le metriche operative misurano l'utilizzo o la velocità del flusso?

**Domande da porre per dichiarare il quadrante TARGET:**

- Qual è il modello di business del processo? Il cliente paga la velocità o il prezzo?

- Se il cliente paga la velocità, di solito il target è l'Oceano. Se accetta il flow basso in cambio del prezzo, di solito il target è Isole. Se il modello è misto, dividi il processo in famiglie di casi e scrivi un target per ciascuna. Non c'è una scelta giusta a priori. C'è una scelta coerente con il modello di business.

- Se il quadrante attuale è Deserto → il target è qualunque quadrante diverso. Dal Deserto si deve uscire.

**Frontiera raggiungibile:** Dopo aver dichiarato il target, valuta in modo qualitativo quale tetto puoi raggiungere realisticamente. Il tetto dipende dal livello di variabilità che osservi nel processo. Variabilità alta → frontiera bassa: la parte alta dell'Oceano non è raggiungibile e lo Stato Perfetto è inaccessibile. Variabilità bassa → frontiera alta: tutto il quadrante target è raggiungibile. Dichiara QUI la frontiera raggiungibile: la userai nello Step 5 e nel Report DLI.

**RED FLAG:** Se l'interlocutore dichiara come target lo "Stato Perfetto" senza qualificarlo, intervieni: "Lo Stato Perfetto è un asintoto teorico. È un benchmark, non una destinazione. Dichiariamo come target l'Oceano (o le Isole, se il modello è low-cost). Usiamo lo Stato Perfetto come direzione, non come obiettivo raggiungibile."

### 0C — Identificare bisogni diretti e indiretti

Qual è il bisogno diretto dell'unità di flusso? Quali bisogni indiretti genera il processo perché il flow è basso?

Questo sotto-step distingue il valore che l'unità di flusso vuole davvero dal "lavoro di trazione". Il lavoro di trazione è quello che il processo genera quando funziona male.

**Definizioni operative:**

- **Bisogno diretto:** il valore "duro" che il cliente/utente effettivamente vuole. Per un ticket IT: l'accesso ripristinato. Per un incident di sicurezza: la mitigazione del rischio di business. Per una richiesta di formazione: la competenza applicabile.

- **Bisogno indiretto:** il valore "soft" che nasce mentre l'unità di flusso aspetta o attraversa un processo lento: informazione, rassicurazione, aggiornamento. Quando il flow è veloce, sparisce. Quando il flow è lento, genera lavoro aggiuntivo: chiamate di sollecito, status update (aggiornamenti di stato), dashboard di tracking, escalation, riunioni di review backlog.

**Il punto chiave:** i bisogni indiretti non sono valore, sono un sintomo di flow basso. Il lavoro che generano è muda, anche se sembra "servizio al cliente".

**Domande da porre:**

- Qual è il bisogno diretto dell'unità di flusso? Cosa vuole davvero ottenere il cliente del processo?

- Mentre il processo è in corso, il cliente contatta qualcuno per chiedere aggiornamenti? Quanto spesso?

- Ci sono dashboard, report di stato, riunioni di review backlog, o comunicazioni di stato che esistono solo per gestire l'attesa?

- Ci sono escalation che si attivano quando il processo si dilunga? Quante?

- Se il processo chiudesse in metà del tempo attuale, quale di questi lavori sparirebbe?

L'ultima domanda è la più utile: separa il lavoro generato dal flow basso dal lavoro strutturale.

**RED FLAG:** se l'interlocutore dice "ma il customer support è valore per il cliente!", correggi: "È una distinzione importante (cfr. tassonomia comunicazione, DLF v2.5 Sez 4.2). Il cliente chiede lo stato perché non sa a che punto è il suo ticket. Rispondergli è comunicazione di trazione, NON di servizio. È muda, perché il processo non gli ha già dato risposta. Se il ticket si chiudesse in 4 ore invece che in 4 giorni, nessuno chiamerebbe per chiedere lo stato."

### 0D — Catena cliente-fornitore interno

Scomponi il processo nelle sue sotto-fasi. Per ogni sotto-fase, compila la matrice della catena interna (cliente interno / output consegnato / bisogno indiretto generato). Questo sotto-step applica il Pillar 2 del DLF v2.5 (Sezione 6).

**Perché farlo nello Step 0D e non nello Step 2 (VSM, Value Stream Map, la mappa del flusso di valore):** lo Step 2 descrive cosa succede. Lo Step 0D dichiara come va letto il processo. La matrice della catena è un prerequisito della VSM, non un suo sottoprodotto. Senza questo step, la VSM rischia di descrivere bene un processo letto male.

**Procedura operativa:**

- Elenca le sotto-fasi del processo (di solito 4-8 step principali).

- Per ciascuna sotto-fase, identifica il cliente interno (lo step a valle): nome, ruolo, team.

- Per ciascuna sotto-fase, identifica l'output consegnato al cliente interno: dato, documento, decisione, sistema.

- Per ciascuna sotto-fase, identifica il bisogno indiretto generato nel cliente interno: richieste di chiarimento, riconsegne, escalation, duplicazione di lavoro, status update.

- Per ciascuna sotto-fase, applica il test diagnostico del Pillar 2: "se elimino questo output, il cliente finale se ne accorge?". Se la risposta è no, l'output è una convenzione interna sopravvissuta alla sua utilità. Consideralo candidato all'eliminazione.

**Template della matrice catena interna:**

| **Sotto-fase** | **Cliente interno** | **Output consegnato** | **Bisogno indiretto generato** |
| --- | --- | --- | --- |
| [Step 1 — es. Triage Incident] | [Analista L2 (secondo livello)] | [Ticket classificato + log iniziali] | [Richieste di riclassificazione se la severity (gravità) è imprecisa] |
| [Step 2 — es. Analisi L2] | [Specialista risoluzione] | [Diagnosi documentata] | [Domande per chiarimenti se diagnosi superficiale] |
| [Step N...] | [...] | [...] | [...] |

**RED FLAG:** se una sotto-fase non ha un cliente interno chiaramente identificabile, trattala come candidata a waste strutturale (Overprocessing o Inventory). Se nessuno a valle riceve davvero qualcosa di utile, perché esiste?

### 0E — Visibilità del Flusso

*Il processo è osservabile mentre funziona? Esistono soglie esplicite di anomaly detection? Esiste un potere/dovere di "stop the line"? I quality gate sono built-in o a valle?*

Lo Step 0E applica il Pillar 5 del DLF v2.5 (Sezione 9, Jidoka digitale). Il principio è: un processo che vuoi migliorare deve essere visibile mentre funziona, non solo a posteriori. Se non sai cosa sta facendo il flow adesso, ogni intervento è cieco. È "JIT senza Jidoka", una delle cause principali per cui le iniziative lean falliscono.

**Le quattro domande di valutazione Jidoka digitale:**

| **Dispositivo Jidoka** | **Domanda da porre** | **Risposta attesa** |
| --- | --- | --- |
| **Visual management** (gestione a vista) | Esistono dashboard di flow in tempo reale (throughput time corrente vs baseline, WIP per step, throughput dei bottleneck)? O solo dashboard di stato ("quanti ticket aperti")? | Sì = flow / Parziale / Solo stato / No dashboard |
| **Andon / Anomaly detection** (rilevamento delle anomalie) | Esistono soglie esplicite su WIP, throughput time e SLA (Service Level Agreement, i livelli di servizio concordati), con notifica automatica quando un valore le supera? O le anomalie emergono solo quando esplodono? | Soglie esplicite / Soglie ma manuali / Solo SLA / No soglie |
| **Stop the line** (fermare la linea) | Il team ha il potere/dovere dichiarato di fermare il delivery se la qualità non regge? E nei fatti lo esercita? | Dichiarato + esercitato / Dichiarato ma mai esercitato / Non esiste |
| **Built-in quality** (qualità integrata nel processo) | I quality gate sono al passo (prima del merge, in pipeline, prima del deploy) o a fine processo (UAT, User Acceptance Test, finale, audit a posteriori)? | Built-in / Misti / A valle |

**Domande di approfondimento:**

- Se il flow devia in modo significativo *adesso*, tra quanto qualcuno lo saprebbe? Nei prossimi 5 minuti? 30 minuti? Domani? La settimana prossima?

- Le dashboard esistenti servono il team operativo (azione) o il management (status)? Test: se la dashboard sparisce, il team operativo perde la capacità di intervento?

- Quando emerge un'anomalia, c'è un'azione automatica/predefinita o si avvia una catena di email e riunioni?

- La sicurezza (cybersecurity), il QA (Quality Assurance, il controllo di qualità) e la compliance sono integrati nel processo o sono controlli di fine corsa?

**RED FLAG critico:** se la risposta a Visual management è "abbiamo dashboard di stato" e nient'altro, dichiara il gap esplicitamente: "Avete visibilità di stato, non di flow. Per il DLF questo è un gap del Pillar 5. Va aggredito nello Step 5, prima dei tre interventi."

**RED FLAG sull'alert overload (eccesso di avvisi):** se la risposta ad Anomaly detection è "abbiamo decine di alert al giorno", chiedi quanti alert portano *effettivamente a un'azione*. Se la risposta è "il 5-10%", non è anomaly detection, è rumore. Tara le soglie sulla baseline reale del processo, non sui default del tool.

**RED FLAG sullo stop-the-line teorico:** a volte il team dichiara di avere "potere di bloccare il delivery", ma non lo esercita mai sotto la pressione del business. È peggio dell'assenza del principio, perché crea l'illusione che il dispositivo esista. In questo caso, dichiara esplicitamente la differenza tra teoria e pratica.

**OUTPUT STEP 0E:** Visual management: [livello] │ Anomaly detection: [livello] │ Stop the line: [livello] │ Built-in quality: [livello] │ Gap Jidoka dominante: [quale dei quattro è più critico]

**OUTPUT STEP 0 (completo):** Processo: [nome] │ Unità di flusso: [cosa] │ Confini dichiarati: [inizio → fine] │ Livello di astrazione: [macro/meso/micro] │ Quadrante attuale: [Deserto/Isole/Oceano/Stato Perfetto] │ Quadrante target: [...] │ Frontiera raggiungibile data variabilità: [qualitativa] │ Bisogno diretto: [una frase] │ Bisogni indiretti generati: [elenco] │ Lavoro di trazione stimato: [% tempo del team] │ Matrice catena interna: [N sotto-fasi documentate] │ Visibilità del flusso (Jidoka): [4 livelli + gap dominante]

## 2.2 Step 1 — Selezione del Processo

**Domande da porre:**

- Qual è il nome del processo?

- Dove inizia esattamente? (trigger di ingresso)

- Dove finisce esattamente? (output finale / condizione di completamento)

- Chi è l'owner del processo?

- Chi sono gli stakeholder principali?

- Quante persone/team sono coinvolti?

**OUTPUT STEP 1:** Processo: [nome] │ Inizio: [trigger] │ Fine: [output] │ Owner: [chi] │ Stakeholder: [chi] │ Team coinvolti: [N, quali]

## 2.3 Step 2 — Digital Value Stream Map

Mappa il processo end-to-end. Non serve un tool visuale: basta una lista strutturata. Nello Step 2 raccogli anche tre dati di fisica del flusso: WIP per step (Legge di Little), bottleneck (Legge dei Colli di Bottiglia) e variabilità qualitativa (Legge dell'Effetto della Variabilità).

**Relazione con lo Step 0D:** lo Step 0D ha già prodotto la matrice della catena interna (cliente interno / output / bisogno indiretto per sotto-fase). Nello Step 2 aggiungi a ciascuna sotto-fase tempi, WIP e variabilità. Non rifare la matrice da capo: arricchisci quella dello Step 0D.

Per ogni STEP del processo, raccogli:

| **Dato da raccogliere** | **Esempio** |
| --- | --- |
| Nome dello step | Triage dell'incidente |
| Chi lo esegue | Analista SOC (Security Operations Center) L1, primo livello |
| Tool utilizzato | SIEM (raccolta e analisi degli eventi di sicurezza) + ITSM (gestione dei servizi IT) |
| Tempo di lavorazione (processing time) | 15 minuti |
| Tempo di attesa (waiting time) | 2 ore (attesa escalation) |
| Handoff | Passa a SOC L2 via ticket |
| Punto di decisione? | Sì: se severity > medium → escalation |
| **WIP medio** | 15 ticket in coda + 3 in lavorazione = 18 |
| **Variabilità** | Stabile / variabile / molto variabile |
| **Cliente interno (da 0D)** | Analista L2 |
| **Bisogno indiretto generato (da 0D)** | Riclassificazione se la severity è imprecisa |

### Identificazione del bottleneck

Dopo aver mappato tutti gli step, identifica il bottleneck con due segnali osservabili:

- Dove si forma la coda? Lo step con il WIP più alto, o lo step di fronte al quale si accumula lavoro in attesa, è candidato a bottleneck.

- Dove ci sono tempi morti a valle? Se i sotto-processi dopo uno step aspettano, quello step è confermato come bottleneck.

Se è difficile identificarlo, chiedi:

- Se un'unità di flusso entrasse adesso, in quale step rimarrebbe in coda più a lungo?

- Se quello step lavorasse al doppio della velocità, il throughput raddoppierebbe? (Se sì, è il bottleneck.)

**Attenzione:** il bottleneck non è sempre uno step di "lavoro" classico. Può essere:

- una persona (unica autorità di decisione);

- un livello di approvazione;

- un rito (board mensile);

- un sistema (deployment window, la finestra di rilascio);

- un vincolo esterno (SLA del fornitore).

### Valutazione della variabilità

**IMPORTANTE — Natura della valutazione:** nel DLF la valutazione della variabilità è qualitativa, NON quantitativa. Una misurazione rigorosa richiederebbe dati di distribuzione su arrivi e tempi (analisi statistica, coefficiente di variazione). Questo è fuori dallo scope di un assessment DLI standard. La valutazione qualitativa basta per identificare il problema e orientare gli interventi. Basta anche per stimare in modo qualitativo la frontiera raggiungibile sulla matrice.

Poni queste domande qualitative:

- I tempi di lavorazione sono stabili o variano molto?

- Gli arrivi sono prevedibili (cadenza regolare) o a picchi?

- Quando arriva un picco, si genera una coda visibile?

- Le interruzioni esterne (escalation, urgenze, richieste fuori scope) sono rare o frequenti?

Classifica la variabilità in tre livelli qualitativi:

- **Stabile:** tempi e arrivi prevedibili, pochi picchi, poche interruzioni. → Frontiera matrice ALTA (Stato Perfetto approcciabile)

- **Variabile:** scostamenti significativi, picchi riconoscibili ma assorbibili. → Frontiera matrice MEDIA (parte alta del quadrante target raggiungibile)

- **Molto variabile:** scostamenti grandi, picchi imprevedibili, interruzioni frequenti. → Frontiera matrice BASSA (solo parte bassa del quadrante target accessibile)

### Decisione: gruppo, metodo o causa a monte

Le medie del gruppo possono nascondere due problemi. Prima di chiudere lo Step 2, poni due domande:

| **Domanda** | **Se la risposta è sì** | **Se la risposta è no** |
| --- | --- | --- |
| A parità di tipo di lavoro, le persone seguono lo stesso metodo e hanno tempi simili? | Usa il Cycle Time del gruppo e lavora sul gruppo. | Accendi il **warning Metodo**. Confronta i modi di lavorare, valuta Unused Talent (#8), poi definisci uno standard con il team. Se il metodo lo conosce una sola persona, segnala il lock-in interno: con il turnover la conoscenza si perde. |
| Le richieste nascono da problemi che abbiamo generato noi, anche diversi tra loro? | Accendi il **warning Causa radice**. Classifica le richieste per origine e cerca la causa a monte. | Lavora sul processo. |

I warning non entrano nella formula del DLI: orientano lo Step 5. Se mancano i dati per rispondere, scrivi "non valutato".

**Attenzione:** confronta i metodi, non valutare le persone. Raccogli i dati in forma aggregata o anonima. Se serve una misura per persona, verificala prima con le funzioni HR e legale.

Alla fine, calcola le metriche aggregate: throughput time totale, processing time totale, numero di handoff, numero di tool coinvolti, numero di livelli di approvazione, dipendenze esterne, WIP totale.

**OUTPUT STEP 2:** Value Stream Map completa per step + metriche aggregate + WIP totale + bottleneck identificato + variabilità qualitativa complessiva + warning Metodo e Causa radice + frontiera raggiungibile. Aggiorna la frontiera dichiarata nello Step 0B in base alla variabilità rilevata.

## 2.4 Step 3 — Muda Assessment

Usa la checklist dettagliata della Sezione 3 di questa guida. Per ogni muda, registra: punteggio 0-3, evidenza concreta, metrica quantitativa (se possibile), bisogno indiretto associato.

**OUTPUT STEP 3:** Muda Assessment Report con Waste Score totale (/27) e top 3 muda per impatto con bisogno indiretto associato.

## 2.5 Step 4 — Calcolo DLI

Applica la formula del DLI composito. Poi interpreta il numero come indicato nello Step 5.

DLI = (Waste Score normalizzato × 0.30) + (Flow Ratio × 0.30) + (Complexity Score normalizzato inverso × 0.20) + (Value Alignment × 0.20)

Dettagli di calcolo per ciascuna dimensione: vedi DLF v2.5 Sezioni 11.1, 11.2, 11.4.

## 2.6 Step 5 — Piano di Intervento

Il piano di intervento parte dall'indicazione di priorità bottleneck → WIP → variabilità. Se il caso richiede un altro ordine, scrivi il motivo. Aggiunge poi un livello strategico: le azioni matrice-aware, scelte in funzione della transizione di quadrante. Include infine le azioni fonte-aware (sulla fonte di inefficienza) e Jidoka-aware (sulla visibilità del flusso).

**Struttura del piano di intervento**

Il piano produce sette output strutturati:

- **1. Le 3 azioni prioritarie sui 9 muda**, scelte con il Pareto (Sezione 5).

- **2. La leva fisica del flusso impattata dalla prima azione.** Di norma l'ordine è bottleneck → WIP → variabilità. Se manca la dashboard di flow, di norma la prima azione è introdurla. La leva fisica viene subito dopo.

- **3. Le azioni matrice-aware in funzione della transizione.** Parti dalla coppia (quadrante attuale → quadrante target) dichiarata in 0B. Scegli le azioni specifiche nella tabella sotto.

- **4. Le azioni fonte-aware.** Identifica la fonte di inefficienza dominante: lungo throughput time, WIP alto o molti riavvii. Dai priorità agli interventi che agiscono sulla fonte, non solo sui sintomi.

- **5. Le azioni Jidoka-aware.** Ogni sprint ha una dashboard di flow e almeno una soglia di anomaly detection attiva. Se mancano, di norma introdurle è la prima azione dello sprint. Per partire bastano tre numeri aggiornati a mano: throughput time, WIP, throughput. In caso di urgenza, l'intervento parte insieme a questa visibilità minima.

- **6. Le azioni sui warning dello Step 2.** Se il warning Metodo o il warning Causa radice è acceso, almeno uno dei tre interventi agisce sulla sua causa.

- **7. La dichiarazione della frontiera raggiungibile** come tetto realistico del DLI nel quadrante target (qualitativa, basata sulla variabilità rilevata).

Un solo intervento può rispondere a più criteri. L'ordine in cui usarli è nel DLF Sez 11.7: vedere, scegliere, ordinare, confrontare, ragionare.

### Tabella delle azioni matrice-aware

| **Transizione** | **Diagnosi** | **Azioni** |
| --- | --- | --- |
| **Da Deserto a qualunque quadrante** | Il Deserto è l'unica posizione mai scelta deliberatamente. Bisogna uscirne. | Sempre: cap WIP (limite massimo al lavoro in corso), attacco al bottleneck, prima standardizzazione. Poi azioni specifiche secondo il target. |
| **Verso Isole (modello low-cost)** | Scelta legittima quando il cliente accetta il flow basso in cambio del prezzo. La coda è parte del prodotto. | Spinta sull'utilizzo delle risorse, accettazione esplicita del flow basso, gestione della coda come capacità prevedibile. In ogni caso, eliminazione dei bisogni indiretti residui. |
| **Verso Oceano (modello lean classico)** | Da Isole a Oceano è il cambio di paradigma più duro: richiede una riduzione temporanea dell'utilizzo per liberare il flow. | Cap WIP rigoroso, buffer di capacità, attacco al bottleneck, attacco alla variabilità. Comunicazione esplicita che l'utilizzo si abbasserà: è normale, non è una regressione. |
| **Verso Stato Perfetto** | Asintoto. La variabilità abbassa la frontiera e impedisce di arrivarci pienamente. | Riduzione drastica della variabilità di domanda (livellamento degli arrivi, pull) e di lavorazione (standardizzazione, automazione delle parti deterministiche). Dichiarazione aperta che è un benchmark, non una destinazione. |
| **Mantenimento (target già raggiunto)** | Posizione raggiunta in coerenza con la strategia. | Sprint Kaizen di mantenimento, monitoraggio delle metriche di fisica del flusso, codifica come best practice. Attenzione al ritorno alle vecchie abitudini sotto la pressione di breve termine sui costi. |

### Compilazione del Report DLI

Compila il Report DLI con questi elementi, incluso il posizionamento strategico:

| **Elemento del Report DLI** | **Cosa contiene** |
| --- | --- |
| **DLI composito** | Numero 0-100 calcolato con la formula dello Step 4. |
| **Quadrante attuale e target** | Da Step 0B. |
| **Vettore di movimento** | Da quadrante attuale a quadrante target. |
| **Frontiera raggiungibile** | Tetto realistico, dato il livello di variabilità qualitativa rilevato in Step 2. |
| **DLI interpretato** | DLI letto come % della frontiera raggiungibile, non % dell'ideale teorico. Es: "DLI 56 su frontiera 75 → 75% della frontiera realistica". |
| **3 metriche di fisica del flusso** | WIP totale, bottleneck identificato, variabilità complessiva. |
| **Top 3 muda con bisogno indiretto** | Da Step 3 (Muda Assessment). |
| **Visibilità del flusso (Pillar 5)** | Da Step 0E: livello dei 4 dispositivi Jidoka e gap dominante. Non entra nella formula del DLI. |
| **Fonte di inefficienza dominante** | Da Step 3: la fonte che genera la maggior parte dei muda osservati (lungo throughput time / WIP alto / molti riavvii). |
| **Warning** | Da Step 2: Metodo e Causa radice (acceso / spento / non valutato), con l'evidenza. Non entrano nella formula del DLI. |
| **Piano di intervento** | 3 azioni prioritarie + leva fisica + transizione sulla matrice + fonte aggredita + componente Jidoka + frontiera dichiarata. |
| **Ipotesi da verificare** | Numero, fascia, se la scelta cambia dentro la fascia, come e quando si misura. |
| **Sfumature e scelte diverse** | Cosa i criteri non dicono. Se la scelta è diversa dall'indicazione: fatto, motivo, rischio accettato e da chi, segnale di revisione. |

**OUTPUT STEP 5:** Report DLI completo con baseline numerica, posizionamento matrice, frontiera raggiungibile, visibilità del flusso, fonte dominante, piano di intervento pronto per lo Sprint Kaizen.

## 2.7 Step 6 — Ri-assessment (con tracking matrice)

A ogni fine sprint, ricalcola il DLI con gli stessi criteri. Documenta il delta, cioè la variazione. Traccia anche:

- Il movimento sulla matrice di efficienza (è cambiato il quadrante? Il processo si è avvicinato al target? Si è spostato il vettore di movimento?)

- Il delta sulla frontiera raggiungibile (la riduzione di variabilità ha alzato la frontiera?)

- Il delta sulle metriche di fisica del flusso (il bottleneck è eliminato/spostato? Il WIP è ridotto? La variabilità qualitativa è migliorata?)

- Il delta sui bisogni indiretti generati (è sceso il "lavoro di trazione"?)

**OUTPUT STEP 6:** Delta Report tra Sprint N-1 e Sprint N che include tutte le dimensioni sopra. Decisione: stiamo andando nella direzione del target? Cambiamo strategia? Confermiamo la traiettoria?

## 2.8 Esempio: IT Service Request

Questo è un assessment DLI completo su un processo reale. Include i confini espliciti (Step 0A), la matrice (Step 0B) e la catena interna (Step 0D). Include anche la visibilità del flusso (Step 0E, Pillar 5 Jidoka digitale).

### Step 0 — Orientamento Strategico

**0A — Unità di flusso, confini, livello di astrazione:**

- **Unità di flusso:** la richiesta dell'utente (bisogno di accesso/strumento/risoluzione). NON il ticket.

- **Confini dichiarati:** il processo inizia quando l'utente apre il ticket (trigger osservabile). Finisce quando la soluzione è validata in produzione *e* il problema non si ripresenta nelle 48h successive. Razionale: confini più stretti (solo ticket aperto → chiuso) sottostimerebbero il muda di trazione. Questo muda nasce dopo la chiusura formale, ma prima della stabilizzazione effettiva.

- **Livello di astrazione:** macro (catena di team: Utente → Tier 1 → Manager → Tier 2 → Validazione). Tier 1 e Tier 2 sono il primo e il secondo livello di supporto. Se l'assessment trovasse il bottleneck dentro Tier 2, si passerebbe al livello meso (ruoli interni a Tier 2).

**0B — Posizionamento sulla matrice:**

- **Quadrante attuale:** Isole. Il flow è basso: throughput time ~40h con solo ~1.2h di lavoro effettivo. Il resource è alto: il team Tier 1 è sempre occupato a gestire ticket E richieste di stato.

- **Quadrante target:** Oceano. Il management dichiara che il cliente IT interno paga la velocità, perché il processo impatta la produttività aziendale. Il modello di business è compatibile con l'Oceano. *Nota strategica: è una scelta di strategia operativa, coerente con la strategia d'impresa del business core. La strategia d'impresa non è discussa qui.*

- **Vettore:** Isole → Oceano (la transizione classica più difficile).

- **Variabilità rilevata:** molto variabile (disponibilità a picchi dei manager che approvano, urgenze frequenti).

- **Frontiera raggiungibile:** qualitativamente ~70/100. Finché la variabilità resta alta, il processo non può andare oltre la parte bassa dell'Oceano.

**0C — Bisogni:**

- **Bisogno diretto:** accesso/strumento/risoluzione ottenuti.

- **Bisogni indiretti generati:**
  - chiamate al service desk per chiedere "a che punto è il mio ticket?";
  - email di sollecito ai team Tier 2;
  - riunione settimanale di review backlog (1.5h × 4 persone);
  - dashboard di stato dei ticket con aggiornamento manuale;
  - escalation al management quando il ticket supera 5 giorni.

- **Lavoro di trazione stimato:** ~25% del tempo del team Tier 1. È il tempo dedicato a rispondere a richieste di stato, non a risolvere ticket.

- **Tre fonti di inefficienza:** la fonte dominante è il lungo throughput time (~40h, con ~1.2h di lavoro effettivo). WIP alto e numerosi handoff (4 livelli) sono fonti concorrenti.

**0D — Catena cliente-fornitore interno:**

| **Sotto-fase** | **Cliente interno** | **Output consegnato** | **Bisogno indiretto generato** |
| --- | --- | --- | --- |
| 1. Apertura ticket | Triage Tier 1 | Ticket con dettagli del problema | Richieste di chiarimento se descrizione vaga |
| 2. Triage Tier 1 | Manager (se serve approvazione) o Tier 2 | Ticket classificato + priorità + routing | Riclassificazione se la severity è imprecisa |
| 3. Approvazione manager | Specialista Tier 2 | Sblocco autorizzativo | Solleciti su approvazioni in ritardo |
| 4. Esecuzione Tier 2 | Utente (per validazione) | Soluzione implementata | Email di aggiornamento durante l'esecuzione |
| 5. Validazione utente | Tier 1 (per chiusura) | Conferma di soluzione efficace | Riapertura del ticket se validazione superficiale |
| 6. Chiusura | Sistema reporting | Ticket chiuso e archiviato | — |

**0E — Visibilità del flusso (Pillar 5):**

| **Dispositivo Jidoka** | **Stato attuale** | **Gap** |
| --- | --- | --- |
| Visual management | Dashboard di stato presenti (ticket aperti, ticket per analista, ticket scaduti). Nessuna dashboard di flow (throughput time corrente vs baseline, WIP per step, throughput dei bottleneck). | **Gap dominante**: il team opera senza visibilità del flow. |
| Anomaly detection | Soglia esistente: alert quando ticket > 5gg supera SLA. Nessuna soglia su WIP, throughput time medio, throughput. | Soglie parziali e tarate solo su SLA, non sulla fisica del flow. |
| Stop the line | Non dichiarato. Sotto pressione, il team "passa avanti" i ticket anche se la qualità del triage è scarsa. | Non esiste come dispositivo. |
| Built-in quality | Quality gate solo alla validazione finale (Step 5). Nessun controllo built-in nei passaggi intermedi (triage, approvazione, esecuzione). | A valle: nessun controllo al passo. |

**Gap Jidoka dominante:** assenza di visual management di flow. Va aggredita con la prima azione dello Step 5 (vedi sotto).

### Step 2 — Value Stream Map

| **Step** | **Chi** | **Processing** | **Waiting** | **WIP** | **Variabilità** |
| --- | --- | --- | --- | --- | --- |
| 1. Apertura ticket | Utente / portale | 5 min | 0 | n/a | stabile |
| 2. Triage Tier 1 | Analista Tier 1 | 15 min | 2 ore | 15 | variabile |
| **3. Approvazione (se serve)** | Manager | 5 min | **18 ore** | **8** | **molto variabile** |
| 4. Esecuzione Tier 2 | Specialista | 30 min | 12 ore | 12 | variabile |
| 5. Validazione utente | Utente | 10 min | 6 ore | 5 | molto variabile |
| 6. Chiusura | Tier 1 | 5 min | 1 ora | 3 | stabile |

**Nota sui dati:** WIP e attese dei singoli step sono illustrativi. Non rispettano la Legge di Little step per step. I calcoli dell'esempio usano solo i totali.

**Metriche aggregate** (ticket che passa dall'approvazione):

- Throughput time: 40.2 ore (39 ore di attesa + 70 minuti di lavoro). Non include le 48 ore di verifica dopo la chiusura
- Processing time: ~1.2 ore
- Complessità: 6 tool, 4 handoff, 3 livelli di approvazione, 2 dipendenze esterne
- Attività: 20 totali, di cui 8 tipo A (a valore), 7 tipo B (necessarie ma non a valore), 5 tipo C (waste puro)
- Waste Score: 14/27

**Metriche di fisica del flusso:** WIP totale ~43, bottleneck allo Step 3 (Approvazione manager), variabilità complessiva: variabile/molto variabile.

### Step 4 — Calcolo DLI

| **Dimensione** | **Calcolo** | **Risultato** |
| --- | --- | --- |
| **Waste Score** | (1 - 14/27) × 100 | 48 |
| **Flow Ratio** | (70 min / 40.2 h) × 100 | 2.9% |
| **Complexity Score** | (6×1)+(4×2)+(3×3)+(2×2) = 27 → (1-27/50)×100 | 46 |
| **Value Alignment** | 8/20 × 100 | 40% |

**DLI COMPOSITO** = (48 × 0.30) + (2.9 × 0.30) + (46 × 0.20) + (40 × 0.20) = 14.4 + 0.87 + 9.2 + 8.0 = **32.5** → Stato: **IN DIFFICOLTÀ**

**DLI interpretato:** 32.5 su frontiera raggiungibile ~70 → il processo è al 46% della frontiera realistica, non al 32.5% dell'ideale teorico. Lo spazio di miglioramento c'è, ma il tetto è 70 finché la variabilità non si riduce.

### Step 5 — Piano d'intervento (matrice-aware)

Il piano segue l'indicazione di priorità (bottleneck → WIP → variabilità). Applica anche le azioni della transizione Isole → Oceano: cap WIP rigoroso, buffer di capacità, attacco al bottleneck e alla variabilità, comunicazione esplicita sulla riduzione dell'utilizzo.

**Prima azione — Introduce la dashboard di flow (viene prima dei tre interventi e non conta fra i tre):**

- Gap target: assenza di visual management di flow (Step 0E)

- Azione: attivare una dashboard con throughput time, WIP per step e throughput del bottleneck, confrontati con la baseline. Attivare almeno una soglia di anomaly detection sul WIP.

- Azione Jidoka-aware: senza questa dashboard il team non vede l'effetto dei tre interventi.

- Owner: IT Service Manager. Metrica: dashboard usata in ogni stand-up del lunedì (sì/no)

**Intervento 1 — Aggredisce il bottleneck (prima tra le leve fisiche):**

- Muda target: Waiting (#2) + Overprocessing (#1) sull'approvazione

- Intervento: delegare al Tier 1 l'approvazione dei ticket sotto soglia. Solo i ticket ad alto rischio restano nella catena dei manager.

- Quality gate built-in: il Tier 1 controlla al triage che il ticket sia completo. Se mancano dati, li chiede subito all'utente e non passa il ticket allo step successivo.

- Leva fisica: bottleneck (Step 3 eliminato/ridotto)

- Azione matrice-aware (Isole → Oceano): cap WIP rigoroso + attacco al bottleneck, coerente con la transizione.

- Owner: IT Service Manager. Metrica: % ticket che attraversano Step 3 → da 80% a 20%

**Intervento 2 — Aggredisce il WIP:**

- Muda target: Inventory (#6): backlog troppo grande

- Intervento: cap WIP a 3 ticket per analista Tier 1

- Leva fisica: WIP

- Azione matrice-aware (Isole → Oceano): riduzione temporanea dell'utilizzo per liberare il flow. Va comunicata esplicitamente al team come parte del cambio di paradigma.

- Owner: IT Service Manager. Metrica: WIP medio per analista da ~5 a ~3

**Intervento 3 — Aggredisce la variabilità:**

- Muda target: Defects (#4) e Waiting (#2) generati dalla variabilità di disponibilità del manager

- Intervento: standardizzare le finestre di approvazione (2 slot/giorno: 10:00 e 15:00) con backup automatico

- Leva fisica: variabilità (riduzione qualitativa)

- Azione matrice-aware: la riduzione della variabilità ALZA la frontiera raggiungibile. Dopo l'intervento, la stima ragionevole passa da ~70 a ~80.

- Owner: IT Service Manager + Manager approvazioni. Metrica: % approvazioni entro 24h (da molto variabile a variabile)

**Bisogni indiretti aggrediti:** tutti e tre gli interventi puntano a ridurre il throughput time. Di conseguenza il "lavoro di trazione", oggi al 25% del tempo del team Tier 1, dovrebbe ridursi in modo sostanziale. Delta stimato: da 10 a 15 punti percentuali in meno di tempo dedicato a status update.

**Ipotesi da verificare (illustrativa):** il lavoro di trazione al 25% è una stima, con una fascia dal 15% al 35%. La scelta degli interventi non cambia dentro la fascia. Il Tier 1 conta le richieste di stato per una settimana, durante il primo sprint.

**Sfumatura del caso (illustrativa):** la delega porta nuovo lavoro e nuova responsabilità al Tier 1, che è già saturo. I criteri non lo dicono. Per questo la delega parte da due sole categorie a basso rischio e si allarga quando il cap WIP libera tempo. Segnale di revisione: la coda del triage cresce per due stand-up di seguito.

### Dopo 3 Sprint Kaizen — stima realistica

| **Dimensione DLI** | **Prima** | **Dopo** | **Delta** |
| --- | --- | --- | --- |
| Waste Score normalizzato | 48 | 70 | +22 |
| Flow Ratio | 2.9% | 5.7% | +2.8 |
| Complexity Score normalizzato | 46 | 64 | +18 |
| Value Alignment | 40% | 60% | +20 |
| **DLI COMPOSITO** | **32.5** | **47.5** | **+15.0** |

**Come si ricava il Flow Ratio "dopo":** si applica la Legge di Little. Oggi il processo chiude circa 1.07 ticket all'ora (43 / 40.2). Se questo ritmo non cambia e il WIP scende a 22, il throughput time scende a circa 20.6 ore. Il lavoro resta di circa 70 minuti, quindi il Flow Ratio è 5.7%. È una stima: a fine sprint, sostituiscila con la misura.

**Come si legge il risultato:** il throughput time si dimezza e il DLI sale di 15 punti. Lo stato resta **IN DIFFICOLTÀ** (31-55). Tre sprint non bastano a cambiarlo: servono altri interventi sulle attese.

**Posizionamento matrice:**

- **Quadrante:** movimento da Isole verso Oceano (resource sceso, flow salito). Il quadrante target non è ancora raggiunto.

- **Frontiera raggiungibile aggiornata:** sale qualitativamente da ~70 a ~80, grazie alla riduzione della variabilità.

- **DLI interpretato:** 47.5 su frontiera 80 → 59% della frontiera realistica. Lo spazio di miglioramento è ancora ampio.

**Metriche di fisica del flusso:**

| **Metrica** | **Prima** | **Dopo** | **Note** |
| --- | --- | --- | --- |
| Throughput time | ~40.2 h | ~20.6 h | Stima con la Legge di Little, a throughput invariato |
| WIP totale | ~43 | ~22 | -49% grazie a cap WIP + bottleneck rimosso |
| Bottleneck | Step 3 (approvazione) | Spostato su Step 4 (Tier 2) | Atteso: il bottleneck si sposta sempre |
| Variabilità | Variabile / molto variabile | Variabile | Riduzione qualitativa |
| **Lavoro di trazione (% tempo Tier 1)** | ~25% | ~12% | -13 punti: bisogni indiretti ridotti |

# 3. I 9 Muda Digitali — Checklist Operativa

**COSA FARE:** Per ciascuno dei 9 muda:

- poni le domande diagnostiche;
- raccogli le evidenze;
- assegna un punteggio 0-3;
- identifica le metriche quantitative;
- annota il bisogno indiretto associato.

Alla fine, calcola il Waste Score totale e identifica i top 3 muda per impatto.

| **Elemento** | **Dettaglio** |
| --- | --- |
| **CON CHI** | Owner del processo + 2-3 operatori. |
| **QUANTO TEMPO** | 60-90 minuti per tutti i 9 muda. |
| **COME SI MISURA** | Ogni punteggio > 0 ha almeno un'evidenza concreta. Almeno 1 metrica quantitativa per muda. Bisogno indiretto annotato. |

## 3.1 Scoring

| **Punteggio** | **Significato** | **Criterio** |
| --- | --- | --- |
| **0** | Assente | Nessuna evidenza di questo spreco |
| **1** | Lieve | Presente ma marginale, impatto limitato |
| **2** | Moderato | Presente e visibile, impatto significativo |
| **3** | Grave | Sistemico, impatto pesante su flow e valore |

## 3.2 I 9 muda con annotazione bisogno indiretto

| **#** | **Muda** | **Bisogno indiretto associato** | **Domande chiave** |
| --- | --- | --- | --- |
| 1 | OVERPROCESSING | **Sì** | Quanti step a valore sul totale? Tool usati al 100%? Documentazione necessaria? |
| 2 | WAITING | **Sì: principale generatore** | Throughput time vs processing time? Solleciti ricorrenti? Status update richiesti? |
| 3 | OVERPRODUCTION | Indirettamente | Report con 0 visualizzazioni? Meeting senza decisioni? |
| 4 | DEFECTS | **Sì** | Tasso di rework (rilavorazione)? Errori ricorrenti? Comunicazioni di scuse? |
| 5 | MOTION | No (tipicamente) | > 5 tool aperti? > 30% tempo in meeting? |
| 6 | INVENTORY | Indirettamente | Licenze attive vs pagate? Backlog > 6 mesi? |
| 7 | TRANSPORT | **Sì** | Numero di handoff? Informazioni duplicate tra sistemi? |
| 8 | UNUSED TALENT | No (tipicamente) | % di tempo dei senior su task operativi? Idee proposte? |
| 9 | PERFECTION TRAP | **Sì** | Rilasci/90gg? Tempo fino al primo utente > 90gg? |

**Nota di lettura:** a parità di effetto, preferisci i muda con bisogno indiretto. L'ordine finale degli interventi si decide nello Step 5. Se li elimini, elimini anche il lavoro di trazione (status update, escalation, dashboard di tracking). Il beneficio è doppio: è il "doppio dividendo".

Per il dettaglio diagnostico di ciascun muda (definizione, domande, segnali, metriche quantitative), consulta la muda-checklist nelle reference del Lean Advisor.

## 3.3 Template Output — Muda Assessment Report

| **#** | **Muda** | **Score** | **Evidenze** | **Metrica** | **Bisogno indiretto** |
| --- | --- | --- | --- | --- | --- |
| 1 | OVERPROCESSING | [0-3] | [evidenza] | [misura] | Sì |
| 2 | WAITING | [0-3] | [evidenza] | [misura] | Sì (principale) |
| 3 | OVERPRODUCTION | [0-3] | [evidenza] | [misura] | Indirettamente |
| 4 | DEFECTS | [0-3] | [evidenza] | [misura] | Sì |
| 5 | MOTION | [0-3] | [evidenza] | [misura] | No |
| 6 | INVENTORY | [0-3] | [evidenza] | [misura] | Indirettamente |
| 7 | TRANSPORT | [0-3] | [evidenza] | [misura] | Sì |
| 8 | UNUSED TALENT | [0-3] | [evidenza] | [misura] | No |
| 9 | PERFECTION TRAP | [0-3] | [evidenza] | [misura] | Sì |

**WASTE SCORE TOTALE:** [somma] / 27

**TOP 3 MUDA PER IMPATTO:** [muda, score, dimensione DLI impattata, bisogno indiretto sì/no]

# 4. Sprint Kaizen — Template e Rituali

*Il miglioramento non è un progetto — è un'abitudine. 26 sprint/anno battono 2 progetti da 6 mesi.*

**COSA FARE:** Struttura il miglioramento continuo in sprint di 2 settimane con 3 rituali: Sprint Planning (1h), Monday Stand-up (15 min), Sprint Review + Retrospettiva (1h).

| **Elemento** | **Dettaglio** |
| --- | --- |
| **CON CHI** | Team operativo (3-7 persone), owner del processo, 1 stakeholder per la review. |
| **QUANTO TEMPO** | Planning: 1h (giorno 1). Stand-up: 15 min (ogni lunedì). Review + Retrospettiva: 1h (giorno 10). |
| **COME SI MISURA** | Ogni sprint produce un delta DLI documentato + delta sulle leve fisiche del flusso + eventuale delta di posizione sulla matrice di efficienza. Ogni retrospettiva produce almeno 1 cambiamento. |

## 4.1 Gli 8 principi dello Sprint Kaizen

- **Affettare l'elefante:** nessun intervento > 2 settimane. Se è più grande, spezzalo.

- **Misurare prima di partire:** definisci le metriche PRIMA dello sprint, non dopo.

- **Owner singolo:** ogni intervento ha UN owner (persona, non team).

- **Collegamento al DLI:** ogni sprint dichiara quale dimensione DLI impatta.

- **Leva fisica e matrice dichiarate:** ogni sprint dichiara quale delle tre leve fisiche aggredisce (bottleneck / WIP / variabilità). Dichiara anche quale movimento vuole produrre sulla Matrice di Efficienza, anche solo "mantenimento posizione attuale".

- **Ritmo, non eroismo:** la potenza è la cadenza costante.

- **Visibilità del flow:** ogni sprint dichiara dove si vede il flow e almeno una soglia. Per partire bastano tre numeri aggiornati a mano.

- **Standard e indicazioni:** la retrospettiva aggiorna uno standard. Le regole orientano: se il caso richiede altro, scrivi fatto, motivo, rischio accettato e segnale di revisione.

## 4.2 Sprint Planning (1h — Giorno 1)

### Obiettivo dello sprint

Chiedi: "Cosa vuoi ottenere in queste 2 settimane? Dillo in una frase."

Se la frase è vaga, chiedi: "Migliorare cosa? Quale muda aggredisci? Quale metrica muovi? Quale leva fisica del flusso muovi? Quale movimento sulla Matrice di Efficienza produci?"

### Interventi concreti (1-3 max)

Per ciascun intervento, definisci:

- Cosa fai (descrizione operativa)

- Chi è l'owner

- Done when (il criterio di completamento)

- Metrica di successo (numerica, non opinione)

- Quale dimensione DLI muove

- Quale leva fisica del flusso aggredisce (bottleneck / WIP / variabilità)

- Quale movimento sulla matrice di efficienza produce

## 4.3 Monday Stand-up (15 min)

Ogni lunedì mattina, il team condivide:

- Cosa è stato fatto la settimana scorsa

- Cosa si farà questa settimana

- Blocchi e dipendenze

- Aggiornamento rapido delle metriche

- Verifica della dashboard di flow: throughput time, WIP e throughput rispetto alla baseline. Se è scattata una soglia, il team dice quale azione ha attivato

## 4.4 Sprint Review + Retrospettiva (1h — Giorno 10)

### Review (30 min)

- Risultati vs obiettivi (con dati)

- DLI aggiornato

- Delta sulle leve fisiche del flusso

- Movimento sulla matrice di efficienza

- Demo dell'intervento al team + stakeholder

### Retrospettiva (30 min)

**Prima di tutto:** cosa è successo in questo sprint che le metriche non dicono?

**4 domande standard:**

- Cosa ha funzionato?

- Cosa non ha funzionato?

- Cosa abbiamo imparato?

- Cosa cambiamo nel prossimo sprint? Scegli almeno 1 cambiamento concreto prima di chiudere.

**5ª domanda — Standardizzazione**

- Cosa di questo sprint diventa nuovo standard? Quale documento va aggiornato (runbook, template, checklist, Definition of Done, playbook)? Chi lo mantiene? A chi lo comunichiamo?

*Senza standardizzazione, il miglioramento è personale e non si propaga. È il principio della capacità evolutiva (DLF v2.5 Sez 10.5.2).*

**6ª domanda — Lean Test (3 check anti-teatro lean)**

A fine retrospettiva, prima di chiudere, il practitioner conduce il **Lean Test** del DLF: tre domande operative che riconoscono il teatro lean mentre accade. Non scrivere le risposte nel report: ragionaci insieme all'Owner. Se una sola risposta è "no" o "non lo so", la deriva è già iniziata. Correggila subito.

| **Test** | **Domanda** | **Se NO** |
| --- | --- | --- |
| **1. Strumento orfano** | Prendi ogni strumento applicato in questo sprint. Sai dire in 30 secondi (a) quale principio del DLF serve e (b) quale valore concreto ne riceve il cliente del processo? | Lo strumento è orfano. Sospendilo o ricollegalo al principio. Meglio non farlo che farlo a vuoto. |
| **2. Metodo cosmetico** | Negli ultimi 3 sprint, una delle metriche di flusso si è mossa? (DLI, flow ratio, posizione sulla matrice, throughput time, lavoro di trazione). Con meno di 3 sprint scrivi "troppo presto" | Ferma gli sprint. Fai una diagnosi: stai aggredendo i sintomi invece della fonte di inefficienza dominante? Gli interventi sono troppo piccoli? Il management ha cambiato priorità senza dirlo? |
| **3. Strategia in fuga** | Negli ultimi 3 sprint, qualche cliente, interno o finale, ha avuto un'esperienza tangibilmente migliore? (Throughput time percepito più corto, meno solleciti, meno escalation) | Torna allo Step 0A (unità di flusso, confini) e 0C (bisogni). Probabilmente hai sbagliato a definire cosa il cliente vuole davvero. |

**Verdetto del Lean Test:**

- Tre sì → framework allineato, prosegui.

- Un no → correggi subito.

- Due no → fermati e rifletti prima del prossimo sprint.

- Tre no → torna alla Legge Zero.

Il numero di no è un segnale. Conta il motivo: cercalo prima di scegliere cosa fare.

**Setting:** il practitioner conduce il Lean Test *con* l'Owner del processo e *senza* chi ha interesse a mantenere lo status quo. Le risposte oneste richiedono un setting onesto.

# 5. Matrice FLOW — Prioritizzazione interventi (bottleneck-aware)

*Nota importante: la Matrice FLOW di questa sezione è la matrice impatto/complessità per prioritizzare gli interventi sul flusso. È diversa dalla Matrice di Efficienza del Pillar 3 (DLF v2.5 Sez 7.5), che è la matrice strategica flow × resource. Non confonderle: la prima serve a scegliere gli interventi (tattica), la seconda a posizionare il processo (strategica).*

**PRIMA — Scegli i candidati con il Pareto (regola 80-20).** Poche cause generano di solito la maggior parte dell'effetto:

- elenca le cause e misura l'effetto di ciascuna (ore perse, richieste, errori, costo);
- ordinale dalla più grande alla più piccola e somma le quote;
- prendi le poche che arrivano a circa l'80% dell'effetto: sono i candidati per la matrice.

L'80-20 è un orientamento, non una soglia fissa. I rischi gravi su persone, dati, sicurezza e leggi restano candidati anche se sono rari. Se le cause pesano tutte allo stesso modo, cerca una causa comune a monte.

**COSA FARE:** Posiziona ogni intervento candidato su una matrice 2x2 (impatto sul valore × complessità di intervento). Poi usa l'indicazione di priorità bottleneck-aware.

## 5.1 La matrice 2×2

| | **Bassa complessità** | **Alta complessità** |
| --- | --- | --- |
| **Alto impatto** | Quick win lean (risultato rapido) (priorità 1) | Investimento strategico (priorità 2) |
| **Basso impatto** | Riempitivo: solo se c'è tempo (priorità 3) | Da evitare (priorità 4) |

## 5.2 Regola di prioritizzazione

Usa queste indicazioni nell'ordine. Aiutano a confrontare gli interventi, non scelgono al posto tuo:

- Tra due interventi a pari quadrante, preferisci quello che muove una delle tre leve fisiche del flusso (bottleneck → WIP → variabilità).

- Tra due interventi che muovono leve fisiche diverse, preferisci quello che aggredisce il bottleneck.

- Tra due interventi a pari leva fisica, preferisci quello coerente con la transizione di quadrante dichiarata nello Step 0B. Esempio: nella transizione da Isole a Oceano, preferisci l'intervento che riduce l'utilizzo e libera il flow.

**Domanda guida:** se questo intervento riesce, di quanto si muove il throughput del sistema? Se la risposta è zero, l'intervento agisce su uno step che non è il bottleneck: rivedi la priorità o scrivi per quale altro motivo lo scegli.

**Seconda domanda:** cosa sappiamo di questo caso che i criteri non dicono? Un rischio sulle persone, un cliente in difficoltà o un team che ha bisogno di un primo risultato possono cambiare l'ordine. Scrivi il motivo e quando torni al bottleneck.

# 6. Applicazione per Dominio

Questa sezione contiene le guide rapide per applicare il DLF v2.5 ai 4 operational tracks specialistici (6.1-6.4) e al transversal layer (6.5). I tracks sono gli ambiti specialistici del lavoro quotidiano. Il transversal layer si applica quando un'iniziativa end-to-end attraversa più tracks contemporaneamente. Per il dettaglio operativo su ciascun track, vedi DLF v2.5 Sezione 12.

## 6.1 IT and Digital Service Delivery

| **Elemento** | **Dettaglio** |
| --- | --- |
| **Unità di flusso** | La richiesta dell'utente |
| **Bisogno diretto** | Servizio reso entro SLA con qualità e tempo di attesa adeguati |
| **Bisogni indiretti tipici** | Solleciti degli utenti, riassegnazioni manuali, riunioni di allineamento per ticket complessi, escalation al management, "report di stato" generati a posteriori, validazioni manuali di dato, riconciliazioni |
| **Catena interna** | L1 triage → L2 verifica → L3 specialista → vendor/HQ (sede centrale) → chiusura. Per i dati: ingestion → cleansing → modeling → BI (Business Intelligence) → consumo |
| **Quadrante target tipico** | Oceano (servizi critici), parte bassa Oceano (servizi standard ad alto volume) |
| **Bottleneck tipico** | L2 saturo, un solo SME (Subject Matter Expert, esperto della materia) a L3, fuso orario del vendor; per i dati: validatore unico, pipeline che si ferma per problemi di qualità dei dati |
| **Primo passo** | Mappa il flusso end-to-end del servizio o della pipeline dati. Identifica i rimbalzi tra livelli (segnale di catena cliente-fornitore rotta). Per i dati: definisci data contracts (accordi su formato e qualità dei dati) a monte |
| **Metrica chiave** | MTTR (qui: Mean Time To Restore, il tempo medio di ripristino) / cycle time del ticket; per i dati: freshness (aggiornamento), accuracy (accuratezza), completeness (completezza), misurate al consumo |

## 6.2 Cybersecurity

| **Elemento** | **Dettaglio** |
| --- | --- |
| **Unità di flusso** | Il processo di business da garantire integro, NON l'alert |
| **Bisogno diretto** | Protezione del processo di business |
| **Bisogni indiretti tipici** | Report di stato agli executive, meeting di crisi, comunicazioni interne/esterne, dashboard di stato degli incident |
| **Catena interna** | Detection → Triage → Analysis → Containment → Eradication → Recovery |
| **Quadrante target tipico** | Oceano: il business paga la velocità di risposta |
| **Bottleneck tipico** | Livello di approvazione per le azioni di risposta, SME singolo necessario per ogni decisione di severity |
| **Primo passo** | Mappa i processi di business critici e i rischi associati. L'unità di flusso NON è l'alert |
| **Metrica chiave** | Tempo di ripristino del processo di business, non tempo di chiusura dell'incidente |

## 6.3 Leadership & People

| **Elemento** | **Dettaglio** |
| --- | --- |
| **Unità di flusso** | Bisogno formativo / decisionale → competenza applicata o decisione presa |
| **Bisogno diretto** | Competenza applicabile nel processo reale, oppure decisione efficace presa in tempo utile |
| **Bisogni indiretti tipici** | Da training inefficace: chiamate di follow-up, sessioni di rinforzo, coaching individuale, materiale aggiuntivo. Da decision flow lento: riunioni di "allineamento", escalation, comitati ad hoc, task force su decisioni che dovrebbero essere routine |
| **Catena interna** | Per formazione: bisogno organizzativo → progettazione → erogazione → applicazione sul campo → coaching → misurazione impatto. Per decision-making: raccolta input → analisi → proposta → decisione → comunicazione → implementazione |
| **Quadrante target tipico** | Oceano (per programmi critici e per decisioni di valore competitivo) o parte bassa Oceano (per training a volumi alti) |
| **Bottleneck tipico** | Per formazione: assenza di occasioni applicative immediate dopo il training. Per decisioni: autorità di decisione concentrata in un singolo ruolo, o un rito (board mensile) per decisioni che servono settimanalmente |
| **Primo passo** | Fai un audit della formazione (cosa produce valore, cosa si traduce in azione). Mappa i rituali decisionali (quali esistono, quali producono decisioni, quali generano solo allineamento) |
| **Metrica chiave** | % partecipanti che applicano competenze a 30 giorni; tempo medio di decisione su classi di decisione standard; cambiamento comportamentale misurato con feedback tra pari |

## 6.4 AI Adoption

| **Elemento** | **Dettaglio** |
| --- | --- |
| **Unità di flusso** | Processo da accelerare o nuova capacità da creare |
| **Bisogno diretto** | Risparmio di tempo, qualità decisionale, riduzione carico cognitivo, capacità che oggi manca |
| **Leve di valore** | Efficienza, profittabilità, produttività. In più, ottimizzazione etica dei costi: le persone interne si riqualificano (reskill) con un piano nella roadmap; per il lavoro in outsourcing si pianifica l'uscita dal fornitore |
| **Dove cercare** | Lavoro a basso valore cognitivo; cose che oggi non possiamo fare; potenziale fermo per scalabilità o efficienza; processi non profittevoli per sprechi interni |
| **Bisogni indiretti tipici** | Validazione manuale degli output AI, training continuo agli utenti, gestione delle eccezioni |
| **Catena interna** | Data → Preprocessing → Modello → Output → Validazione umana → Uso operativo |
| **Quadrante target tipico** | Dipende dall'use case; tipicamente Oceano per AI critica, Isole per AI ad alto volume e basso valore unitario |
| **Bottleneck tipico** | Step cognitivo ripetibile non automatizzato. Se l'AI non agisce sul bottleneck, non muove il throughput. Per un'opportunità nuova: il limite che oggi la rende impossibile |
| **Persona nel giro** | Cinque ruoli: indirizza, decide, valida, interviene, migliora. Per "interviene" dichiara l'andon: segnale, stop, chi risponde, tempo di risposta, apprendimento |
| **Primo passo** | Scegli lo scopo: accelerare un processo o aprire un'opportunità. Mappa i candidati nei quattro punti di "Dove cercare" e scegli con il Pareto. Identifica il bottleneck o il limite. Semplifica il processo PRIMA di introdurre l'AI. Esegui l'AI Readiness Assessment sul processo. Avvia un pilota su 1-2 use case |
| **Metrica chiave** | Impatto reale dell'AI su metriche concrete vs aspettative; contributo al DLI (DLI dopo meno DLI prima) |
| **Se non puoi aspettare** | Adozione in debito: solo con un evento provato (mercato, persona cruciale, fornitore, volumi, regole), what-if, perimetro limitato, budget, firma di chi non ha proposto e piano di rientro (AI Readiness Assessment, Step 9 e 10) |

## 6.5 Digital Transformation Programs

Questo è il transversal layer. È strutturalmente diverso dai 4 tracks: si applica a iniziative end-to-end che attraversano più tracks. Include: lanci di piattaforme, migrazioni cloud, digitalizzazione di processi prima cartacei, ridisegno di customer journey (il percorso del cliente), consolidamenti applicativi.

| **Elemento** | **Dettaglio** |
| --- | --- |
| **Unità di flusso** | L'iniziativa di redesign / migrazione end-to-end di un processo di business (NON il progetto IT, NON la singola feature, NON il deliverable) |
| **Bisogno diretto** | Outcome di business del processo trasformato (cycle time -X%, conversion rate +Y%, adoption del nuovo processo a 90 giorni) |
| **Bisogni indiretti tipici** | Riunioni di stato di programma, dashboard di programma, escalation a steering committee, comunicazioni di slittamento, "war room" su deliverable critici, allineamenti tra tracks |
| **Catena interna** | Business needs → Product → Engineering → QA → Operations → Cliente (con orchestrazione esplicita tra tracks) |
| **Quadrante target tipico** | Oceano per programmi critici, parte bassa Oceano per programmi di consolidamento ad alto volume |
| **Bottleneck tipico** | Può vivere in uno qualsiasi dei 4 tracks toccati: code review (IT), security approval (Cyber), change management/formazione (Leadership), AI workflow non maturo (AI Adoption). Il bottleneck del programma è il bottleneck del track più lento toccato in quel momento |
| **Primo passo** | Identifica quali dei 4 operational tracks il programma attraversa. Ogni track avrà il suo sub-DLI. Il programma ha un DLI composito ponderato sul valore del business outcome. Se hai già digitalizzato e il processo digitale non funziona, segui il Percorso B della Legge Zero. Se stai lanciando, applica la Legge Zero in modo rigoroso prima di scegliere la tecnologia |
| **Metrica chiave** | DLI composito del programma pre/post + outcome di business (le metriche del processo trasformato) |
| **Quando applicarlo** | Quando l'iniziativa NON è gestione di un servizio in esercizio ma redesign / migrazione / lancio di un processo di business. Spesso un programma di trasformazione concluso lascia un servizio operativo. Da quel momento il servizio vive nel suo operational track (es. una nuova piattaforma lanciata via 6.5 diventa servizio gestito via 6.1) |

# 7. Lean Advisor — Guida all'uso dell'AI Operativa

Il Lean Advisor è una skill AI interattiva che guida l'applicazione operativa del DLF v2.5. Non è un chatbot che spiega la teoria lean. È uno strumento operativo che ti accompagna in assessment concreti, calcoli reali e decisioni strutturate.

**QUANDO USARLO:** Usalo quando vuoi applicare il DLF v2.5 a un processo reale con una guida passo-passo.

## 7.1 Le 5 Modalità Operative

Le modalità sono 5. La Matrice di Efficienza, la catena interna, la frontiera raggiungibile e il Pillar 5 (Jidoka digitale) sono DENTRO la Modalità 1 (Assessment DLI). Non hanno una modalità separata. Questa scelta protegge la coerenza del flusso operativo: la matrice e Jidoka sono strumenti dell'assessment, non assessment a sé.

| **Modalità** | **Quando usarla** | **Cosa fa** | **Output** |
| --- | --- | --- | --- |
| **1. Assessment DLI** | Vuoi misurare la salute lean di un processo | Guida Step 0 → Step 6 completo, incluso Step 0B matrice, Step 0C bisogni, Step 0D catena interna, Step 2 con WIP/bottleneck/variabilità, Step 5 matrice-aware (transizione + frontiera) | Report DLI con baseline, metriche di fisica del flusso, posizionamento sulla matrice di efficienza, frontiera raggiungibile, piano di intervento matrice-aware |
| **2. Muda Scan** | Vuoi analizzare gli sprechi di un processo | Guida attraverso i 9 muda con scoring e annotazione bisogno indiretto associato | Muda Assessment Report con priorità in base al doppio dividendo |
| **3. Sprint Kaizen** | Vuoi strutturare interventi in sprint | Definisce obiettivi, owner, metriche, leva fisica del flusso impattata, movimento atteso sulla matrice | Sprint Card + template rituali |
| **4. Legge Zero** | Stai per scegliere una tecnologia o metodologia | Guida nel workflow a 3 percorsi, con check su bisogni diretti | Decision Record strutturato |
| **5. DLI Calculator** | Hai i dati e vuoi calcolare il DLI | Raccoglie dati, calcola, interpreta. Raccoglie WIP/bottleneck/variabilità per orientare lo Step 5. Raccoglie anche quadrante attuale e target per il layer matrice | DLI Scorecard + leve fisiche + posizionamento matrice |

**Percorso AI Readiness.** Per il track AI Adoption il Lean Advisor guida anche l'AI Readiness Assessment. È un percorso di track, non una sesta modalità. Propone un verdetto per ogni parte del processo, una roadmap e una decisione sul lock-in.

## 7.2 Come iniziare una sessione

Apri una conversazione nel progetto DLF e descrivi cosa vuoi fare. Esempi:

- "Voglio fare un assessment DLI sul processo di incident response" → Modalità 1

- "Voglio analizzare gli sprechi nel processo di onboarding" → Modalità 2

- "Ho identificato 3 interventi, aiutami a strutturare lo sprint" → Modalità 3

- "Stiamo per scegliere un nuovo SIEM, guidami con la Legge Zero" → Modalità 4

- "Ho i dati della Value Stream Map, calcoliamo il DLI" → Modalità 5

- "Conviene usare l'AI in questo processo?" → percorso AI Readiness

## 7.3 Cosa aspettarsi

- Il Lean Advisor procede un blocco alla volta. Non ti pone 20 domande insieme.

- Chiede evidenze concrete per ogni punteggio.

- Non inventa dati. Se mancano informazioni, lo segnala e suggerisce come raccoglierle.

- Produce output strutturati: report, scorecard, sprint card, decision record.

- Segue fedelmente il DLF v2.5. Non semplifica le formule e non salta step in silenzio. Propone, ma decide la persona.

- Distingue chiaramente i dati qualitativi dai quantitativi. Segnala quando una valutazione è qualitativa e non rigorosa (variabilità, frontiera raggiungibile, posizione sulla matrice).

## 7.4 Suggerimenti per sessioni efficaci

- Prepara i dati prima della sessione: tempi del processo, numero di tool, handoff, livelli di approvazione, stima WIP per step.

- Prepara la dichiarazione del quadrante target. Parla in anticipo con il business owner per sapere se il modello è "prezzo" (Isole), "velocità" (Oceano) o misto (un target per famiglia di casi). Se non c'è ancora una risposta, si parte con un target provvisorio.

- Coinvolgi le persone giuste: chi vive il processo dà le risposte migliori.

- Non avere fretta: un assessment fatto bene in 3 sessioni vale più di uno fatto male in 1.

- Salva gli output: il Lean Advisor può generare file Word, Excel e presentazioni dei risultati.

- Usa i risultati. Il DLI non è un numero da mettere in una slide: è la baseline da cui partire per il primo Sprint Kaizen. Anche il posizionamento sulla matrice e la frontiera raggiungibile sono baseline strategiche. Tracciali sprint dopo sprint.

## 7.5 Percorso consigliato per il primo utilizzo

| **Sessione** | **Durata** | **Cosa fare** | **Output** |
| --- | --- | --- | --- |
| **Sessione 1** | 105-150 min | Step 0 completo (0A + 0B matrice + 0C bisogni + 0D catena interna + 0E visibilità del flusso) + Step 1 (Selezione) + inizio Step 2 | Unità di flusso, posizionamento matrice (attuale + target + frontiera), bisogni diretti/indiretti, matrice catena interna, confini processo, gap Jidoka dominante, primi step mappati |
| **Sessione 2** | 105-150 min | Completa lo Step 2 (inclusi WIP, bottleneck, variabilità) + Step 3 (Muda Assessment) | Value Stream Map completa con metriche di fisica del flusso + Waste Score + annotazioni bisogni indiretti |
| **Sessione 3** | 60-90 min + 60 min per lo Sprint Planning | Step 4 (Calcolo DLI) + Step 5 (Piano matrice-aware) + Sprint Planning | DLI Scorecard + interpretazione su frontiera + leve fisiche identificate + Sprint Card #1 con leva fisica e movimento atteso sulla matrice |

# Nota finale

*Meno complessità, più risultati.*

Questa guida è un documento vivo. Si aggiorna con l'esperienza dei piloti, con i feedback del team, con i risultati degli sprint. Il framework ha 4 valori culturali e 5 pillar:

- Legge Zero
- Catena cliente-fornitore interno
- Tre Leggi del Flusso + Matrice di Efficienza
- Bisogni diretti e indiretti
- Visibilità del flusso e Jidoka digitale

Il principio che vale per il framework vale anche per questa guida: se qualcosa non funziona, semplifica. Se qualcosa manca, aggiungi. Se qualcosa è superfluo, togli. Kaizen.

*— Digital Lean Framework, Guida Operativa v1.5*
