# DirectGCode Cloud · Base di conoscenza tecnica

**Versione documentata: 0.3.70**

Per indicazioni su una postazione specifica, verifica la versione installata.

## Indice

- DG-01 · Finalità e destinatari
- DG-02 · Formati
- DG-03 · Requisiti
- DG-04 · Installazione e accesso
- DG-05 · Prova
- DG-06 · Utilizzo
- DG-07 · Compatibilità CNC
- DG-08 · Dati in ingresso
- DG-09 · Risultati
- DG-10 · Lavorazioni ed esempi
- DG-11 · Anteprima, simulazione e revisione
- DG-12 · Problemi frequenti
- DG-13 · Informazioni per l’assistenza
- DG-14 · FAQ

## DG-01 · Finalità e destinatari

DirectGCode Cloud è un’applicazione CAM per operatori CNC, programmatori e tecnici di officina. Permette di preparare lavorazioni di fresatura a partire da un modello CAD, rivedere il percorso utensile e generare un programma ISO (G-code) per FANUC con il postprocessor del profilo macchina. Un operatore deve verificare e approvare il programma e il setup prima dell’uso in macchina.

## DG-02 · Formati

Il formato CAD documentato per il flusso descritto è STEP, con estensioni **.step** e **.stp**. L’uscita CNC è un programma ISO (G-code) per il profilo macchina selezionato. Per verificare un altro formato, indica estensione, software di esportazione e relativa versione, se nota. Puoi usare come riferimento una geometria sintetica.

## DG-03 · Requisiti

Servono un PC Windows x64, una connessione a Internet e un account DirectGCode abilitato. Puoi creare o importare un profilo macchina. Per generare il programma usa un profilo con il postprocessor previsto per la macchina di destinazione.

## DG-04 · Installazione e accesso

1. Apri l’area personale DirectGCode dal PC Windows x64 che userai.
2. Segui le istruzioni per scaricare l’installer MSI ufficiale. Esegui l’MSI e apri DirectGCode.
3. Dopo l’abilitazione, accedi con lo stesso indirizzo email verificato sul sito e con la chiave individuale ricevuta separatamente. Usa la chiave solo nelle schermate ufficiali che la richiedono.

## DG-05 · Prova

Nella sezione Prova del sito, verifica un indirizzo email personale o aziendale che controlli e richiedi l’abilitazione. Le istruzioni di installazione arrivano via email. La prova dura **15 giorni dall’abilitazione effettiva**. Lo stato «In attesa» indica che la richiesta è registrata e attende l’abilitazione.

## DG-06 · Utilizzo

1. Seleziona il profilo della macchina di destinazione e apri il modello STEP. Controlla unità e orientamento.
2. Seleziona le facce o le geometrie da lavorare e ordina le operazioni disponibili per il profilo.
3. Verifica zero pezzo, quote, grezzo, attrezzaggio e utensili. Conferma il setup dove richiesto.
4. Genera e rivedi il percorso utensile e il programma. Esporta il programma ISO con il postprocessor del profilo.
5. Confronta il programma esportato con il setup reale. L’operatore deve verificarlo e approvarlo secondo le procedure d’officina prima dell’uso in macchina.

## DG-07 · Compatibilità CNC

- **Fresatura a 3 assi.** Il flusso documentato genera programmi ISO con il postprocessor FANUC. La compatibilità operativa dipende dal modello del controllo, dalle opzioni installate e dal collaudo sulla macchina specifica.
- **Fresatura indicizzata 3+1.** Con un profilo macchina qualificato, il programma FANUC può includere il posizionamento dell’asse A. Il pezzo viene orientato all’angolo scelto e la faccia viene lavorata con XYZ.
- **Asse A continuo.** Il flusso documentato si limita alla simulazione di percorsi cilindrici.
- **Trasferimento e rilettura.** FOCAS2 è disponibile per controlli FANUC 0i di fresatura compatibili quando la funzione è abilitata. Verifica compatibilità e setup sulla macchina. Il trasferimento richiede simulazione e conferma del programma e del setup correnti.
- **Altri controlli o macchine.** Per una verifica indica marca, modello, serie o versione del controllo, opzioni rilevanti e disposizione degli assi. Una combinazione specifica richiede un collaudo dedicato.

## DG-08 · Dati in ingresso

Oltre al modello STEP, prepara profilo macchina, unità, orientamento, zero pezzo, grezzo e attrezzaggio. Per le operazioni selezionate verifica le quote, gli utensili e i correttori pertinenti, i giri mandrino e gli avanzamenti previsti dal setup. In Setup STEP puoi vedere le coordinate nel modello del punto che diventa lo zero XYZ nel programma. Confrontalo con lo zero previsto in macchina.

## DG-09 · Risultati

Puoi rivedere il modello e i percorsi utensile disponibili, consultare il programma generato ed esportarlo in formato ISO (G-code) con il postprocessor FANUC del profilo. Confronta il programma esportato con la sequenza di lavorazioni selezionate e con il setup reale.

## DG-10 · Lavorazioni ed esempi

Il flusso STEP documentato comprende casi di spianatura, lavorazione di tasche, aperture centrali e forature. La sgrossatura 2,5D può usare percorsi trocoidali su tasche e asole compatibili con la geometria e l’utensile. Il flusso STEP supporta il riconoscimento di fondi tasca con fori sotto il piano. Nella revisione STEP della 0.3.70 puoi selezionare le pareti da finire, impostare separatamente il sovrametallo di sgrossatura e quello di finitura e confermare la correzione raggio dove disponibile. Verifica le operazioni disponibili sul modello e sul profilo prima di generare il programma.

Questi casi sintetici illustrano le operazioni verificabili.

- **Piastra di fissaggio.** Rivedi il percorso sul fondo piano di una tasca e la sequenza di quattro fori passanti.
- **Flangia.** Rivedi il percorso per l’apertura centrale e la serie circolare di fori passanti.
- **Supporto a due livelli.** Rivedi la spianatura superiore e due fori. Un’asola presente nel modello va verificata come lavorazione separata.

## DG-11 · Anteprima, simulazione e revisione

Confronta l’anteprima del percorso con il modello, lo zero pezzo e l’ordine delle operazioni. In simulazione controlla ingressi, ritrazioni, movimenti rapidi e possibili interferenze nel setup rappresentato. Per una lavorazione 3+1, controlla anche orientamento, rotazione e corse sul profilo qualificato. Nelle tasche STEP, la revisione indica il margine di uscita dello svuotamento sui bordi con sbocco verificato e segnala quando il percorso rimane all’interno della tasca. Per le lavorazioni con correzione raggio, controlla il correttore D del profilo macchina. Un’anteprima mostra il percorso nel setup rappresentato. La verifica sulla macchina e l’approvazione del programma restano responsabilità dell’operatore.

In Banco CNC la conferma della simulazione riguarda il programma e il setup correnti. Se cambia uno dei due, rivedi e conferma di nuovo prima di un eventuale trasferimento. Prima dell’uso in macchina, l’operatore deve verificare e approvare programma, utensili, correttori, quote, zero e attrezzaggio secondo le procedure d’officina.

## DG-12 · Problemi frequenti

| Sintomo | Primo controllo |
| --- | --- |
| Il codice di verifica email manca o è scaduto. | Controlla la posta indesiderata. Se il codice è scaduto, richiedine uno nuovo. |
| L’accesso all’app non riesce. | Controlla email verificata, chiave corrente e connessione. Se la sessione è scaduta, accedi di nuovo. Per una chiave mancante o un accesso sospeso, contatta l’assistenza. |
| Lo STEP appare orientato male o con quote inattese. | Controlla unità, orientamento e riferimenti del modello e confrontali con il setup. |
| Un’operazione manca oppure il programma non viene generato. | Leggi il messaggio. Controlla operazione selezionata, geometria, profilo, utensile e dati di setup richiesti. |
| L’anteprima o la conferma non corrisponde più al lavoro. | Controlla versione del programma e setup. Se sono cambiati, ripeti la revisione e la conferma prima del trasferimento. |

## DG-13 · Informazioni per l’assistenza

Indica versione di DirectGCode, fase in cui compare il problema, passaggi per riprodurlo, risultato atteso e risultato osservato. Riporta il messaggio esatto dopo aver oscurato eventuali dati riservati. Per installazione e accesso sono utili versione di Windows e stato mostrato nell’area personale. Per CAD/CAM sono utili estensione, unità, tipo di operazione e una breve descrizione sintetica della geometria. Per CNC aggiungi modello di macchina e controllo, opzioni pertinenti e disposizione degli assi, se noti.

Tieni riservati chiavi di accesso, codici di verifica, password, file cliente e programmi completi. Per assistenza tecnica scrivi a **info@directgcode.com**.

## DG-14 · FAQ

### FAQ-01 · Quale file uso per iniziare?

Uno STEP con estensione .step o .stp. Dopo averlo aperto, controlla unità, orientamento e riferimenti.

### FAQ-02 · Funziona sul mio controllo?

La generazione ISO documentata usa un postprocessor FANUC. Indica modello e opzioni del controllo, modello macchina e disposizione degli assi. Per confermare la compatibilità serve un collaudo sulla macchina specifica.

### FAQ-03 · Quando inizia la prova?

I 15 giorni iniziano quando la prova viene abilitata. Se lo stato è «In attesa», l’abilitazione è ancora da completare.

### FAQ-04 · Dopo la simulazione posso usare subito il programma?

L’operatore deve verificare e approvare il programma e il setup reale prima di usare il programma in macchina. Se programma o setup cambiano, ripeti la revisione e la conferma prima di un eventuale trasferimento.

### FAQ-05 · A chi chiedo informazioni commerciali?

Rivolgiti all’assistente commerciale, se disponibile. Per un contatto diretto usa **info@directgcode.com** per il software e **b2b@directgcode.com** per richieste OEM e integrazioni CNC.
