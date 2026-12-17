# `assignement_2_rev.html` — Il manifesto di pre-progetto (revisione)

Riscrittura di `assignement_2.html`, che resta invariato. Le funzioni sono le stesse e l'aspetto segue `regole-design-assignment.md`, come `assignement_1_rev.html`.

Chi la usa: un **partecipante al corso** (modulo Empowerment), che compila il proprio manifesto intorno a un salto di qualità e consegna il PDF.

---

## Cosa fa

La pagina guida il partecipante nella compilazione del **manifesto di pre-progetto**, uno schema di nove caselle costruito intorno a un *salto di qualità* personale. Funziona come una procedura a passi:

| Passo | Casella | Area | Cosa si compila |
|---|---|---|---|
| 1 | Il salto di qualità | — | Frase del salto, titolo (facoltativo), nome (facoltativo, va nel PDF), data di compilazione |
| 2 | 1 · Vision | Dove vuoi arrivare | Frase della vision, data, indicatori di risultato, indicatori di progresso (facoltativi) |
| 3 | 2 · Azioni | Che cosa farai | Azioni in ordine sparso, con categoria facoltativa (Continuare a / Smettere di / Cominciare a); prossima azione operativa e prossima azione simbolica, ciascuna con la data |
| 4 | 3 · Bisogni e desideri | Perché lo fai | Due elenchi |
| 5 | 4 · Risorse interne | Su che cosa puoi contare | Coppie caratteristica + situazioni |
| 6 | 5 · Intervenienti positivi | Su che cosa puoi contare | Elenco di eventi esterni |
| 7 | 6 · Risorse esterne | Su che cosa puoi contare | Elenco di strumenti |
| 8 | 7 · Sponsor | Su che cosa puoi contare | Coppie persona + contributo |
| 9 | 8 · Strategie di bypassing dei "killer" | Su che cosa puoi contare | Coppie killer (facoltativo) + strategia |
| 10 | 9 · Generatività | Perché lo fai | Testo libero |
| 11 | Il tuo manifesto | — | Verifica, manifesto compilato, PDF, salvataggio |

Ogni passo ha le istruzioni e i **consigli dal video** del corso, in un riquadro che si può chiudere.

Funzioni mantenute dall'originale:
- **Navigazione libera**: con "Avanti / Indietro" o cliccando una casella della mappa. La completezza non blocca la navigazione.
- **Mappa laterale** con lo schema in piccolo: indica dove ti trovi e quali caselle sono compilate, con il conteggio "N di 10 caselle compilate".
- **Elenchi dinamici** con "+ Aggiungi" e "×". Negli elenchi a riga singola, Invio crea una nuova voce. Togliere l'ultima voce la svuota invece di eliminarla.
- **Avvisi sulle date**, non bloccanti:
  - la vision è già passata o va oltre 36 mesi;
  - una prossima azione è già passata o viene dopo la data della vision.
- **Verifica di completezza** nel riepilogo: ogni mancanza porta al passo da completare. Il PDF si può scaricare anche incompleto.
- **Salvataggio automatico** nel browser, con l'ora dell'ultimo salvataggio.
- **File `.json`** per salvare il lavoro e riprenderlo da un altro computer.
- **"Nuovo manifesto"**, con conferma se ci sono contenuti.
- **PDF**: pagina 1 con lo schema compilato, pagine seguenti con il manifesto per esteso.

### Quando una casella è "compilata"
- Salto di qualità: la frase del salto.
- Vision: frase, data e almeno un indicatore di risultato.
- Azioni: almeno un'azione, e sia l'operativa sia la simbolica con testo e data.
- Bisogni e desideri: almeno un bisogno e almeno un desiderio.
- Caselle 4–8: almeno una voce. Per le coppie conta il campo principale: caratteristica, persona, strategia.
- Generatività: il testo.

---

## Decisioni di design

### Il momento di colore: il manifesto compilato
Le regole prevedono un solo punto colorato, e qui è il **manifesto compilato nel riepilogo**. Le nove caselle prendono il colore della loro **area**. Le aree sono le quattro domande con cui la pagina stessa presenta il manifesto ("dove vuoi arrivare, che cosa farai, perché lo fai e su che cosa puoi contare"):

| Area | Colore | Caselle |
|---|---|---|
| Dove vuoi arrivare | verde | Vision |
| Che cosa farai | corallo | Azioni (con le prossime azioni) |
| Perché lo fai | rosa antico | Bisogni, Desideri, Generatività |
| Su che cosa puoi contare | sabbia | Risorse interne, Intervenienti positivi, Risorse esterne, Sponsor, Bypassing |

- Ogni casella ha uno sfondo tinto con il colore dell'area (20% in chiaro, 16% in scuro) e un campione di colore pieno accanto al titolo. Una legenda sopra lo schema spiega le aree.
- Il salto di qualità sta al centro, in un ovale neutro: è il riferimento di tutte le caselle, non una di esse.
- Nel PDF le stesse aree hanno gli stessi colori, sia nello schema di pagina 1 sia accanto ai titoli delle pagine per esteso.

### La mappa dei passi: neutra
La mappa è un elemento di navigazione, quindi resta neutra (le regole, §5):
- **il punto blu** (la firma degli assignment) indica la casella in cui ti trovi. È lo stesso pallino che in `assignement_1_rev.html` segna la posizione del collaboratore;
- **un pallino verde** indica una casella compilata (verde = completo, come nelle regole);
- Bisogni e Desideri compaiono come "B" e "D" nelle due colonne strette, entrambe legate al passo 3.

### Impaginazione
- **Contenitore largo 1120 px**, come in tutti gli assignment: deve ospitare la mappa (360 px) accanto alla scheda del passo. La mappa è larga 360 px perché a 280 le caselle erano troppo strette: B e D larghe 29 px, "Intervenienti positivi" spezzato su due righe. A 360 px ogni etichetta sta su una riga. Se un'etichetta non entra comunque, va a capo con la sillabazione invece di uscire dalla casella.
- **Nel riepilogo la mappa sparisce** e il manifesto compilato usa tutta la larghezza: la mappa ripeterebbe lo schema che si sta già guardando.
- Sotto i 1040 px la mappa va sopra la scheda e diventa un pannello richiudibile, chiuso di default. Il limite è più alto che in altre pagine perché, con la mappa di 360 px, la scheda del passo diventerebbe troppo stretta. Sotto i 640 px il manifesto compilato si riorganizza: Vision e Azioni a tutta larghezza, Bisogni e Desideri affiancati, le altre caselle una sotto l'altra.
- La **barra dei file** (stato del salvataggio, "Salva il lavoro", "Riprendi da un file", "Nuovo manifesto") sta sotto l'introduzione, tra due linee sottili, con bottoni secondari piccoli (40 px). Sono azioni frequenti ma secondarie, quindi sono più piccole dei bottoni d'azione (48 px).

### Componenti specifici
- **Elenchi**: le voci sono campi con un bottone "×" di 44×44 px; "+ Aggiungi…" è un link blu.
- **Prossime azioni**: riquadri neutri con bordo sottile (raggio 12), non colorati.
- **Avvisi sulle date**: pallino corallo + testo corallo scuro, come i messaggi di errore ma con `aria-live="polite"`.
- **Consigli dal video**: riquadro `--rialzo` richiudibile, aperto di default.
- **Ovale del salto**: unica forma "a pillola" della pagina, ammessa perché è la forma del diagramma del manifesto e non un bottone. Da telefono diventa un rettangolo arrotondato, perché un'ellisse stretta non ha spazio per il testo.
- Nel manifesto compilato ogni casella ha un link **"Modifica"**, raggiungibile da tastiera; tutta la casella resta cliccabile con il mouse.

### Cosa è cambiato rispetto all'originale
| Prima | Dopo |
|---|---|
| Etichette maiuscole spaziate nella mappa e nello schema (anche a 9 px), "CASELLA 1 DI 9" in corallo | Maiuscole normali, testo minimo 13 px, numeri di casella in grigio |
| Badge numerati grigi, cerchio blu accanto al titolo del passo | Numero in grigio nella colonna del titolo, come in `assignement_1_rev.html` |
| Caselle della mappa verdi quando compilate, azzurre quando attive | Mappa neutra: pallino verde = compilata, punto blu = sei qui |
| Pallino corallo decorativo sulla casella Vision | Rimosso |
| Barra di avanzamento verde | Rimossa: la mappa mostra già lo stato e il testo dà il conteggio |
| Bottoni "a pillola" | Raggio 10, bottoni secondari con bordo neutro |
| Schema compilato tutto bianco | Caselle colorate per area, con legenda |
| Corsivi per titoli, note e testi vuoti | Colore attenuato, niente corsivi |
| Pesi 700–800 | 500–600 |
| Punto finale su segnaposto e messaggi brevi | Tolto |

---

## Note tecniche

### Struttura del file
Stessa organizzazione di `assignement_1_rev.html` e delle regole (§10).

**CSS**: 1 Colori · 2 Base · 3 Intestazione e piè di pagina · 4 Introduzione e barra dei file · 5 Impaginazione, schede e campi · 6 Elenchi e mappa · 7 Manifesto compilato (momento di colore) · 8 Consegna e bottoni · 9 Schermi piccoli.

**JavaScript**:

| Sezione | Contenuto |
|---|---|
| 1. Contenuti | `APP`, `VERSIONE`, `AREE`, `CATEGORIE_AZIONI`, `MESI_MASSIMI_VISION`, `PASSI` (titolo, nome breve, area, istruzioni, consigli, campi), `CASELLE_BASSO` |
| 2. Stato, salvataggio e file | `vuoto`, `normalizza`, `leggi`/`scrivi` (percorsi come `"vision.data"`), `carica`, `salva`, `salvaJson`, `apriJson`, `haContenuti` |
| 3. Regole | `verifica`, `passoFatto`, `avvisiDate`, `paragrafi`: funzioni pure, usate da pagina e PDF |
| 4. Interfaccia | `h` (crea elementi), `campo`, `lista`, `disegnaPasso`, mappa (`costruisciMappa`, `aggiornaMappa`), riepilogo (`disegnaRiepilogo`, `schemaCompilato`) |
| 5. PDF | `impagina`, `scriviRiga`, `riempi`, `riquadro`, `creaPdf` |
| 6. Utilità | date, `slug`, `nomeFile`, `scaricaFile` |
| 7. Pulsanti e avvio | |

### Compatibilità con l'originale
- Stessa chiave nel browser (`ingegni-manifesto-pre-progetto-v1`), stessa forma dei dati, stesso involucro del file `.json` (`app`, `versione`, `salvato`, `passo`, `dati`). Un manifesto iniziato con `assignement_2.html` o salvato in un file si riapre nella revisione, e viceversa.
- `normalizza()` riporta qualunque dato alla forma attesa e scarta le chiavi sconosciute.

### Miglioramenti tecnici
- **Avviso "Salvato alle…" che copriva altri messaggi**: corretto un difetto dell'originale. Dopo "Riprendi da un file", il messaggio "Lavoro ripreso dal file…" veniva sostituito dopo 400 ms da "Salvato su questo dispositivo…". Ora un messaggio esplicito annulla l'avviso in attesa.
- **Controllo della versione del file**: un `.json` con `versione` più alta di quella della pagina viene rifiutato con un messaggio. Prima veniva aperto senza controlli.
- **Mappa aggiornata senza ricostruirla**: prima veniva ridisegnata a ogni tasto premuto, ora cambiano solo le classi delle caselle. Si evita così di perdere il focus.
- **Caselle della mappa come veri `<button>`**, con `aria-current="step"` sulla casella attiva e `aria-label` che dice se è compilata.
- **Focus sul titolo del passo** quando si cambia passo, per chi usa la tastiera o uno screen reader.
- Il colore delle caselle usa `color-mix()`, disponibile in tutti i browser attuali.

### PDF
- jsPDF 2.5.1, A4, margini di 18 mm come da regole. L'originale ne usava 12; lo schema di pagina 1 è stato ricalcolato su 174 mm di larghezza.
- **Pagina 1**:
  - intestazione con logo, "Empowerment · Assignment", titolo, nome e data, titolo del manifesto tra « »;
  - l'ovale con il salto;
  - le caselle colorate per area.
  
  Il testo di ogni casella si rimpicciolisce da 9,5 a 6 pt finché entra. Se non basta, viene tagliato con "[segue nelle pagine successive]" e il piè di pagina lo segnala.
- **Pagine seguenti**: il manifesto per esteso, con il numero della casella, il campione di colore e il titolo per ogni sezione. Le caselle vuote riportano "Nessuna risposta".
- Le tinte si ottengono mescolando il colore con il bianco (funzione `tinta`, stessa intensità della pagina). `pulisci()` gestisce punteggiatura tipografica, emoji e spazi rimasti.
- Nome del file: `manifesto-pre-progetto-<nome>-<data>.pdf`.

---

## Verifiche fatte

Ho caricato la pagina da un server locale in Chrome e controllato:
- tema chiaro (forzato togliendo le regole del tema scuro), tema scuro e larghezza da telefono (375 px in un riquadro: nessuno scorrimento orizzontale, mappa chiusa di default);
- la navigazione con Avanti/Indietro, con la mappa e con "Modifica" e i link delle mancanze del riepilogo;
- un manifesto di prova completo: 10 di 10 caselle, categorie delle azioni raggruppate, avviso "oltre i tre anni" sulla vision, avviso "data già passata" sulla prossima azione operativa;
- la ripresa da un file `.json` nel formato originale, compresa una chiave sconosciuta: dati caricati, passo ripristinato, messaggio "Lavoro ripreso dal file…" che resta visibile;
- i tre messaggi di errore per file non validi: non JSON, altra applicazione, versione più recente;
- il PDF, in anteprima nel browser senza scaricarlo: 3 pagine con il manifesto di prova. Con una generatività molto lunga diventano 4, con un solo "[segue…]" e la nota a piè di pagina.

Non ho controllato:
- un telefono reale;
- le finestre di conferma di "Nuovo manifesto" e della sostituzione da file (nel test le ho fatte approvare in automatico);
- lo scaricamento vero dei file (PDF e `.json`).

---

## Come modificare i casi più comuni

- **Cambiare istruzioni o consigli di un passo**: la voce corrispondente in `PASSI` (`istr`, `video`). Sono HTML fisso: si può usare `<em>`, `<strong>`, `<ul>`.
- **Cambiare un'etichetta o un segnaposto**: la funzione `campi` del passo.
- **Cambiare l'area (e quindi il colore) di una casella**: la proprietà `area` del passo in `PASSI`.
- **Cambiare il limite dei 36 mesi**: `MESI_MASSIMI_VISION` (e il testo dell'avviso in `avvisiDate`).
- **Aggiungere un campo ai dati**: aggiornarlo in `vuoto()`, in `normalizza()` (altrimenti viene scartato al caricamento), in `paragrafi()` per la resa e, se obbligatorio, in `verifica()`.
- **Cambiare la forma dei dati salvati**: incrementare `VERSIONE` e passare la chiave a `-v2`.
