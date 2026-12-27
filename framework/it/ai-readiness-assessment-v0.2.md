---
asset: ai-readiness-assessment
version: 0.2
compatible-with: DLF v2.5 · Guida Operativa v1.5
author: Alessio Setaro
license: CC BY-NC-ND 4.0
---

# AI Readiness Assessment (v0.2)

Asset operativo del track **AI Adoption** del DLF. Serve a rispondere a due domande su **un processo**:

1. **Quanto è pronto per l'AI?** Non in astratto, ma oggi, in questa organizzazione, con questi dati e queste persone.
2. **Qual è il modello di applicazione dell'AI più adatto?** Conversazionale, AI in un passo del flusso, agentico;
   modello di frontiera o locale; fornitore esterno o soluzione costruita in casa. E con quale roadmap ci si arriva.

> **Versione 0.2.** Il percorso e le scale sono una prima proposta, da provare sul campo prima di diventare
> stabili. Non c'è un indice AI: la v0.2 produce un **profilo** per dimensione, una decisione motivata e il
> contributo dell'AI al DLI (vedi "Nessun indice AI: il contributo al DLI").

**Posizione nel framework.** L'asset estende il track AI Adoption (DLF v2.5 Sez 12.4, Guida Operativa v1.5 Sez 6.4)
e ne applica la regola "process before model". Si mette fra il "processo pulito" (Legge Zero, Assessment DLI, Sprint
Kaizen) e la scelta di "quale AI metterci". Non sostituisce nessun asset esistente e non cambia valori, pillar, muda né
la formula del DLI.

**Cosa non è.** Non è una valutazione della maturità AI di un'intera azienda (quella entra solo come uno dei limiti,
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
| **0. Legge Zero** | Perché serve l'AI: accelerare un processo o aprire un'opportunità? Il processo è stato semplificato? | Scopo e cancello: se non passa, prima uno Sprint Kaizen |
| **1. Processo** | Volume, ripetitività, variabilità, eccezioni, costo dell'errore | Profilo dei cinque fattori e idoneità, per famiglia di casi |
| **2. Dati** | Struttura, qualità, disponibilità, classificazione, dati personali | Vincoli sul tipo di modello e su dove gira |
| **3. Rischio e autonomia** | Quanto è critico l'output? Che ruolo ha la persona? Come viene chiamata? | Autonomia ammessa, ruoli della persona, andon |
| **4. Maturità AI dell'organizzazione** | Competenze, governance, strumenti, esperienza | Quanto in alto si può andare oggi |
| **5. Costo totale** | Quanto costa, in denaro e in persone, costruirlo e tenerlo in vita? | Costo economico e costo umano stimati |
| **6. Lock-in e sourcing** | AI esterna o modello locale? Fornitore o costruzione in casa? Quanto dipendiamo da un fornitore o da pochi esperti? | Lock-in esterno e interno, rischio e decisione sul debito |
| **7. Ritorno di valore** | Cosa produce di misurabile, anche non economico? Toglie spreco o lo sposta? | Ritorno atteso con baseline e metrica, bilancio lean, contributo al DLI |
| **8. Impatto del cambiamento** | Chi cambia lavoro, come, con quale fatica? | Livello di impatto e piano per le persone |
| **9. Modello di applicazione** | Incrocio degli Step 1-8 | Verdetto e modello per ogni parte del processo, alternative scartate con motivo |
| **10. Roadmap** | Cosa blocca l'adozione, come si toglie, da dove si parte | Piano di sblocco, piano anti lock-in, piano di rientro e gradini, oppure perché l'adozione è sconsigliata |

Ogni step ha il suo esito: un cancello (Step 0), un livello 0-3, un livello di autonomia A0-A3 oppure
basso/medio/alto. Ogni esito porta una motivazione di una riga e la sua fonte: dato misurato, documento, intervista o
stima. Le scale servono a ragionare, non a sommare.

**È un percorso di ragionamento, non un albero delle decisioni.** Nessuna combinazione di livelli produce da sola il
verdetto. Le regole hanno tre pesi diversi:

| Tipo | Quali | Come si usa |
|---|---|---|
| **Vincolo** | Leggi, contratti, diritti delle persone | Non si deroga |
| **Protezione** | Autonomia e andon, dati, lock-in non accettabile, partenza da A0 con impatto alto | Si supera solo con la deroga massima (Step 9) |
| **Indicazione** | Tutto il resto: idoneità, livello di lock-in, ritorno, bilancio lean, ordine di lettura, soglie, 80-20 | Punto di partenza. La persona può scegliere altro e scrive il motivo |

**Ogni step ha la sua sfumatura.** Prima di chiudere uno step chiedi: "Cosa sappiamo di questo caso che la scala non
dice?". La risposta va nel Report accanto all'esito, e lo Step 9 la legge insieme ai livelli.

**Decide la persona.** Per l'idoneità del processo (Step 1) e il lock-in (Step 6) la regola propone un livello a partire
dal fattore peggiore. Chi conduce l'assessment può cambiarlo, in più o in meno, scrivendo il motivo. Il report riporta
il livello della regola, quello scelto, chi ha deciso e perché. Una skill o un agente può proporre la modifica, non
deciderla. Per gli altri livelli non si cambia il valore: si scrive la sfumatura, che può cambiare il verdetto.

**Un livello non viaggia mai da solo.** Una scala 0-3 può nascondere i dettagli. Accanto a ogni livello si scrivono
sempre il fattore che lo limita, la prova e i valori di tutti i fattori.

**Se manca un dato, si scrive `non valutato`.** Non si riempie il vuoto con una stima ottimista. Poi si guarda che cosa
protegge quel dato:

- **Persone, dati, leggi, contratti, autonomia dell'AI o chi la ferma:** il dato si raccoglie prima del pilota.
- **Tutto il resto, per esempio costo o ritorno:** diventa un'ipotesi con una fascia (Step 7). Si può partire con un
  **MVP** (Minimum Viable Product, la prima versione minima utilizzabile): pochi casi reali, un limite di spesa e di
  tempo, e quell'ipotesi verificata per prima. Alla fine dell'MVP si decide se estendere, cambiare o fermare.

---

## Step 0 — Legge Zero (cancello)

**Prima domanda: dove sta l'AI oggi?**

| Situazione | Come si legge l'assessment |
|---|---|
| `assente` | Si valuta se introdurla. Valgono tutte le domande qui sotto |
| `già nel processo` | Si valuta se tenerla com'è, correggerla, ridurla o estenderla. Il cancello vale per l'estensione; gli Step 2-8 si applicano a ciò che è già in uso |
| `parte del prodotto` | L'AI è ciò che il cliente riceve, non un modo per produrlo. Per quella parte le domande su bottleneck e "problema senza AI" non si applicano; valgono gli Step 2-8. Il processo intorno si valuta a parte |

**Seconda domanda: perché serve l'AI?**

| Scopo | Domanda guida | Come cambia il percorso |
|---|---|---|
| `accelerare` | Quale processo esistente deve diventare più veloce, produttivo o profittevole? | Valgono tutte le domande qui sotto |
| `aprire un'opportunità` | Cosa vorremmo fare e oggi non possiamo fare, per capacità, scala o costo? | La domanda sul bottleneck diventa: "Quale limite ci impedisce di farlo, e l'AI lo toglie?". La domanda sulla mappa vale per il processo nuovo: si disegna semplice da subito |

Prima semplifica, poi digitalizza, poi automatizza. L'AI su un processo rotto produce risultati sporchi più in fretta
e somiglia a un successo (DLF Sez 12.4).

| Domanda | Se la risposta è no |
|---|---|
| Il processo è stato mappato e i muda gravi sono stati aggrediti? | Assessment DLI e Sprint Kaizen prima di tutto |
| Il bottleneck del processo è un'attività cognitiva e ripetibile? | L'AI non muove il throughput: si interviene sul vero bottleneck |
| Il bisogno diretto è chiaro (tempo, qualità decisionale, carico cognitivo, nuova capacità)? | Torna a VALUE: senza bisogno chiaro è AI washing |
| Il problema resterebbe anche senza AI, cioè c'è un problema prima della tecnologia? | Forse l'AI è una soluzione in cerca di un problema: cerca il problema prima di continuare |

**Un "no" apre una domanda, non chiude il percorso.** Proponi subito l'azione lean, poi completa il profilo (Step 1-10). Chiedi quanto pesa in questo caso e se riguarda tutto il processo o
una sola famiglia di casi. Una parte può passare e un'altra no.

**Esito:** la situazione di partenza, lo scopo, e `passa` oppure `non passa` (con l'azione lean da fare prima). Un
processo che non passa può comunque ottenere una roadmap (Step 10), il cui primo gradino non è AI. Se non si
può aspettare, si valuta l'adozione in debito (Step 9).

---

## Step 1 — Idoneità del processo

**Dividi prima i casi in famiglie.** Una media sul processo intero nasconde le differenze. Esempio: l'80% delle
richieste è standard e il 20% è unico. Valutate insieme danno un livello intermedio che non descrive nessuna delle due.
Crea da 2 a 4 famiglie. Dividi dove cambia la regola, il rischio o chi decide. Per ogni famiglia scrivi la quota di casi e
valuta i cinque fattori.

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

**Il livello è solo un filtro iniziale.** Il risultato è il profilo completo dei cinque fattori. Due processi "medi"
possono richiedere azioni opposte:

| Famiglia | Volume | Ripetitività | Input | Eccezioni | Errore | Idoneità | Fattore che limita |
|---|---|---|---|---|---|---|---|
| A | 1 | 3 | 3 | 3 | 3 | Media | Volume: il ritorno può non coprire il costo |
| B | 3 | 3 | 1 | 2 | 1 | Media | Input ed errore: servono standard e validazione |

Per ogni fattore a 0 o 1 scrivi la prova e l'azione che lo alza. Se lo scopo è `aprire un'opportunità`, i valori sono
stime sul processo che si vuole creare: dichiaralo.

Il livello si può cambiare motivandolo ("Decide la persona"). Il costo dell'errore torna nello Step 3, dove limita
l'autonomia.

**Esito:** per ogni famiglia di casi, quota, profilo dei cinque fattori, idoneità (bassa, media, alta) e fattore che
limita. Poi il passo del flusso in cui l'AI avrebbe più leva. La leva
massima è sul bottleneck cognitivo ripetibile o sul limite che oggi blocca un'opportunità (Guida Operativa Sez 6.4).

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
| Riservati, comprese le coordinate bancarie | Lo decide l'organizzazione, `contrattuale` o `perimetro`; finché non decide, `perimetro` |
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

### Mappa dei rischi

La mappa mostra a colpo d'occhio dove serve più protezione. Metti nella griglia ogni famiglia di casi (Step 1) e ogni
evento che può fermare il processo.

| Probabilità | Impatto basso | Impatto medio | Impatto alto |
|---|---|---|---|
| **Alta** | Osserva | Riduci | Agisci subito |
| **Media** | Accetta | Osserva | Riduci |
| **Bassa** | Accetta | Accetta | Prepara un piano |

Eventi da considerare sempre:

- l'AI sbaglia e nessuno se ne accorge;
- una persona cruciale lascia il team e il suo carico va gestito;
- un fornitore chiude, cambia prezzo o ritira una funzione;
- un concorrente cambia le attese dei clienti;
- i volumi crescono più della capacità;
- cambia una regola o una legge.

Per ogni voce in "Riduci", "Agisci subito" o "Prepara un piano" scrivi l'azione, chi la fa e la data. Se la probabilità non è nota, usa la riga "Media",
scrivi `non valutato` e chi può dirlo. Se un evento non riguarda il processo, scrivi `non pertinente`. Per il lock-in usa
gli scenari e la scala dello Step 6.

### La persona nel giro (human in the loop)

Human in the loop vuol dire che una persona ha un ruolo attivo nel lavoro dell'AI. Non è solo controllo delle anomalie.
I ruoli sono cinque:

| Ruolo | Cosa fa la persona |
|---|---|
| **Indirizza** | Definisce obiettivo, confini, regole ed esempi |
| **Decide** | Prende le decisioni che richiedono responsabilità, contesto o etica |
| **Valida** | Controlla l'output prima dell'uso, tutto o a campione |
| **Interviene** | Risponde quando l'AI o il monitoraggio segnala un problema (andon) |
| **Migliora** | Corregge la causa e aggiorna regole, esempi e standard |

Per ogni uso dell'AI scrivi chi copre ciascun ruolo. Un ruolo può essere non necessario: scrivi il motivo.

### L'andon applicato all'AI

L'andon è il segnale con cui un lavoratore chiama aiuto e, se serve, ferma la linea (DLF Sez 9.1). Con l'AI regola il
ruolo **Interviene**: l'AI segnala, si ferma e chiama. La persona decide e corregge la causa.

| Autonomia | Chi attiva l'andon | Cosa fa la persona |
|---|---|---|
| **A0 e A1** | La persona, quando la proposta o la bozza è sbagliata | Decide o valida ogni output e segnala l'errore ricorrente |
| **A2** | L'AI o il monitoraggio, su soglia o dubbio; la persona, sempre | Risponde alla chiamata e controlla a campione |
| **A3** | Il monitoraggio, in automatico; la persona, sempre | Risponde agli stop e rivede soglie e confini |

Dichiara cinque elementi:

1. **Segnale:** cosa attiva l'andon.
2. **Stop:** cosa si ferma e cosa può continuare.
3. **Chi risponde:** una persona con nome, competenza e potere di fermare l'AI.
4. **Tempo di risposta:** entro quando. Se nessuno risponde, l'attività segnalata resta ferma.
5. **Apprendimento:** quale causa radice si cerca quando la chiamata si ripete.

**Regola:** se manca uno dei cinque elementi, l'autonomia massima è A1.

**Attenzione.** Troppe chiamate stancano la persona, che approva senza leggere. Zero chiamate possono indicare soglie
sbagliate: mantieni il controllo a campione. L'AI può sbagliare senza avere dubbi: il segnale non può dipendere solo da
lei.

**Esito:** mappa dei rischi, livello massimo di autonomia ammesso dal rischio, ruoli della persona, i cinque elementi dell'andon e gli
altri dispositivi Jidoka richiesti (monitoraggio dell'output, soglie, validazione umana).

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
| Riqualificazione | Formazione, affiancamento e ore delle persone interne che cambiano ruolo (Step 8) |
| Uscita | Quanto costerebbe cambiare soluzione (si collega allo Step 6) |

**Prova di sostenibilità.** Chiediti: "Il costo regge se le persone usano l'AI dove serve davvero?". Se il conto torna
solo limitando l'uso, e le persone tornano a fare a mano i compiti ripetitivi per consumare meno token, l'adozione è
sbagliata e il costo non è sostenibile. È un blocco. Prima di limitare l'uso, scegli un modello più piccolo, una regola
fissa o meno passaggi.

**Costo umano**, valutato con le persone che fanno il lavoro:

| Voce | Domanda |
|---|---|
| Apprendimento | Quanto tempo e fatica servono per lavorare bene con la nuova soluzione? |
| Carico cognitivo | Il controllo dell'output sostituisce lavoro o si aggiunge? |
| Fiducia | Le persone si fideranno dell'output, o lo rifaranno da capo per sicurezza? |
| Competenze | Quali competenze si perdono se l'AI fa il lavoro (rischio di de-skilling)? |
| Senso del lavoro | Il ruolo resta riconoscibile e con un valore che la persona sente suo? |

**Esito:** costo economico stimato (con fascia di incertezza), prova di sostenibilità superata o no, e costo umano con la motivazione: basso se nessun fattore
peggiora, medio se almeno uno peggiora ma un'azione con una data lo recupera, alto se almeno uno peggiora e non c'è un'azione che lo recupera.
Un costo umano alto non è un veto, ma entra nello Step 8 e nella roadmap.

---

## Step 6 — Lock-in e sourcing

Due assi indipendenti, da decidere in modo esplicito e non per inerzia:

| Asse | Opzioni |
|---|---|
| **Dove gira il modello** | Modello di frontiera via servizio esterno · modello aperto in un ambiente dell'organizzazione · modello locale sul dispositivo o sul server · ibrido (locale per i dati vincolati, frontiera per il resto) |
| **Chi costruisce la soluzione** | Prodotto di un fornitore, configurato (buy) · piattaforma di un fornitore con flussi propri (assemble) · soluzione costruita in casa (make) |

Il lock-in può essere **esterno** (da un fornitore o da un modello) o **interno** (da pochi esperti). Si valutano
separati: un livello unico nasconderebbe uno dei due.

**Fattori di lock-in esterno** (0 = nessuno, 3 = forte):

| Fattore | Domanda |
|---|---|
| Portabilità dei dati | Dati, configurazioni e storico escono in formati aperti? |
| Portabilità della logica | Prompt, flussi e regole stanno fuori dal modello e dallo strumento, e sono riusabili altrove? |
| Portabilità della memoria | Contesto, esempi e conoscenza accumulata stanno fuori dal modello e dallo strumento, in formati aperti? |
| Dipendenza da funzioni proprietarie | La soluzione usa funzioni che esistono solo da quel fornitore? |
| Costo di uscita | Quanto costa, in tempo e denaro, cambiare modello o fornitore? |
| Controllo dei cambiamenti | Chi decide quando il modello cambia versione e comportamento? |
| Sovranità | Giurisdizione, residenza dei dati, continuità del fornitore |

**Fattori di lock-in interno** (0 = nessuno, 3 = forte):

| Fattore | Domanda |
|---|---|
| Conoscenza concentrata | Quante persone sanno fare o controllare il lavoro? Se è una sola, il valore è 3 |
| Metodo non standard | L'esperto lavora in un modo suo, che nessuno ha scritto? |
| Tempo di sostituzione | Quanto tempo serve perché un'altra persona sia autonoma? |

Se gli esperti non lavorano con uno standard, il turnover porta via la conoscenza. Se nello Step 2 dell'Assessment DLI il
warning Metodo è acceso, valuta sempre questi fattori.

**Come si ricava il livello**, per ciascuno dei due: alto se almeno un fattore è a 3, medio se il massimo è 2, basso se nessuno supera 1.
Se un fattore non è noto, chiedi il dato al fornitore: finché manca, il livello è almeno medio e la decisione è `debito da ridurre`.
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
| Turnover | Cosa succede se la persona più esperta lascia il team? Quanto lavoro si ferma, e per quanto? |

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

**Esito:** livello di lock-in esterno e interno (basso, medio, alto), scelta motivata sui due assi, decisione sul debito
per ciascuno dei due e, se il livello è medio o alto, rischio (basso, medio, alto) con lo scenario peggiore.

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
| Economico | Costo per unità di flusso, costi evitati, margine del processo |
| Nuova capacità | Cose che prima non si potevano fare: servizi nuovi, casi in più gestiti con la stessa squadra |

**Regole:**

- **Baseline prima, misura dopo.** Si misura la metrica scelta prima dell'intervento e a ogni Sprint Kaizen.
- **Netto dei bisogni indiretti.** Il tempo risparmiato si conta al netto della validazione e delle eccezioni.
- **Confronto con il costo totale.** Il ritorno si legge contro il costo dello Step 5, umano compreso. Il ritorno
  economico (ROI) si calcola quando ha senso, ma non è l'unico criterio.
- **Costi ottimizzati in modo etico.** Il tempo liberato serve a riqualificare le persone (reskill), non a eliminarle.
  Non è un freno all'adozione: è una parte del piano (Step 8).
- **Costo di restare fermi.** Se i concorrenti si muovono, si stima anche quanto costa non adottare, con la fonte.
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
- Le persone fanno a mano compiti ripetitivi per risparmiare token? È talento sprecato e segnala un costo non
  sostenibile (Step 5).

Se l'AI è già in uso, il confronto è fra prima dell'AI e oggi. Se il dato di prima manca, si parte da oggi e si scrive.

| Bilancio lean | Quando |
|---|---|
| `migliora` | I bisogni indiretti calano nell'insieme, nessun muda peggiora e il tempo liberato ha una destinazione |
| `neutro` | Nessun peggioramento, ma manca almeno una delle altre condizioni |
| `peggiora` | I bisogni indiretti aumentano nell'insieme, o almeno un muda sale, Unused Talent compreso |

### Contributo dell'AI al DLI

Un contributo negativo al DLI non cambia da solo il bilancio lean. Scrivilo fra gli argomenti contrari al verdetto e
misuralo nel pilota.

L'AI non ha un indice suo. Il suo effetto si legge nel DLI del processo, con la formula invariata:

**Contributo AI = DLI dopo l'adozione − DLI prima dell'adozione**

| Dimensione del DLI | Come l'AI può migliorarla | Come l'AI può peggiorarla |
|---|---|---|
| **Waste Score** | Toglie attese, errori e lavoro ripetitivo | Aggiunge bozze, controlli e talento sprecato |
| **Flow Ratio** | Riduce le attese | Crea coda davanti a chi valida |
| **Complexity Score** | Elimina tool e passaggi di mano | Aggiunge tool, approvazioni e dipendenze esterne |
| **Value Alignment** | Sposta le persone su attività a valore | Aggiunge attività di supervisione |

Calcola prima e dopo con gli stessi confini di processo. Scrivi il contributo per dimensione: il totale può nascondere un
peggioramento. Se nello stesso periodo ci sono stati altri interventi, dichiarali: il contributo è una stima. Prima del
pilota è una previsione, dopo è una misura.

**Leggi sempre i componenti, non solo il totale.** Più il DLI sale, più ogni punto costa: vicino alla perfezione la curva
diventa asintotica. Anche un miglioramento grande può muovere poco l'indice. Il Flow Ratio può perfino scendere: se l'AI
toglie lavoro oltre all'attesa, cala anche il tempo a valore. Per questo scrivi accanto al contributo le quattro
dimensioni e la metrica principale, per esempio il throughput time.

Se il processo è nuovo, non c'è un "prima": il primo DLI fa da baseline.

### What-if: confronta gli scenari

Prima di scegliere, confronta almeno tre scenari: oggi, soluzione senza AI, soluzione con AI. Un solo criterio inganna:
l'AI può rendere poco sul tempo e molto sul costo, o il contrario. Per ogni scenario scrivi:

| Criterio | Domanda |
|---|---|
| Tempo | Quanto cambia il throughput time? |
| Collo di bottiglia | Il lavoro che arriva al bottleneck cala, resta uguale o cresce? |
| Costo netto | Quanto si risparmia dopo token, validazione, manutenzione, uscita e riqualificazione? |
| Capacità | Quali casi nuovi si possono gestire? Chi li chiude? |
| Soddisfazione | Cosa dice il cliente dopo la chiusura? Quanti casi si riaprono? |
| Punto di pareggio | Quanti errori o passaggi in più azzerano il risparmio? |

**Il what-if serve a ragionare, non a decidere al posto tuo.** Non è un albero delle decisioni. Un numero incerto non
blocca l'analisi: si scrive come ipotesi e si guarda quanto pesa. Per ogni numero che conta, scrivi:

| Campo | Contenuto |
|---|---|
| Natura | Lordo, netto o non noto · misura, stima o ipotesi |
| Fascia | Valore prudente, atteso e ottimista. Se un valore non ha una fonte, scrivi `non noto` |
| Peso | La scelta cambia tra il valore prudente e quello ottimista? |
| Verifica | Come e quando il pilota lo misura, e chi lo fa |

- **Se la scelta non cambia**, procedi: quel dato non serve subito.
- **Se la scelta cambia**, quel numero è la prima cosa da misurare nel pilota.

**Sfumature.** Dopo i numeri, rispondi in testo libero: "Cosa sappiamo di questo caso che i criteri non dicono?". Esempi:
una persona chiave stanca, un cliente delicato, un contratto in scadenza, un tentativo già fallito. Scrivi chi lo dice e
come cambia la scelta. Una sfumatura motivata può portare a una scelta diversa da quella che i numeri suggeriscono.

**Attenzione alla soddisfazione percepita.** Una risposta immediata piace anche quando non risolve. Misurala dopo la
chiusura, insieme a casi risolti al primo contatto e casi riaperti.

**Esempio: l'AI al posto del Tier 1** (richieste IT, Guida Operativa Sez 2.8). Vale per un ticket che oggi attende
l'approvazione ma è sotto soglia. È il caso migliore: AI immediata e senza errori.

| Scenario | Tempo totale | Variazione | Flow Ratio |
|---|---|---|---|
| Oggi | 40.2 ore | – | 2.9% |
| AI al posto del Tier 1 | 36.8 ore | -8% | 2.3% |
| Solo regola: niente manager sotto soglia | 22.1 ore | -45% | 4.9% |
| Regola + AI al posto del Tier 1 | 18.7 ore | -53% | 4.0% |

- **Tempo:** la leva è la regola, perché il bottleneck è l'approvazione. L'AI da sola rende poco.
- **Costo:** il lavoro interno è di 55 minuti a ticket. Un risparmio ipotetico del 20% vale 11 minuti. Un passaggio al
  Tier 2 ne vale 30. A parità di costo orario, un passaggio in più ogni 3 ticket circa azzera il risparmio.
- **Incertezza:** non sappiamo se il 20% è lordo o netto. Se è netto, vale il conto sopra. Se è lordo e i costi dell'AI ne
  assorbono metà, restano 5.5 minuti: basta un passaggio in più ogni 5-6 ticket. La scelta di partire con un pilota non
  cambia; quella di sostituire il Tier 1 sì. Il pilota misura quindi per primi il costo netto e i passaggi al Tier 2.
- **Capacità:** i casi nuovi che l'AI chiude da sola sono guadagno reale. Quelli che finiscono al Tier 2 allungano la coda.
- **Decisione:** applica prima la regola. Poi avvia il pilota sui casi nuovi e sul triage. Sostituisci il Tier 1 quando
  risparmio netto, passaggi al Tier 2 e riaperture reggono per due sprint. Cosa succede alle persone è nello Step 8.

**Esito:** ritorno atteso (alto se supera il costo anche con i valori prudenti, medio se lo supera solo con quelli attesi,
basso se non lo supera; se non è economico, lo motiva chi possiede il processo) con metrica principale, baseline e soglia di successo; bilancio lean con i
bisogni indiretti creati e tolti; punteggio di Unused Talent oggi e dopo; contributo al DLI, per dimensione; what-if con lo
scenario scelto e il punto di pareggio.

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

### Piano di reskill

"Reskill, non kill" non è uno slogan e non è un freno. È una voce della roadmap, con budget e scadenze. Il primo passo è
capire chi fa oggi il lavoro che l'AI prende:

| Chi fa il lavoro | Cosa fare | Effetto sul costo |
|---|---|---|
| **Fornitore esterno (outsourcing)** | Non serve un piano di reskill. Pianifica l'uscita: durata del contratto, preavviso, penali e passaggio della conoscenza | Risparmio di cassa, dalla fine del contratto |
| **Personale interno** | Scrivi il piano di reskill insieme alla roadmap | All'inizio è capacità liberata. Diventa denaro quando assorbe la crescita, evita assunzioni o riduce costi esterni |

**Per ogni ruolo interno che cambia, scrivi:**

| Campo | Contenuto |
|---|---|
| Ruolo di oggi | Attività che passano all'AI e numero di persone |
| Ruolo nuovo | Lavoro di maggior valore, concordato con le persone. Esempi: eccezioni, cause radice, risposta all'andon, livello superiore |
| Percorso | Competenze da acquisire, formazione, affiancamento |
| Costo e responsabile | Ore e budget, inclusi nello Step 5. Chi ne risponde |
| Scadenza | Allineata al gradino della roadmap che cambia il ruolo |
| Prova | La persona svolge il ruolo nuovo in autonomia |

**Regola:** il pilota può partire mentre il piano si completa. Il gradino che toglie il lavoro alle persone interne parte
solo quando ruolo nuovo, budget e date sono definiti.

**Esito:** livello di impatto (basso se cambia solo lo strumento, medio se cambiano i compiti ma non il ruolo, alto se cambia
il ruolo o si toglie lavoro a qualcuno, anche in outsourcing), piano di reskill o piano di uscita dal fornitore, e le azioni per le persone che entrano nella roadmap
(coinvolgimento, formazione, ruoli e responsabilità, tempi di adozione).

---

## Step 9 — Modello di applicazione

Si leggono insieme gli step precedenti: livelli, ipotesi e sfumature. Prima i **vincoli** e le **protezioni**, che escludono
opzioni. Poi le **indicazioni**, che aiutano a scegliere fra quelle rimaste. Il verdetto lo ragiona e lo decide la persona.

**Il modello di interazione:**

| Modello | Cosa fa l'AI | Autonomia tipica |
|---|---|---|
| **Conversazionale** | Assiste la persona su richiesta (domande, bozze, sintesi) | A0 |
| **AI in un passo del flusso** | Esegue un passo definito del processo (classificare, estrarre, redigere) dentro un flusso governato da regole | A1-A2 |
| **Agentico supervisionato** | Pianifica ed esegue più passi con strumenti, con una persona sulle anomalie | A2 |
| **Agentico autonomo** | Porta a termine il lavoro entro confini definiti | A3 |

**Il modello e dove gira:** frontiera esterno, aperto in ambiente dedicato, locale, ibrido (Step 2 e Step 6).

**Regole per ragionare (v0.2).** Le regole 2, 3 e 7 e il lock-in `debito non accettabile` sono protezioni. Le altre sono
indicazioni.

1. **Cancello.** Se lo Step 0 non passa, di norma nessuna AI nuova: la raccomandazione è lean. L'AI già in uso si tiene solo se
   rispetta le regole 2, 3, 6 e 8; altrimenti si corregge, si riduce o si spegne.
2. **Autonomia.** L'autonomia raccomandata non supera il minimo fra quella ammessa dal rischio (Step 3) e quella
   sostenibile dalla maturità (Step 4: 0 → A0; 1 → fino ad A1; 2 → fino ad A2; 3 → fino ad A3). Senza i cinque elementi
   dell'andon, il massimo è A1.
3. **Dati.** Qualità 0 → prima si sistemano i dati, niente pilota; qualità 1 → al massimo A1. Vincolo
   `perimetro` → modello locale o in ambiente dedicato; vincolo `contrattuale` → servizio esterno solo con garanzie
   scritte.
4. **Idoneità.** Si applica a ogni famiglia di casi. Idoneità bassa → al massimo conversazionale, finché il processo non
   si standardizza. Se lo scopo è `aprire un'opportunità`, è ammesso anche un pilota esplorativo: al massimo A1, a tempo
   limitato, con una domanda precisa a cui rispondere.
5. **Costo e ritorno.** Ritorno e costo totale (Step 5 e Step 7) si confrontano sugli stessi 12 mesi. Se il ritorno è
   economico, si confrontano le cifre; se non lo è, chi possiede il processo scrive perché vale quel costo, umano
   compreso. La prova di sostenibilità non superata è di norma un blocco. Se il ritorno non regge il confronto, si
   sceglie un modello più semplice o si cambia processo.
6. **Lock-in.** A parità di esito si preferisce l'opzione più reversibile. `debito da ridurre` → si parte solo con il
   piano anti lock-in; `debito non accettabile` → l'opzione è esclusa. Vale per il lock-in esterno e per quello interno.
7. **Impatto.** Impatto alto → il pilota parte da A0, anche se è ammesso di più, e si sale con le persone, non prima
   di loro.
8. **Bilancio lean.** `peggiora` → di norma è un blocco: si ridisegna l'uso dell'AI o si sceglie un modello più
   semplice. Diventa `sconsigliata` solo se peggiora anche dopo il ridisegno.
   `neutro` → solo pilota; si estende quando il bilancio diventa `migliora`.

**Verdetto per parte del processo.** Un verdetto unico nasconde le differenze: l'uso attuale può andare corretto,
l'estensione può essere pronta e l'autonomia completa sconsigliata. Si divide il processo in poche parti, solo dove il
verdetto cambia davvero: uso attuale ed estensione, passi diversi del flusso, prodotto e processo intorno, gradini di
autonomia. Ogni parte riceve uno di questi verdetti; se uno step dà esiti diversi, si scrivono per parte.

| Verdetto | Quando | Cosa segue |
|---|---|---|
| `procedi` | Nessun blocco aperto, ritorno che regge il costo, bilancio lean che non peggiora | Roadmap di adozione (Step 10) |
| `rimuovi i blocchi` | L'AI avrebbe senso, ma uno o più blocchi oggi la fermano e si possono togliere | Piano di sblocco, poi roadmap (Step 10) |
| `procedi in debito` | Il verdetto sarebbe `rimuovi i blocchi` (o `sconsigliata`, solo con deroga massima), ma aspettare mette a rischio il mercato o la continuità del processo e valgono tutte le condizioni qui sotto | Piano di rientro insieme alla roadmap (Step 10) |
| `sconsigliata` | Vale almeno un motivo della tabella "Adozione sconsigliata" (Step 10) | Motivo, alternativa, condizione per riaprire |

**Come si arriva al verdetto.** Parti dall'ordine `sconsigliata`, `rimuovi i blocchi`, `procedi`: serve a non saltare un
problema grave. Il primo che corrisponde è una **proposta**, non la risposta. Poi rispondi a quattro domande:

1. Quale fatto pesa di più in questo caso, e perché?
2. Quali sfumature e ipotesi possono cambiare il verdetto?
3. Qual è il migliore argomento contro il verdetto proposto?
4. Quale fatto ci farebbe cambiare idea, e quando lo sapremo?

Se due verdetti sono plausibili, scrivili entrambi con il dato che decide fra i due. Se il verdetto proposto non descrive
il tuo caso, distingui due situazioni:

- **Il blocco qui non pesa.** Chi possiede il processo cambia il verdetto e scrive fatto, motivo, rischio accettato e
  segnale di revisione. Se il nuovo verdetto è meno prudente, lo conferma un organo
  decisionale diverso da chi lo propone, per esempio la direzione o un comitato. La conferma non è una deroga. Vale solo
  per le indicazioni. Non vale per le protezioni, né per una `sconsigliata` dovuta a un rischio non accettabile.
- **Il blocco è reale, ma non puoi aspettare.** È adozione in debito: servono le condizioni e la deroga qui sotto.

`procedi in debito` può sostituire `rimuovi i blocchi`. Può sostituire `sconsigliata` solo con la deroga
massima. `debito da ridurre` non è un blocco aperto se il piano anti lock-in è scritto e confermato da chi possiede il
processo, con un responsabile e una scadenza; se manca, è un blocco.

### Adozione in debito: quando non si può aspettare

A volte un evento obbliga a muoversi prima di essere pronti. Aspettare metterebbe a rischio il mercato o la continuità del
processo. In questo caso si può partire: si accettano debito e inefficienza iniziali, perché costano meno del fermo. Non è
una scorciatoia: è una decisione scritta, con un piano di rientro.

| Evento | Esempio |
|---|---|
| Mercato | I concorrenti adottano l'AI e i clienti si spostano |
| Persone | Una persona cruciale va via e il suo carico va gestito |
| Fornitori | Un fornitore chiude o ritira il servizio |
| Volumi | Le richieste crescono più della capacità |
| Regole | Una norma nuova impone tempi o controlli che oggi non si reggono |

Se basta una soluzione senza AI, come un sostituto, un altro fornitore o una regola, scegli quella.

**Condizioni che la abilitano** (servono tutte):

1. **Evento provato.** C'è un fatto con una fonte: gare perse, dimissioni, chiusura di un fornitore. La paura di restare
   indietro non basta.
2. **Aspettare costa di più.** Il what-if qui sotto lo dimostra con i numeri.
3. **Perimetro limitato.** Si parte da poche famiglie di casi, con una via d'uscita.
4. **Debito finanziato.** Persone e budget per il rientro sono assegnati prima di partire.
5. **Decisione firmata.** Chi risponde del business firma la decisione, la data di revisione e la soglia di uscita. **Chi
   firma non è chi propone**, a nessun livello di deroga. Se propone la direzione, firma un altro organo: la proprietà,
   il consiglio di amministrazione o il comitato rischi.

**What-if: giustifica il debito.** Usa i criteri dello Step 7. In più, confronta il costo di almeno tre scenari sugli
stessi mesi:

| Scenario | Costo da stimare |
|---|---|
| **Aspettare** | Perdita recuperabile: solo la parte che l'AI può davvero evitare, non tutta la perdita |
| **Adottare in debito** | Avvio + interessi di ogni mese + costo del rientro |
| **Alternativa senza AI** | Costo della soluzione + perdita che resta |

**Indicazione:** il debito si giustifica quando costa meno di aspettare e meno dell'alternativa. Se conta anche un motivo
non economico, come la sicurezza o la continuità di un servizio essenziale, scrivilo e fallo valutare a chi firma. Ripeti il conto con un'ipotesi
prudente: metà del beneficio e un rientro più lungo del 50%. Se con questa ipotesi il debito non regge, riduci il
perimetro o rinuncia.

**Traiettoria attesa.** All'inizio il DLI può scendere: fa parte del debito. Prima di partire scrivi il DLI atteso per
ogni sprint, i suoi componenti e la soglia minima sotto cui ci si ferma.

**Chi può derogare, e a cosa.** Le deroghe hanno due livelli. Valgono tutte per un tempo definito.

| Livello | Chi decide | A cosa può derogare |
|---|---|---|
| **Deroga ordinaria** | La direzione che risponde del business; se è lei a proporre, un altro organo (condizione 5) | Cancello della Legge Zero (regola 1), tranne il bisogno chiaro · idoneità (regola 4) · ritorno, costo e prova di sostenibilità (regola 5) · `debito da ridurre`, con il piano scritto (regola 6) · bilancio lean `peggiora` (regola 8) |
| **Deroga massima** | Un organo decisionale che accetta il rischio per iscritto (per esempio consiglio di amministrazione o comitato rischi) | Anche: autonomia ammessa e andon (regola 2) · qualità dei dati e vincoli decisi dall'organizzazione (regola 3) · `debito non accettabile` (regola 6) · partenza da A0 con impatto alto (regola 7) · verdetto `sconsigliata` |

Un livello di deroga dice chi può firmare. Non sostituisce le cinque condizioni qui sopra: servono sempre.

Restano fuori da ogni deroga leggi, contratti e diritti delle persone: nessun organo interno può sospenderli.

**La deroga massima attiva un monitoraggio stringente:**

1. **Atto scritto.** Riporta rischio accettato, regole derogate, chi decide, data di fine e soglia di stop.
2. **Controllo ogni settimana.** Una persona nominata controlla prestazioni, errori e avanzamento del rientro.
3. **Stop immediato.** Una persona nominata può fermare l'AI in ogni momento. Se si supera la soglia di stop, l'AI si
   ferma prima della discussione.
4. **Rapporto all'organo decisionale.** Almeno una volta al mese. L'organo conferma, riduce o ritira la deroga.
5. **Fine automatica.** Alla data di fine la deroga scade. Per prolungarla serve un nuovo atto.

La Legge Zero non è cancellata: è rimandata, con una data. **Se la deroga la riguarda, è il primo debito da sanare.** Vale
anche quando il processo si adatta allo strumento: si può partire così, ma è debito, non un'eccezione alla regola.

**Bisogni secondari di sostegno.** All'inizio possono servire attività che di norma sono spreco: più validazione,
supporto dedicato, formazione, doppio canale. Si accettano solo se rendono sostenibile la partenza. Ognuna ha un
responsabile, un costo e una data di fine. Senza data di fine è muda.

**Esito:** per ogni parte, verdetto, modello raccomandato (interazione × dove gira × sourcing), alternative scartate con
il motivo e dispositivi Jidoka richiesti. Con `sconsigliata` il modello raccomandato è "nessuno".

---

## Step 10 — Roadmap

Il contenuto dipende dal verdetto di ogni parte (Step 9): un piano di sblocco, una roadmap di adozione, o il motivo per cui
l'adozione è sconsigliata. Un "no" senza una di queste tre cose non è un esito valido. Con `debito da ridurre` (Step 6)
si aggiunge il piano anti lock-in. Con `procedi in debito` (Step 9) si aggiunge il piano di rientro.

**Scegli con il Pareto.** Ordina blocchi, famiglie di casi o cause per effetto sul processo. Parti dalle poche voci che
generano la maggior parte dell'effetto, indicativamente l'80%. Il metodo è nell'Assessment DLI, Step 5. I blocchi che
espongono dati, persone o obblighi di legge vengono sempre prima, anche se sono rari.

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
| Maturità `non valutato` (Step 4) | Raccogliere i dati mancanti | Chi conduce l'assessment | Esito compilato, con la fonte | Prima del pilota |
| Costi `non valutato` (Step 5) | Scrivere una fascia di costo e un limite di spesa | Chi possiede il processo | Costo misurato su casi reali | Durante l'MVP |

### Piano anti lock-in

Si interviene prima sui fattori che pesano nello scenario peggiore dello Step 6. Le azioni restano proporzionate: uno
strato di astrazione costoso per un'uscita improbabile è Overprocessing.

| Fattore | Azione tipica | Prova che funziona |
|---|---|---|
| Portabilità dei dati | Esportazione periodica in formati aperti | Un ripristino riuscito fuori dal fornitore |
| Portabilità della logica | Regole (ruleset), prompt e flussi in file propri, con versioni, fuori dal modello e dallo strumento | Gli stessi file usati su un secondo modello e un secondo strumento |
| Portabilità della memoria | Contesto, esempi e conoscenza in un archivio proprio, in formati aperti e interoperabili | Un secondo strumento legge l'archivio e completa un caso di prova |
| Funzioni proprietarie | Uno strato fra processo e modello, o un'alternativa già scelta | Una prova con l'alternativa, giudicata da chi usa l'output |
| Costo di uscita | Prova di uscita su un caso reale, a tempo limitato | Ore e denaro misurati, non stimati |
| Controllo dei cambiamenti | Versione del modello fissata e casi di prova propri | Casi di prova eseguiti prima di ogni cambio |
| Sovranità | Clausole su dati, residenza e uscita, o ambiente dedicato | Condizioni scritte e verificate |
| Conoscenza concentrata | Affiancamento e almeno una seconda persona autonoma | La seconda persona gestisce un caso reale da sola |
| Metodo non standard | Standard scritto con l'esperto e provato dal team | Un collega ottiene lo stesso risultato seguendo lo standard |
| Tempo di sostituzione | Percorso di inserimento con casi reali | Tempo misurato per diventare autonomi |

Per ogni azione si scrivono anche chi la fa, la scadenza e la **soglia di uscita**: il fatto che fa partire il cambio
(per esempio un prezzo oltre un limite o il ritiro di una funzione). A piano chiuso si ripete la decisione dello Step 6:
il debito diventa positivo, o si esce.

### Piano di rientro (adozione in debito)

Una riga per ogni regola derogata e per ogni bisogno secondario di sostegno:

| Campo | Contenuto |
|---|---|
| Voce di debito | Regola derogata o attività di sostegno |
| Interesse | Quanto costa ogni mese: ore, denaro, errori, fatica delle persone |
| Azione di rientro | La più piccola che lo riduce |
| Chi | Chi la fa e chi la decide |
| Prova di chiusura | Il fatto misurabile che dice che la voce è chiusa |
| Scadenza | Data di fine |

**Regole del rientro:**

1. A ogni Sprint Kaizen, almeno un intervento riduce il debito. Se la Legge Zero è in deroga, è la prima voce del piano
   e il primo intervento agisce su quella.
2. A ogni Review si controllano interessi, scadenze e DLI rispetto alla traiettoria attesa.
3. Il perimetro non si estende finché il debito non cala.
4. Con la deroga massima il controllo è settimanale, non solo alla Review.
5. Se una scadenza salta, chi ha firmato la deroga decide entro lo sprint successivo: ridurre il perimetro, fermare o rifinanziare.
6. Il debito è chiuso quando il verdetto, rivalutato senza deroghe, è `procedi`.

### Adozione sconsigliata

| Motivo | Segnale | Alternativa da proporre |
|---|---|---|
| Manca il bisogno | Nessun problema misurabile senza nominare l'AI | Nessun intervento, o torna a VALUE |
| Si risponde a un sintomo | L'AI serve solo un bisogno indiretto, per esempio le richieste sullo stato di un ticket | Togliere la causa, di solito l'attesa |
| Basta meno | Una regola, un modulo o l'eliminazione del passo danno lo stesso risultato | Quella soluzione, con la sua metrica |
| Il bottleneck resta umano per scelta | La decisione deve restare a una persona (responsabilità, legge, fiducia) | Ridurre e raggruppare le decisioni, non automatizzarle |
| Il costo non rientra | Costo totale, umano compreso, sopra il ritorno anche con il modello più semplice. Se il suo prezzo non è noto, il costo è un blocco: `rimuovi i blocchi` | Cambiare processo |
| Il rischio non è accettabile | Errore grave e irreversibile che la persona non può intercettare nemmeno in A0, o uso vietato da leggi o contratti | Processo umano con controlli migliori |
| L'autonomia chiesta supera quella ammessa | Si chiede A2 o A3 da subito, e le regole 2 e 3 ammettono meno | La stessa parte al livello ammesso, con un verdetto suo |
| Lo spreco si sposta | Bilancio lean `peggiora` anche dopo aver ridisegnato l'uso dell'AI | Togliere la causa del bisogno indiretto; lasciare alle persone il lavoro che le fa crescere |
| I blocchi non si tolgono | Servirebbe più tempo o denaro di quanto vale il ritorno | Rivalutare a una data o a una condizione scritta |

Si scrivono sempre tre cose: il motivo con la sua fonte, l'alternativa consigliata e **cosa dovrebbe cambiare** per
riaprire la valutazione.

### Roadmap di adozione

La roadmap è una scala di gradini, ognuno con un'iniziativa piccola, una metrica e una condizione per salire.

| Gradino | Iniziativa | Metrica principale | Segnale per salire |
|---|---|---|---|
| 0 | Semplificazione pre-AI (Sprint Kaizen), se lo Step 0 non è passato | DLI, Flow Ratio | Step 0 passato |
| 1 | Pilota sul modello raccomandato, su 1-2 casi d'uso (da A0 se l'impatto è alto, regola 7) | Metrica dello Step 7 | Soglia di successo raggiunta per due sprint e bilancio lean misurato che migliora |
| 2 | Estensione al processo intero, con i dispositivi Jidoka | Metrica dello Step 7 netta dei bisogni indiretti | Anomalie sotto soglia, persone formate, piano di reskill avviato |
| 3 | Gradino di autonomia successivo, se rischio e maturità lo ammettono | Metrica dello Step 7 e tasso di intervento umano | Nuova valutazione degli Step 3-4 |

Ogni gradino è un ciclo di Sprint Kaizen con il Lean Test (DLF Sez 3.6): l'iniziativa deve risalire a un principio e a
un valore, altrimenti è teatro. Il segnale per salire è un'indicazione: chi possiede il processo può salire prima o dopo, e
scrive il motivo. Le protezioni dello Step 9 restano valide.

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
| Step 0 — Legge Zero | AI oggi: `assente` / `già nel processo` / `parte del prodotto` · scopo: `accelerare` / `aprire un'opportunità` · `passa` / `non passa` e azione lean richiesta |
| Step 1 — Idoneità | Per ogni famiglia di casi: quota, cinque fattori 0-3, fattore che limita, bassa · media · alta. Poi il passo a leva massima; se cambiata: livello della regola, chi ha deciso, motivo |
| Step 2 — Dati | Qualità 0-3 · vincolo `nessuno` / `contrattuale` / `perimetro` |
| Step 3 — Autonomia ammessa | Mappa dei rischi · A0-A3 · ruoli della persona · cinque elementi dell'andon · altri dispositivi Jidoka |
| Step 4 — Maturità | 0-3 e gap principali |
| Step 5 — Costo totale | Economico (fascia, 12 mesi) · prova di sostenibilità · umano (basso, medio, alto) |
| Step 6 — Lock-in | Esterno e interno, ciascuno basso · medio · alto, con il fattore che limita · scelta sui due assi · rischio e scenario peggiore · `non rilevante` / `debito positivo` / `debito da ridurre` / `debito non accettabile`, con data di revisione e soglia di uscita; se cambiato: livello della regola, chi ha deciso, motivo |
| Step 7 — Ritorno | Basso · medio · alto, metrica principale, baseline, soglia · bilancio lean `migliora` / `neutro` / `peggiora`, bisogni indiretti creati e tolti, Unused Talent oggi e dopo · contributo al DLI per dimensione, previsto o misurato · what-if: scenari, scelta, punto di pareggio, ipotesi da verificare e sfumature |
| Step 8 — Impatto | Basso · medio · alto, azioni per le persone · lavoro esterno: piano di uscita · lavoro interno: piano di reskill |
| Step 9 — Verdetto e modello | Per ogni parte: `procedi` / `rimuovi i blocchi` / `procedi in debito` / `sconsigliata` · interazione × dove gira × sourcing, alternative scartate · fatto che pesa di più, argomento contrario, fatto che farebbe cambiare idea · se il verdetto è diverso da quello proposto: motivo, rischio accettato, chi conferma |
| Sfumature | Per ogni step in cui servono: cosa la scala non dice, chi lo dice, come cambia la scelta |
| Step 10 — Roadmap | Per ogni parte: piano di sblocco, gradini di adozione, o motivo, alternativa e condizione per riaprire · piano anti lock-in, se richiesto · piano di rientro, se si procede in debito, con evento, what-if, traiettoria attesa del DLI, livello di deroga, chi ha proposto, chi ha firmato, data di fine e soglia di stop |

---

## Nessun indice AI: il contributo al DLI

Un numero unico di "AI readiness" darebbe una precisione falsa. Nasconderebbe proprio i limiti (dati, rischio, persone)
che devono decidere. Per questo l'esito è il profilo con la decisione dello Step 9.

Il numero che serve esiste già: è il DLI del processo. L'AI contribuisce al DLI come ogni altro intervento, in meglio o in
peggio (Step 7). Così il risultato dell'AI si confronta con quello di qualunque altra azione lean.

---

## Anti-pattern

| Anti-pattern | Segnale | Contromisura |
|---|---|---|
| **AI washing** | Il valore è poter dire "abbiamo l'AI" | Step 0 e metrica principale dello Step 7 |
| **Prima l'agente** | Si sceglie l'agente e si cerca il processo | Regola 2 dello Step 9: autonomia ≤ rischio e maturità |
| **Lock-in silenzioso** | Nessuno ha deciso il fornitore, è successo | Step 6 scritto come decisione sul debito |
| **Debito dimenticato** | Il lock-in è stato accettato, ma nessuno guarda più soglia e data di revisione | Responsabile e revisione nel report; senza, il debito non è positivo |
| **Persone a guardia dell'AI** | Chi ha più esperienza passa le giornate a correggere bozze | Bilancio lean (Step 7), con Unused Talent valutato da solo |
| **Risparmio sui token** | Le persone fanno a mano compiti ripetitivi perché l'AI costa troppo | Prova di sostenibilità (Step 5): modello più piccolo, regola fissa, meno passaggi |
| **Conoscenza in una testa sola** | Solo un esperto sa fare o controllare il lavoro | Lock-in interno (Step 6): standard e seconda persona autonoma |
| **Memoria prigioniera** | Regole e memoria vivono solo dentro lo strumento | Ruleset e memoria fuori dal modello e dallo strumento (Step 10) |
| **Chi propone si approva da solo** | La stessa persona propone e firma il debito | Chi firma non è chi propone (Step 9) |
| **Reskill a parole** | Il principio è dichiarato, ma mancano ruolo nuovo, budget e date | Piano di reskill (Step 8) nella roadmap |
| **Albero delle decisioni** | Si compilano i campi e si segue la regola senza ragionare sul caso | Sfumatura in ogni step, ipotesi nel what-if (Step 7), quattro domande sul verdetto (Step 9) |
| **Urgenza senza prova** | "Lo fanno tutti" basta per partire | Condizioni dell'adozione in debito (Step 9) |
| **Debito senza rientro** | L'adozione in debito non ha scadenze o budget | Piano di rientro (Step 10); senza, non si parte |
| **Media che nasconde** | Un solo livello per tutto il processo | Famiglie di casi e profilo dei fattori (Step 1) |
| **ROI di sole ore** | Le ore risparmiate si contano senza sottrarre validazione ed eccezioni | Ritorno netto dei bisogni indiretti |
| **Costo umano invisibile** | Il business case ignora fatica, fiducia e competenze | Step 5 costo umano e Step 8 impatto |
| **Automatizzare il sintomo** | L'AI risponde a un bisogno indiretto (per esempio un chatbot per "a che punto è il mio ticket?") | Togliere la causa dell'attesa: il bisogno indiretto sparisce (DLF Sez 8) |
| **Fuori dal bottleneck** | L'AI accelera un passo che non governa il throughput | Step 0 e leva massima dello Step 1 |

---

## Domande aperte per la prossima versione

- Le scale 0-3 sono le giuste? Vanno provate su almeno tre processi di track diversi.
- Serve una durata massima uguale per tutte le deroghe, o la decide ogni volta chi firma?
- Il costo umano va misurato con le persone (un breve questionario) o stimato dal practitioner?
- Il bilancio lean deve bloccare anche quando un solo muda sale di poco, o serve una tolleranza?
- Le quattro domande dello Step 9 bastano a far emergere le sfumature, o ne servono altre?
