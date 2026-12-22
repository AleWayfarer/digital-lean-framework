---
asset: ai-readiness-assessment
version: 0.1
status: bozza
compatible-with: DLF v2.4 · Guida Operativa v1.4
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# AI Readiness Assessment — Bozza (v0.1)

Asset operativo del track **AI Adoption** del DLF. Serve a rispondere a due domande su **un processo**:

1. **Quanto è pronto per l'AI?** Non in astratto, ma oggi, in questa organizzazione, con questi dati e queste persone.
2. **Qual è il modello di applicazione dell'AI più adatto?** Conversazionale, AI in un passo del flusso, agentico;
   modello di frontiera o locale; fornitore esterno o soluzione costruita in casa. E con quale roadmap ci si arriva.

> **Stato: bozza v0.1.** Il percorso e le scale sono una prima proposta, da provare sul campo prima di diventare
> stabili. Non c'è ancora un indice composito: la v0.1 produce un **profilo** per dimensione e una decisione
> motivata (vedi "Perché ancora nessun indice composito").

**Posizione nel framework.** L'asset estende il track AI Adoption (DLF v2.4 Sez 12.4, Guida Operativa v1.4 Sez 6.4)
e ne applica la regola "process before model". Si mette fra il "processo pulito" (Legge Zero, Assessment DLI, Sprint
Kaizen) e la scelta di "quale AI metterci". Non sostituisce nessun asset esistente e non cambia valori, pillar, muda né
la formula del DLI.

**Cosa non è.** Non è una valutazione della maturità AI di un'intera azienda (quella entra solo come uno dei vincoli,
Step 4), non è una gara fra fornitori e non è un business case finanziario completo. È una lente lean su un processo.

---

## Prerequisiti

| Prerequisito | Perché |
|---|---|
| Processo identificato, con unità di flusso e confini (Assessment DLI, Step 0A) | Si valuta un processo, non "l'AI in azienda" |
| Value Stream Map disponibile, anche grezza (Assessment DLI, Step 2) | Serve sapere dove sta il bottleneck e se è cognitivo |
| Un DLI di partenza, se c'è | Fa da baseline per misurare il ritorno di valore (Step 7) |

Se manca la mappa del processo, si parte da lì: senza mappa questo assessment produce opinioni, non decisioni.

---

## Il percorso in sintesi

| Step | Domanda | Esito |
|---|---|---|
| **0. Legge Zero** | Il processo è stato semplificato? Il bottleneck è cognitivo e ripetibile? | Cancello: se no, prima uno Sprint Kaizen, niente AI |
| **1. Processo** | Volume, ripetitività, variabilità, eccezioni, costo dell'errore | Idoneità del processo |
| **2. Dati** | Struttura, qualità, disponibilità, classificazione, dati personali | Vincoli sul tipo di modello e su dove gira |
| **3. Rischio e autonomia** | Quanto è critico l'output? Serve la validazione umana? Si può fermare la linea? | Livello di autonomia ammesso |
| **4. Maturità AI dell'organizzazione** | Competenze, governance, strumenti, esperienza | Quanto in alto si può andare oggi |
| **5. Costo totale** | Quanto costa, in denaro e in persone, costruirlo e tenerlo in vita? | Costo economico e costo umano stimati |
| **6. Lock-in e sourcing** | AI esterna o modello locale? Fornitore o costruzione in casa? Quanto è reversibile? | Livello di lock-in, rischio e decisione sul debito |
| **7. Ritorno di valore** | Cosa produce di misurabile, anche non economico? Toglie spreco o lo sposta? | Ritorno atteso con baseline e metrica, bilancio lean |
| **8. Impatto del cambiamento** | Chi cambia lavoro, come, con quale fatica? | Livello di impatto e piano per le persone |
| **9. Modello di applicazione** | Incrocio degli Step 1-8 | Verdetto e modello per ogni parte del processo, alternative scartate con motivo |
| **10. Roadmap** | Cosa blocca l'adozione, come si toglie, da dove si parte | Piano di sblocco, piano anti lock-in e gradini, oppure perché l'adozione è sconsigliata |

Ogni step ha il suo esito: un cancello (Step 0), un livello 0-3, un livello di autonomia A0-A3 oppure
basso/medio/alto. Ogni esito porta una motivazione di una riga e la sua fonte: dato misurato, documento, intervista o
stima. Le scale servono a ragionare, non a sommare: lo Step 9 le legge come vincoli.

**Decide la persona.** Per l'idoneità del processo (Step 1) e il lock-in (Step 6) la regola propone un livello a partire
dal fattore peggiore. Chi conduce l'assessment può cambiarlo, in più o in meno, scrivendo il motivo. Il report riporta
il livello della regola, quello scelto, chi ha deciso e perché. Una skill o un agente può proporre la modifica, non
deciderla. Le regole dello Step 9 si applicano al livello scelto e non si possono
derogare.

**Se manca un dato, si scrive `non valutato`.** Non si riempie il vuoto con una stima ottimista. Se manca un esito che
serve allo Step 9, la raccomandazione resta condizionata e il pilota non parte: raccogliere quel dato diventa un blocco
da rimuovere (Step 10).

---

## Step 0 — Legge Zero (cancello)

**Prima domanda: dove sta l'AI oggi?**

| Situazione | Come si legge l'assessment |
|---|---|
| `assente` | Si valuta se introdurla. Valgono tutte le domande qui sotto |
| `già nel processo` | Si valuta se tenerla com'è, correggerla, ridurla o estenderla. Il cancello vale per l'estensione; gli Step 2-8 si applicano a ciò che è già in uso |
| `parte del prodotto` | L'AI è ciò che il cliente riceve, non un modo per produrlo. Per quella parte le domande su bottleneck e "problema senza AI" non si applicano; valgono gli Step 2-8. Il processo intorno si valuta a parte |

Prima semplifica, poi digitalizza, poi automatizza. L'AI su un processo rotto produce risultati sporchi più in fretta
e somiglia a un successo (DLF Sez 12.4).

| Domanda | Se la risposta è no |
|---|---|
| Il processo è stato mappato e i muda gravi sono stati aggrediti? | Assessment DLI e Sprint Kaizen prima di tutto |
| Il bottleneck del processo è un'attività cognitiva e ripetibile? | L'AI non muove il throughput: si interviene sul vero bottleneck |
| Il bisogno diretto è chiaro (tempo, qualità decisionale, carico cognitivo)? | Torna a VALUE: senza bisogno chiaro è AI washing |
| Il problema resterebbe anche senza AI, cioè c'è un problema prima della tecnologia? | Se l'AI è la soluzione in cerca di un problema, fermati |

**Esito:** la situazione di partenza, e `passa` oppure `non passa` (con l'azione lean da fare prima). Un
processo che non passa può comunque ottenere una roadmap (Step 10), il cui primo gradino non è AI.

---

## Step 1 — Idoneità del processo

| Fattore | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Volume** | Occasionale | Settimanale | Giornaliero | Continuo, molte istanze al giorno |
| **Ripetitività** | Ogni caso è diverso | Schema riconoscibile, molte variazioni | Schema stabile con varianti note | Schema stabile e standardizzato |
| **Variabilità degli input** | Imprevedibile | Alta | Media, con categorie note | Bassa |
| **Eccezioni** | Sono la regola | Frequenti | Rare e riconoscibili | Rarissime e gestite da regola |
| **Costo dell'errore** | Grave e irreversibile | Grave ma recuperabile | Moderato | Basso e subito visibile |

**Come si ricava l'idoneità** (senza somme, decide il fattore più debole):

- **Bassa:** almeno uno fra ripetitività, variabilità degli input ed eccezioni è a 0.
- **Alta:** tutti e cinque i fattori sono almeno a 2.
- **Media:** tutti gli altri casi.

Il livello si può cambiare motivandolo ("Decide la persona"). Il costo dell'errore torna nello Step 3, dove limita
l'autonomia.

**Esito:** idoneità del processo (bassa, media, alta) e il passo del flusso in cui l'AI avrebbe più leva. La leva
massima è sul bottleneck cognitivo ripetibile (Guida Operativa Sez 6.4).

---

## Step 2 — Dati

La catena interna del track è data → preprocessing → modello → output → validazione umana → uso operativo: dati sporchi
al primo anello generano bisogni indiretti lungo tutta la catena (DLF Sez 12.4).

| Fattore | Domanda |
|---|---|
| **Struttura** | Dati strutturati, semi-strutturati (documenti, email) o non strutturati (voce, immagini)? |
| **Qualità** | Completi, coerenti, aggiornati? Chi ne è il proprietario? |
| **Disponibilità** | Si raggiungono con un'integrazione stabile o servono passaggi a mano? |
| **Classificazione** | Pubblici, interni, riservati, segreti? Ci sono dati personali o di categorie particolari? |
| **Vincoli di residenza** | Possono uscire dal perimetro dell'organizzazione? Da quale giurisdizione? |

**Qualità dei dati:**

| Livello | Significato |
|---|---|
| 0 | Dati assenti, o inaffidabili al punto da rifarli a mano |
| 1 | Dati presenti ma incompleti o incoerenti, senza un proprietario |
| 2 | Dati affidabili per i casi principali, con un proprietario e lacune note |
| 3 | Dati completi, coerenti, aggiornati e raggiungibili con un'integrazione stabile |

**Esito:** qualità dei dati (0-3) e **vincolo sul modello**. Il vincolo lo decide il dato più delicato che il modello
deve leggere, non la media:

| Vincolo | Significato |
|---|---|
| `nessuno` | Si può usare qualunque modello, anche di frontiera via servizio esterno |
| `contrattuale` | Servizio esterno solo con garanzie (nessun addestramento sui dati, residenza, cancellazione) |
| `perimetro` | I dati non escono: modello locale o in un ambiente dedicato dell'organizzazione |

**Dalla classificazione al vincolo** (punto di partenza: leggi, contratti e regole interne più severe prevalgono):

| Dati | Vincolo |
|---|---|
| Pubblici | `nessuno` |
| Interni o personali | `contrattuale` |
| Riservati | Lo decide l'organizzazione, `contrattuale` o `perimetro`; finché non decide, `perimetro` |
| Segreti o di categorie particolari | `perimetro` |

Il vincolo vale per ogni servizio che tocca i dati, compresi trascrizione e piani gratuiti: un piano che permette al
fornitore di usare i dati per migliorare i suoi prodotti non rispetta il vincolo `contrattuale`.

---

## Step 3 — Rischio e autonomia

Il Pillar 5 (Jidoka digitale) chiede di vedere l'anomalia e di poter fermare la linea. Più l'output è critico, più
serve la persona nel giro, e più serve poter fermare l'AI quando devia.

| Livello di autonomia | Descrizione | Ammesso se |
|---|---|---|
| **A0 — Assistenza** | L'AI propone, la persona decide e agisce | Sempre |
| **A1 — Bozza validata** | L'AI produce l'output, una persona lo valida prima dell'uso | Output verificabile in poco tempo |
| **A2 — Esecuzione supervisionata** | L'AI agisce, la persona controlla a campione e sulle anomalie | Errore recuperabile, anomaly detection attiva, stop-the-line possibile |
| **A3 — Esecuzione autonoma** | L'AI agisce da sola entro confini definiti | Errore a basso costo e subito visibile, monitoraggio continuo, rollback |

**Esito:** livello massimo di autonomia ammesso dal rischio, e i dispositivi Jidoka richiesti (monitoraggio
dell'output, soglie, stop-the-line, validazione umana).

---

## Step 4 — Maturità AI dell'organizzazione

La maturità non si valuta in assoluto: si valuta per capire quanto in alto si può andare **oggi** su questo processo.

| Livello | Competenze | Governance | Strumenti ed esperienza |
|---|---|---|---|
| **0 — Assente** | Nessuno sa usare l'AI nel lavoro | Nessuna regola | Uso sporadico e personale |
| **1 — Esplorazione** | Alcune persone la usano bene | Regole di base sull'uso dei dati | Assistenti conversazionali adottati |
| **2 — Integrazione** | Un gruppo sa costruire flussi con AI | Regole, responsabilità e revisione dei casi d'uso | AI dentro alcuni processi, con metriche |
| **3 — Orchestrazione** | Competenze per agenti, valutazione e monitoraggio | Gestione del rischio AI, inventario dei casi d'uso, audit | Agenti in produzione, valutati e monitorati |

Se le tre colonne danno livelli diversi, vale il più basso: è quello il gap da colmare per primo.

**Esito:** livello di maturità (0-3) e i gap che bloccano il gradino successivo.

---

## Step 5 — Costo totale (economico e umano)

Il costo di un'AI non è la licenza. Il DLF conta anche i bisogni indiretti che l'AI genera: validazione manuale,
gestione delle eccezioni, formazione continua (DLF Sez 12.4). E conta le persone: il valore culturale della sobrietà
di risorse (Sez 4.3) vale anche per l'energia delle persone.

**Costo economico**, stimato per 12 mesi:

| Voce | Esempi |
|---|---|
| Uso del modello | Licenze per persona, consumo a token o a chiamata, hardware per il modello locale |
| Costruzione | Integrazione con i sistemi, preparazione dei dati, prompt e flussi, test |
| Esercizio | Monitoraggio, aggiornamento dei modelli, manutenzione dei flussi, supporto |
| Validazione umana | Ore delle persone che controllano l'output (spesso la voce più sottovalutata) |
| Uscita | Quanto costerebbe cambiare soluzione (si collega allo Step 6) |

**Costo umano**, valutato con le persone che fanno il lavoro:

| Voce | Domanda |
|---|---|
| Apprendimento | Quanto tempo e fatica servono per lavorare bene con la nuova soluzione? |
| Carico cognitivo | Il controllo dell'output sostituisce lavoro o si aggiunge? |
| Fiducia | Le persone si fideranno dell'output, o lo rifaranno da capo per sicurezza? |
| Competenze | Quali competenze si perdono se l'AI fa il lavoro (rischio di de-skilling)? |
| Senso del lavoro | Il ruolo resta riconoscibile e con un valore che la persona sente suo? |

**Esito:** costo economico stimato (con fascia di incertezza) e costo umano (basso, medio, alto) con la motivazione.
Un costo umano alto non è un veto, ma entra nello Step 8 e nella roadmap.

---

## Step 6 — Lock-in e sourcing

Due assi indipendenti, da decidere in modo esplicito e non per inerzia:

| Asse | Opzioni |
|---|---|
| **Dove gira il modello** | Modello di frontiera via servizio esterno · modello aperto in un ambiente dell'organizzazione · modello locale sul dispositivo o sul server · ibrido (locale per i dati vincolati, frontiera per il resto) |
| **Chi costruisce la soluzione** | Prodotto di un fornitore, configurato (buy) · piattaforma di un fornitore con flussi propri (assemble) · soluzione costruita in casa (make) |

**Fattori di lock-in** (0 = nessuno, 3 = forte):

| Fattore | Domanda |
|---|---|
| Portabilità dei dati | Dati, configurazioni e storico escono in formati aperti? |
| Portabilità della logica | Prompt, flussi e regole sono nostri e riusabili su un altro modello? |
| Dipendenza da funzioni proprietarie | La soluzione usa funzioni che esistono solo da quel fornitore? |
| Costo di uscita | Quanto costa, in tempo e denaro, cambiare modello o fornitore? |
| Controllo dei cambiamenti | Chi decide quando il modello cambia versione e comportamento? |
| Sovranità | Giurisdizione, residenza dei dati, continuità del fornitore |

**Come si ricava il livello:** alto se almeno un fattore è a 3, medio se il massimo è 2, basso se nessuno supera 1.
Il livello si può cambiare motivandolo ("Decide la persona").

### Il lock-in come debito

Un lock-in non è sempre un errore. È un debito: si riceve subito qualcosa (velocità, capacità, apprendimento) e si
paga dopo. Il **capitale** è il costo di uscita; gli **interessi** sono ciò che la dipendenza costa ogni mese, in
denaro, adattamenti subiti e lavoro in più. Con livello medio o alto si valuta il rischio, poi si decide se accettarlo.

**1. Valutazione del rischio.** Per ogni scenario si stimano probabilità e impatto sui prossimi 12 mesi, tenendo conto
delle contromisure già attive, non di quelle previste.

| Scenario | Domanda |
|---|---|
| Prezzo e limiti | Cosa succede se il prezzo raddoppia o le quote si riducono? |
| Modello | Cosa succede se il modello o una sua funzione cambia comportamento o viene ritirata? |
| Condizioni | Cosa succede se cambiano le regole sull'uso dei dati o la giurisdizione? |
| Continuità | Per quanto tempo il processo regge se il servizio è fermo? |
| Competenze | Chi sa ancora fare o controllare il lavoro senza quel fornitore? |

| Probabilità | Impatto basso | Impatto medio | Impatto alto |
|---|---|---|---|
| **Bassa** | Basso | Basso | Medio |
| **Media** | Basso | Medio | Alto |
| **Alta** | Basso | Alto | Alto |

Il rischio del lock-in è quello dello scenario peggiore.

**2. Decisione sul debito.** Il debito è **positivo** solo se valgono tutte queste condizioni:

- quello che si riceve è scritto, misurabile e vale più di capitale e interessi;
- il rischio non è alto;
- il costo di uscita è stimato, e chi possiede il processo può sostenerlo;
- il vincolo sui dati (Step 2) è rispettato;
- la dipendenza non aumenta nell'insieme i bisogni indiretti e non fa salire nessun muda, Unused Talent compreso
  (bilancio lean, Step 7);
- ci sono un responsabile, una data di revisione e una soglia che fa scattare l'uscita.

| Decisione | Quando | Cosa segue |
|---|---|---|
| `non rilevante` | Lock-in basso | Nessun piano |
| `debito positivo` | Tutte le condizioni sono vere | Si accetta per iscritto; si controllano soglia e data di revisione |
| `debito da ridurre` | Manca almeno una condizione, ma si può ottenere | Piano anti lock-in (Step 10) |
| `debito non accettabile` | Una condizione manca e non si può ottenere, o il vincolo sui dati non si può rispettare | Si cambia opzione su uno dei due assi |

La decisione è di chi possiede il processo; una skill o un agente può proporla. Si conferma dopo lo Step 7, quando il
bilancio lean è noto.

**Esito:** livello di lock-in (basso, medio, alto), scelta motivata sui due assi, decisione sul debito e, se il
livello è medio o alto, rischio (basso, medio, alto) con lo scenario peggiore.

---

## Step 7 — Ritorno di valore

VALUE nel track AI Adoption: "non 'abbiamo l'AI' ma 'l'AI produce questo risultato misurabile su questo processo
specifico'" (DLF Sez 12.4). Il ritorno non è per forza economico.

| Tipo di ritorno | Metrica di esempio |
|---|---|
| Tempo | Ore risparmiate per ciclo, throughput time, Flow Ratio |
| Qualità | Tasso di errore e di rework, decisioni corrette, Defects |
| Carico cognitivo | Tempo su attività a basso valore cognitivo, percezione del carico |
| Rischio | Errori evitati, controlli che prima non si facevano |
| Esperienza del cliente | Tempi di risposta, soddisfazione del cliente interno o esterno |
| Apprendimento | Competenze nuove, capacità di replicare la soluzione su altri processi |
| Economico | Costo per unità di flusso, costi evitati |

**Regole:**

- **Baseline prima, misura dopo.** Si misura la metrica scelta prima dell'intervento e a ogni Sprint Kaizen.
- **Netto dei bisogni indiretti.** Il tempo risparmiato si conta al netto della validazione e delle eccezioni.
- **Confronto con il costo totale.** Il ritorno si legge contro il costo dello Step 5, umano compreso. Il ritorno
  economico (ROI) si calcola quando ha senso, ma non è l'unico criterio.
- **Una metrica principale.** Una sola metrica decide se il gradino ha funzionato; le altre accompagnano.

### Bilancio lean: bisogni indiretti e muda

Un'AI che fa risparmiare ore in un passo può creare lavoro in quello dopo. Il ritorno vale solo se lo spreco cala
**nell'insieme**, non se si sposta. Si confrontano oggi e dopo l'adozione; nel pilota la
stima si sostituisce con la misura.

**Bisogni indiretti** (o secondari): sono sintomo, non valore (DLF Sez 8). Per ogni riga si contano richieste o ore alla
settimana, oggi e dopo.

| Bisogno indiretto | Come può crearlo l'AI |
|---|---|
| Controllo | Output da rileggere, verificare o rifare |
| Chiarimento | Risposte ambigue, richieste incomplete rimandate alla persona |
| Stato | "A che punto è l'agente?", notifiche e cruscotti da seguire |
| Decisione | Proposte prodotte più in fretta di quanto una persona riesca ad approvarle |
| Rassicurazione | Clienti o colleghi che chiedono conferma a una persona |
| Manutenzione | Istruzioni, integrazioni e versioni da tenere aggiornate |

**Muda.** I 9 muda si valutano 0-3 con la Muda Checklist, oggi e dopo. Con l'AI meritano attenzione:

| Muda | Segnale con l'AI |
|---|---|
| Waiting | La coda si sposta davanti a chi approva |
| Overproduction | Testi, report e proposte che nessuno usa |
| Defects | Errori plausibili, scoperti tardi |
| Inventory | Bozze e richieste aperte che si accumulano |
| Overprocessing | Un modello o un agente dove bastava una regola |
| **Unused Talent** | Vedi sotto |

**Talento sprecato (Unused Talent).** Il DLF avverte che l'AI rischia di amplificarlo (Sez 10.3), perciò si guarda
sempre da solo, anche se il totale dei muda migliora:

- Il tempo liberato a quale lavoro di maggior valore va? Se nessuno lo sa dire, non è ancora un ritorno.
- Chi ha più esperienza passa a decidere meglio, o a correggere bozze dell'AI?
- Chi sta imparando continua a fare pratica sui casi che formano il mestiere?
- Chi fa il lavoro può cambiare o fermare l'AI, o la subisce?

Se l'AI è già in uso, il confronto è fra prima dell'AI e oggi. Se il dato di prima manca, si parte da oggi e si scrive.

| Bilancio lean | Quando |
|---|---|
| `migliora` | I bisogni indiretti calano nell'insieme, nessun muda peggiora e il tempo liberato ha una destinazione |
| `neutro` | Nessun peggioramento, ma manca almeno una delle altre condizioni |
| `peggiora` | I bisogni indiretti aumentano nell'insieme, o almeno un muda sale, Unused Talent compreso |

**Esito:** ritorno atteso (basso, medio, alto) con metrica principale, baseline e soglia di successo; bilancio lean con i
bisogni indiretti creati e tolti, e il punteggio di Unused Talent oggi e dopo.

---

## Step 8 — Impatto del cambiamento

L'AI cambia il lavoro delle persone prima di cambiare il processo. È il punto di contatto con il track
Leadership & People (DLF Sez 12.3).

| Fattore | Domanda |
|---|---|
| Persone toccate | Quanti ruoli e quante persone cambiano il loro modo di lavorare? |
| Profondità | Cambia uno strumento, un'attività o il ruolo? |
| Competenze nuove | Cosa devono imparare (usare, controllare, correggere l'AI)? |
| Resistenza attesa | Paure (sul lavoro, sul controllo, sull'errore), esperienze passate |
| Responsabilità | Chi risponde dell'output quando l'AI sbaglia? |
| Comunicazione | Come e quando lo si dice, con quale coinvolgimento di chi fa il lavoro? |

**Esito:** livello di impatto (basso, medio, alto) e le azioni per le persone che entrano nella roadmap
(coinvolgimento, formazione, ruoli e responsabilità, tempi di adozione).

---

## Step 9 — Modello di applicazione

Si incrociano gli step precedenti. Prima i **vincoli**, che escludono opzioni; poi le **preferenze**, che scelgono fra
quelle rimaste.

**Il modello di interazione:**

| Modello | Cosa fa l'AI | Autonomia tipica |
|---|---|---|
| **Conversazionale** | Assiste la persona su richiesta (domande, bozze, sintesi) | A0 |
| **AI in un passo del flusso** | Esegue un passo definito del processo (classificare, estrarre, redigere) dentro un flusso governato da regole | A1-A2 |
| **Agentico supervisionato** | Pianifica ed esegue più passi con strumenti, con una persona sulle anomalie | A2 |
| **Agentico autonomo** | Porta a termine il lavoro entro confini definiti | A3 |

**Il modello e dove gira:** frontiera esterno, aperto in ambiente dedicato, locale, ibrido (Step 2 e Step 6).

**Regole di decisione (v0.1):**

1. **Cancello.** Se lo Step 0 non passa, nessuna AI nuova: la raccomandazione è lean. L'AI già in uso si tiene solo se
   rispetta le regole 2, 3, 6 e 8; altrimenti si corregge, si riduce o si spegne.
2. **Autonomia.** L'autonomia raccomandata non supera il minimo fra quella ammessa dal rischio (Step 3) e quella
   sostenibile dalla maturità (Step 4: 0 → A0; 1 → fino ad A1; 2 → fino ad A2; 3 → fino ad A3).
3. **Dati.** Qualità 0 → prima si sistemano i dati, niente pilota; qualità 1 → al massimo A1. Vincolo
   `perimetro` → modello locale o in ambiente dedicato; vincolo `contrattuale` → servizio esterno solo con garanzie
   scritte.
4. **Idoneità.** Idoneità del processo bassa → al massimo conversazionale, finché il processo non si standardizza.
5. **Costo e ritorno.** Ritorno e costo totale (Step 5 e Step 7) si confrontano sugli stessi 12 mesi. Se il ritorno è
   economico, si confrontano le cifre; se non lo è, chi possiede il processo scrive perché vale quel costo, umano
   compreso. Se il ritorno non regge il confronto, si sceglie un modello più semplice o si cambia processo.
6. **Lock-in.** A parità di esito si preferisce l'opzione più reversibile. `debito da ridurre` → si parte solo con il
   piano anti lock-in; `debito non accettabile` → l'opzione è esclusa.
7. **Impatto.** Impatto alto → il pilota parte da A0, anche se è ammesso di più, e si sale con le persone, non prima
   di loro.
8. **Bilancio lean.** `peggiora` → è un blocco e non si procede: si ridisegna l'uso dell'AI o si sceglie un modello più
   semplice. Diventa `sconsigliata` solo se peggiora anche dopo il ridisegno.
   `neutro` → solo pilota; si estende quando il bilancio diventa `migliora`.

**Verdetto per parte del processo.** Un verdetto unico nasconde le differenze: l'uso attuale può andare corretto,
l'estensione può essere pronta e l'autonomia completa sconsigliata. Si divide il processo in poche parti, solo dove il
verdetto cambia davvero: uso attuale ed estensione, passi diversi del flusso, prodotto e processo intorno, gradini di
autonomia. Ogni parte riceve uno di questi verdetti; se uno step dà esiti diversi, si scrivono per parte.

| Verdetto | Quando | Cosa segue |
|---|---|---|
| `procedi` | Nessun vincolo aperto, ritorno che regge il costo, bilancio lean che non peggiora | Roadmap di adozione (Step 10) |
| `rimuovi i blocchi` | L'AI avrebbe senso, ma uno o più vincoli oggi la fermano e si possono togliere | Piano di sblocco, poi roadmap (Step 10) |
| `sconsigliata` | Vale almeno un motivo della tabella "Adozione sconsigliata" (Step 10) | Motivo, alternativa, condizione per riaprire |

I verdetti si leggono in quest'ordine: prima `sconsigliata`, poi `rimuovi i blocchi`, poi `procedi`. Vale il primo che
corrisponde. `debito da ridurre` non è un vincolo aperto se il piano anti lock-in è scritto e confermato da chi
possiede il processo, con un responsabile e una scadenza; se manca, è un blocco.

**Esito:** per ogni parte, verdetto, modello raccomandato (interazione × dove gira × sourcing), alternative scartate con
il motivo e dispositivi Jidoka richiesti. Con `sconsigliata` il modello raccomandato è "nessuno".

---

## Step 10 — Roadmap

Il contenuto dipende dal verdetto di ogni parte (Step 9): un piano di sblocco, una roadmap di adozione, o il motivo per cui
l'adozione è sconsigliata. Un "no" senza una di queste tre cose non è un esito valido. Con `debito da ridurre` (Step 6)
si aggiunge il piano anti lock-in.

### Piano di sblocco

Una riga per ogni blocco emerso negli Step 0-8, in ordine: prima ciò che espone dati o persone, poi il bottleneck, poi il
resto.

| Campo | Contenuto |
|---|---|
| Blocco | Cosa ferma l'adozione, e lo step da cui viene |
| Azione | La più piccola che lo toglie; se è lean, uno Sprint Kaizen |
| Chi | Chi la fa e chi la decide |
| Prova di sblocco | Il fatto misurabile che dice che il blocco non c'è più |
| Scadenza | Data della verifica: se il blocco è ancora lì, si rivaluta il verdetto |

**Esempio** (richieste IT della Guida Operativa, Sez 2.8):

| Blocco | Azione | Chi | Prova di sblocco | Scadenza |
|---|---|---|---|---|
| Il bottleneck è l'attesa dell'approvazione (Step 0) | Delegare al Tier 1 le approvazioni sotto soglia | IT Service Manager | Ticket che passano dal manager dall'80% al 20% | Fine del terzo sprint |
| Nessuno stop-the-line (Step 3) | Dichiarare chi può fermare la lavorazione e quando | IT Service Manager | Almeno un fermo reale, gestito e registrato | Fine del terzo sprint |
| Costi e maturità `non valutato` (Step 4-5) | Raccogliere i dati mancanti | Chi conduce l'assessment | Esiti compilati, con la fonte | Prima del pilota |

### Piano anti lock-in

Si interviene prima sui fattori che pesano nello scenario peggiore dello Step 6. Le azioni restano proporzionate: uno
strato di astrazione costoso per un'uscita improbabile è Overprocessing.

| Fattore | Azione tipica | Prova che funziona |
|---|---|---|
| Portabilità dei dati | Esportazione periodica in formati aperti | Un ripristino riuscito fuori dal fornitore |
| Portabilità della logica | Prompt, regole e flussi in file propri, con versioni | Gli stessi file usati su un secondo modello |
| Funzioni proprietarie | Uno strato fra processo e modello, o un'alternativa già scelta | Una prova con l'alternativa, giudicata da chi usa l'output |
| Costo di uscita | Prova di uscita su un caso reale, a tempo limitato | Ore e denaro misurati, non stimati |
| Controllo dei cambiamenti | Versione del modello fissata e casi di prova propri | Casi di prova eseguiti prima di ogni cambio |
| Sovranità | Clausole su dati, residenza e uscita, o ambiente dedicato | Condizioni scritte e verificate |

Per ogni azione si scrivono anche chi la fa, la scadenza e la **soglia di uscita**: il fatto che fa partire il cambio
(per esempio un prezzo oltre un limite o il ritiro di una funzione). A piano chiuso si ripete la decisione dello Step 6:
il debito diventa positivo, o si esce.

### Adozione sconsigliata

| Motivo | Segnale | Alternativa da proporre |
|---|---|---|
| Manca il bisogno | Nessun problema misurabile senza nominare l'AI | Nessun intervento, o torna a VALUE |
| Si risponde a un sintomo | L'AI serve solo un bisogno indiretto, per esempio le richieste sullo stato di un ticket | Togliere la causa, di solito l'attesa |
| Basta meno | Una regola, un modulo o l'eliminazione del passo danno lo stesso risultato | Quella soluzione, con la sua metrica |
| Il bottleneck resta umano per scelta | La decisione deve restare a una persona (responsabilità, legge, fiducia) | Ridurre e raggruppare le decisioni, non automatizzarle |
| Il costo non rientra | Costo totale, umano compreso, sopra il ritorno anche con il modello più semplice | Cambiare processo |
| Il rischio non è accettabile | Errore grave e irreversibile che la persona non può intercettare nemmeno in A0, o uso vietato da leggi o contratti | Processo umano con controlli migliori |
| Lo spreco si sposta | Bilancio lean `peggiora` anche dopo aver ridisegnato l'uso dell'AI | Togliere la causa del bisogno indiretto; lasciare alle persone il lavoro che le fa crescere |
| I blocchi non si tolgono | Servirebbe più tempo o denaro di quanto vale il ritorno | Rivalutare a una data o a una condizione scritta |

Si scrivono sempre tre cose: il motivo con la sua fonte, l'alternativa consigliata e **cosa dovrebbe cambiare** per
riaprire la valutazione.

### Roadmap di adozione

La roadmap è una scala di gradini, ognuno con un'iniziativa piccola, una metrica e una condizione per salire.

| Gradino | Iniziativa | Metrica principale | Condizione per salire |
|---|---|---|---|
| 0 | Semplificazione pre-AI (Sprint Kaizen), se lo Step 0 non è passato | DLI, Flow Ratio | Step 0 passato |
| 1 | Pilota sul modello raccomandato, su 1-2 casi d'uso (da A0 se l'impatto è alto, regola 7) | Metrica dello Step 7 | Soglia di successo raggiunta per due sprint e bilancio lean misurato che migliora |
| 2 | Estensione al processo intero, con i dispositivi Jidoka | Metrica dello Step 7 netta dei bisogni indiretti | Anomalie sotto soglia, persone formate |
| 3 | Gradino di autonomia successivo, se rischio e maturità lo ammettono | Metrica dello Step 7 e tasso di intervento umano | Nuova valutazione degli Step 3-4 |

Ogni gradino è un ciclo di Sprint Kaizen con il Lean Test (DLF Sez 3.6): l'iniziativa deve risalire a un principio e a
un valore, altrimenti è teatro.

**Roadmap suggerita da una skill o da un agente.** La roadmap può essere proposta da una skill (per esempio il Lean
Advisor) o da un agente, a partire dal Report qui sotto. La proposta resta una bozza: la decidono il practitioner e chi
possiede il processo. Per questo il Report ha una forma fissa, leggibile anche da uno strumento di mappatura dei
processi che usi l'AI readiness come lente sopra la mappa.

---

## Linguaggio dell'assessment e dei risultati

Domande, esiti, report, piani e indicazioni operative seguono regole ispirate allo standard aeronautico ASD-STE100
(Simplified Technical English), adattate all'italiano. Un risultato che non si capisce crea un bisogno indiretto: la
richiesta di chiarimento.

| Regola | Come si applica |
|---|---|
| Una sola idea per frase | Massimo 20 parole nelle istruzioni, 25 nelle descrizioni |
| Forma attiva | Si scrive chi fa l'azione |
| Un termine per concetto | Sempre lo stesso; sigle e termini lean spiegati al primo uso |
| Niente parole vaghe | Un fatto, un numero o una data al posto di "ottimizzare", "a breve", "adeguato" |
| Un'azione per passo | Inizia con il verbo; condizioni e avvertenze prima dell'azione |
| Azione completa | Chi la fa, entro quando, come si verifica che è finita |
| Risultato completo | Valore, significato, prova, conseguenza, prossimo passo |
| Dato, stima o giudizio | Sempre dichiarato; se manca, `non valutato` e come ottenerlo |

**Prova di chiarezza:** chi non conosce il DLF legge il report e dice il verdetto, il motivo e la sua prossima azione. Se
non ci riesce, si riscrive il report.

---

## Report AI Readiness

Un report per processo; gli Step 9 e 10 si ripetono per ogni parte. I campi sono pensati per essere letti da una persona
e da uno strumento. Accanto a ogni esito si scrivono la motivazione e la fonte, così chi legge distingue un dato
misurato da una stima. Ogni esito può essere `non valutato`.

| Campo | Contenuto |
|---|---|
| Processo | Nome, unità di flusso, confini, data della valutazione |
| Step 0 — Legge Zero | AI oggi: `assente` / `già nel processo` / `parte del prodotto` · `passa` / `non passa` e azione lean richiesta |
| Step 1 — Idoneità | Bassa · media · alta, con il passo a leva massima; se cambiata: livello della regola, chi ha deciso, motivo |
| Step 2 — Dati | Qualità 0-3 · vincolo `nessuno` / `contrattuale` / `perimetro` |
| Step 3 — Autonomia ammessa | A0-A3 e dispositivi Jidoka richiesti |
| Step 4 — Maturità | 0-3 e gap principali |
| Step 5 — Costo totale | Economico (fascia, 12 mesi) · umano (basso, medio, alto) |
| Step 6 — Lock-in | Basso · medio · alto, scelta sui due assi · rischio e scenario peggiore · `non rilevante` / `debito positivo` / `debito da ridurre` / `debito non accettabile`, con data di revisione e soglia di uscita; se cambiato: livello della regola, chi ha deciso, motivo |
| Step 7 — Ritorno | Basso · medio · alto, metrica principale, baseline, soglia · bilancio lean `migliora` / `neutro` / `peggiora`, bisogni indiretti creati e tolti, Unused Talent oggi e dopo |
| Step 8 — Impatto | Basso · medio · alto, azioni per le persone |
| Step 9 — Verdetto e modello | Per ogni parte: `procedi` / `rimuovi i blocchi` / `sconsigliata` · interazione × dove gira × sourcing, alternative scartate |
| Step 10 — Roadmap | Per ogni parte: piano di sblocco, gradini di adozione, o motivo, alternativa e condizione per riaprire · piano anti lock-in, se richiesto |

---

## Perché ancora nessun indice composito

Il DLI è un indice composito perché le sue dimensioni sono state messe alla prova sul campo. Qui non ancora: un numero
unico darebbe una precisione falsa e nasconderebbe proprio i vincoli (dati, rischio, persone) che devono decidere.
Nella v0.1 l'esito è il profilo e la decisione dello Step 9. Un indice potrà arrivare dopo le prime applicazioni, se
serve davvero a confrontare processi.

---

## Anti-pattern

| Anti-pattern | Segnale | Contromisura |
|---|---|---|
| **AI washing** | Il valore è poter dire "abbiamo l'AI" | Step 0 e metrica principale dello Step 7 |
| **Prima l'agente** | Si sceglie l'agente e si cerca il processo | Regola 2 dello Step 9: autonomia ≤ rischio e maturità |
| **Lock-in silenzioso** | Nessuno ha deciso il fornitore, è successo | Step 6 scritto come decisione sul debito |
| **Debito dimenticato** | Il lock-in è stato accettato, ma nessuno guarda più soglia e data di revisione | Responsabile e revisione nel report; senza, il debito non è positivo |
| **Persone a guardia dell'AI** | Chi ha più esperienza passa le giornate a correggere bozze | Bilancio lean (Step 7), con Unused Talent valutato da solo |
| **ROI di sole ore** | Le ore risparmiate si contano senza sottrarre validazione ed eccezioni | Ritorno netto dei bisogni indiretti |
| **Costo umano invisibile** | Il business case ignora fatica, fiducia e competenze | Step 5 costo umano e Step 8 impatto |
| **Automatizzare il sintomo** | L'AI risponde a un bisogno indiretto (per esempio un chatbot per "a che punto è il mio ticket?") | Togliere la causa dell'attesa: il bisogno indiretto sparisce (DLF Sez 8) |
| **Fuori dal bottleneck** | L'AI accelera un passo che non governa il throughput | Step 0 e leva massima dello Step 1 |

---

## Domande aperte per la v0.2

- Le scale 0-3 sono le giuste? Vanno provate su almeno tre processi di track diversi.
- Serve un indice composito, o basta il profilo con le regole dello Step 9?
- Il costo umano va misurato con le persone (un breve questionario) o stimato dal practitioner?
- Il bilancio lean deve bloccare anche quando un solo muda sale di poco, o serve una tolleranza?
- Le regole dello Step 9 vanno tradotte in una tabella di decisione completa?
- Come si inserisce il percorso nella Guida Operativa (Sez 6.4)? Nel Lean Advisor è già un percorso del track AI Adoption.
