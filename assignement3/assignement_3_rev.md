# `index.html` — Spuntino: il rendimento che cala (revisione)

Riscrittura di `assignement_3.html`, che resta invariato. I contenuti didattici (caso, risposte, commenti, lettura, nota sul modello) sono gli stessi parola per parola; l'aspetto segue `regole-design-assignment.md`, come le revisioni degli assignment 1 e 2.

Chi la usa: un **partecipante al corso** (modulo Team management), che legge una situazione, sceglie un comportamento, riceve la valutazione e può scaricarla in PDF.

---

## Cosa fa

Le sezioni seguono l'ordine fisso delle regole (introduzione → passi → risultato → consegna):

| # | Sezione | Contenuto |
|---|---|---|
| — | Introduzione | "Spuntino · Leadership situazionale", titolo, istruzioni |
| 1 | La situazione | Il caso |
| 2 | La tua risposta | Le quattro risposte (A–D) e il bottone "Vedi la valutazione". Dopo la conferma la risposta resta fissata |
| 3 | La valutazione | Il momento di colore: la scala delle quattro classi, poi punteggio, classe, risposta scelta, commento e nota sul modello |
| 4 | La lettura della situazione | La lettura del caso e le altre risposte, richiudibili, dalla più alla meno appropriata |
| 5 | Scarica la valutazione | Nome (facoltativo), riepilogo di ciò che manca, "Scarica il PDF", "Rifai il test", nota sulla privacy |

Le sezioni 3 e 4 sono sempre visibili, con un testo attenuato finché la risposta non è confermata ("Conferma la tua risposta per vedere la valutazione"). Così la numerazione non salta e la lettura non anticipa la risposta giusta.

### Regole
- Le risposte e le loro classi sono quelle dell'originale: A Guida = Appropriata (+2), C Persuasione = Abbastanza appropriata (+1), B Coinvolgimento = Abbastanza inappropriata (−1), D Delega = Inappropriata (−2).
- **PDF**: si scarica solo dopo la conferma della risposta. Il riepilogo dice "Manca la tua risposta" oppure "Manca la conferma della risposta", e il link porta il focus sull'elemento giusto.

---

## Decisioni di design

### Il momento di colore: la scala delle valutazioni
Le quattro classi sono affiancate, dalla più alla meno appropriata. In ogni classe compaiono le risposte che vi appartengono; la tua è segnata dal **punto** blu, e la sua classe ha la tinta piena (55% in chiaro, 42% in scuro), le altre la tinta leggera (20% / 16%).

| Classe | Colore | Perché |
|---|---|---|
| Appropriata (+2) | verde | situazione positiva |
| Abbastanza appropriata (+1) | sabbia | categoria neutra: va nella direzione giusta, ma non basta |
| Abbastanza inappropriata (−1) | rosa antico | livello intermedio |
| Inappropriata (−2) | corallo | attenzione |

I colori sono dichiarati nel CSS (`.k-1` … `.k-4`, sezione 7) e in `PDF_COLORI.classi`. Gli stessi pallini colorati indicano la classe delle altre risposte (sezione 4), come lo stato delle leve nell'assignment 1.

- La scala è fatta in **HTML e CSS** invece che in SVG. In SVG, rimpicciolita a 375 px, le etichette scenderebbero sotto i 13 px. In HTML da telefono diventa una griglia 2×2 e le etichette restano a 14–15 px. Segue comunque il tema da sola, perché i colori sono variabili CSS, e ha un `aria-label` che descrive il risultato a parole.
- **Testo della sabbia**: la sabbia non ha una variante `-testo`. La dicitura "Abbastanza appropriata" accanto al pallino usa quindi `--testo-2`, mentre le altre classi usano `--verde-testo`, `--rosa-testo` e `--corallo-testo`.

### La scelta della risposta
- Le opzioni sono **veri radio button** in un `fieldset` con `legend` ("Tu, in questa situazione"), nascosti sopra un riquadro che li disegna. Prima erano `<button role="radio">` con la tastiera gestita a mano.
- Riquadro: raggio 8, lettera in un quadratino di 32 px (raggio 6, non più un cerchio). Selezionata: sfondo `--rialzo`, bordo blu e lettera su fondo blu.
- Dopo la conferma i radio sono disattivati, la risposta scelta resta evidenziata e le altre si attenuano. Al posto del bottone compare "Risposta confermata: la valutazione è qui sotto", con il punto.
- Il bottone "Vedi la valutazione" non è più disattivato. Se non c'è una scelta, mostra "Scegli una risposta per vedere la valutazione" e porta il focus sulla prima opzione. Un bottone disattivato non spiega perché non funziona.

### Le altre risposte
Elenco con righe separate da linee, come l'elenco delle leve. Ogni riga è un `<details>` con una piccola freccia grigia che ruota all'apertura; a destra ci sono il pallino e la classe. Il testo della risposta è tra « » in `--testo-2`, senza corsivo.

### Cosa è cambiato rispetto all'originale
| Prima | Dopo |
|---|---|
| Due viste alternate: la domanda spariva quando compariva il risultato | Una sola pagina a sezioni numerate: caso e risposta restano visibili sopra la valutazione |
| Nessun salvataggio: ricaricando si perdeva tutto | Salvataggio nel browser (`ingegni-spuntino-rendimento-che-cala-v1`) |
| Nessun documento finale | PDF della valutazione, come in tutti gli assignment |
| Etichetta "TEAM MANAGEMENT" e sopratitolo maiuscoli spaziati | "Team management · Spuntino", "Spuntino · Leadership situazionale" |
| Pesi 700–800 | 500–600 |
| Bottoni "a pillola", opzioni con raggio 12 e lettera in un cerchio | Bottoni con raggio 10, opzioni con raggio 8, lettera in un quadratino |
| Scheda dell'esito con striscia colorata a sinistra e sfondo della classe | Scheda neutra; il colore sta solo nella scala delle classi |
| Quattro colori delle classi fuori palette (verde scuro, verde chiaro, corallo, rosso mattone) | Verde, sabbia, rosa antico, corallo della palette, con significato documentato |
| Etichette "chip" piene a pillola per la classe delle altre risposte | Pallino di 8 px e dicitura colorata |
| Risposta scelta in corsivo | Colore attenuato |
| Logo SVG inline | Logo PNG incorporato in base64, come negli altri assignment (serve anche al PDF) |
| Contenuto largo 760 px | Contenitore di 1120 px come tutti gli assignment; i testi lunghi restano a 720 px per la leggibilità |
| Tema scuro forzabile con `data-theme` | Un solo blocco `@media`, come da regole |
| Testi del caso e della lettura nell'HTML, risposte nello script | Tutti i contenuti nella costante `SPUNTINO` e in `RISPOSTE`, in cima allo script |
| Regole di stampa | Tolte: il documento da conservare è il PDF |

### Scelte di scrittura
- Nella pagina il modulo è "Team management · Spuntino", non "Assignment": lo spuntino è un esercizio breve, diverso dalle schede da consegnare. Va cambiato se si preferisce uniformare.
- "Situazione 1" non sta più nel sopratitolo (era lungo e su tre livelli): compare nel PDF come "Esercizio: Leadership situazionale · Situazione 1" (`SPUNTINO.serie`).
- Bottoni: "Vedi la valutazione", "Scarica il PDF", "Rifai il test", senza punti finali.

---

## Note tecniche

### Struttura del file
Stessa organizzazione di `assignement1/index.html` e delle regole (§10).

**CSS**: 1 Colori · 2 Base e tipografia · 3 Intestazione e piè di pagina · 4 Introduzione · 5 Schede e campi · 6 La scelta della risposta · 7 La valutazione (momento di colore) e le altre risposte · 8 Consegna · 9 Schermi piccoli.

**JavaScript**:

| Sezione | Contenuto |
|---|---|
| 1. Contenuti | `SPUNTINO` (sopratitolo, serie, titolo, situazione, domanda, lettura, nota), `CLASSI`, `RISPOSTE`, `CHIAVE_ARCHIVIO` |
| 2. Stato e salvataggio | `statoVuoto`, `carica`, `salva` |
| 3. Regole | `risposta`, `classeDi`, `altre`, `mancanti`: funzioni pure, usate da pagina e PDF |
| 4. Interfaccia | `h`, `costruisci`, `aggiorna`, `aggiornaValutazione`, `scalaClassi`, `aggiornaLettura`, `aggiornaVerifica` |
| 5. PDF | `pulisci`, `creaPdf` con `disegnaScala` e `disegnaAltre` |
| 6. Utilità | `testo`, `oggiIso`, `dataItaliana`, `slug` |
| 7. Pulsanti e avvio | Conferma, PDF, "Rifai il test" |

### Stato
`{ scelta, confermata, data, campi: { partecipante } }`. `scelta` è la lettera della risposta (`"a"`…`"d"`), `data` è il giorno della conferma. `carica()` accetta solo una lettera esistente, `confermata` solo se c'è una scelta e una data in formato ISO.

"Rifai il test" azzera scelta e conferma e conserva il nome. Non chiede conferma: si perde solo una risposta, che si ridà in un clic.

### PDF
- jsPDF 2.5.1, A4, margini di 18 mm, Helvetica, piè di pagina con numerazione, come da regole.
- Intestazione con logo, "Team management · Spuntino", titolo, tabella Esercizio / Compilato da (se c'è il nome) / Data.
- Sezioni: 1 La situazione · 2 La tua risposta · 3 La valutazione (la scala delle classi ridisegnata con le tinte mescolate al bianco, il punto sulla tua risposta, classe con campione, commento, nota) · 4 La lettura della situazione, con le altre risposte (pallino e classe colorati a destra).
- `pulisci()` converte anche il segno meno tipografico (−) dei punteggi, che Helvetica non sa disegnare.
- Nome del file: `spuntino-rendimento-che-cala-<nome>-<data>.pdf` (senza nome se il campo è vuoto).

### Sicurezza
L'unico testo scritto dall'utente è il nome, che finisce solo nel PDF. La pagina non usa `innerHTML` per nessun contenuto.

---

## Verifiche fatte

Ho caricato la pagina da un server locale in Chrome e controllato:
- il tema scuro, il tema chiaro (forzato togliendo le regole del tema scuro) e la larghezza da telefono (375 px in un riquadro): nessuno scorrimento orizzontale, scala delle classi in 2×2;
- la scelta di C e la conferma: radio fissati, scala con la tinta piena su "Abbastanza appropriata" e il punto su C, altre risposte ordinate A, B, D con i pallini giusti;
- il ripristino dopo il ricaricamento (risposta confermata e nome);
- "Vedi la valutazione" senza scelta: messaggio e focus sulla prima opzione;
- "Rifai il test": scelta azzerata, nome conservato, riepilogo "Manca la tua risposta";
- il PDF, in anteprima nel browser senza scaricarlo: 2 pagine, logo, scala colorata, emoji del nome rimossa, nome del file corretto.

Non ho controllato un telefono reale né lo scaricamento vero del PDF.

---

## Come modificare i casi più comuni

- **Cambiare il caso, la lettura o la nota**: `SPUNTINO.situazione`, `SPUNTINO.lettura`, `SPUNTINO.nota`.
- **Cambiare una risposta, il suo commento o la sua classe**: la voce corrispondente in `RISPOSTE`. La `lettera` è la chiave salvata nel browser: non va cambiata.
- **Creare un altro spuntino**: copiare la cartella, sostituire `SPUNTINO` e `RISPOSTE`, e cambiare `CHIAVE_ARCHIVIO` e il nome del file nel PDF (`creaPdf`), così i salvataggi dei due spuntini non si mescolano.
- **Cambiare il colore di una classe**: le classi `.k-1` … `.k-4` (sezione 7 del CSS) e `PDF_COLORI.classi` / `classiTesto`.
- **Cambiare la forma dei dati salvati**: passare la chiave a `-v2`.
