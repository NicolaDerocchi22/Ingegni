# `assignement_3.html` — Spuntino: il rendimento che cala

## In breve

È una pagina web autonoma (un solo file HTML con CSS e JavaScript al suo interno) che propone uno **"spuntino"**: un esercizio breve di **leadership situazionale**. Il partecipante legge una situazione, sceglie fra quattro comportamenti quello che adotterebbe e riceve subito una **valutazione** della propria risposta, con le ragioni che la motivano.

La pagina:

1. presenta il caso ("Il rendimento che cala") e le quattro risposte possibili;
2. dopo la conferma mostra la **classe** della risposta scelta (da *Appropriata* a *Inappropriata*), con punteggio e commento;
3. spiega **la lettura della situazione** e permette di leggere la valutazione delle **altre risposte**;
4. permette di **rifare il test**.

Fa parte del materiale *ingegni — Training per lo sviluppo manageriale*, modulo "Team management". Non salva nulla e non produce documenti: è un esercizio da svolgere e rileggere sul momento.

## Il caso

> I tuoi collaboratori non hanno corrisposto adeguatamente al tuo atteggiamento di disponibilità e al tuo interessamento. Il loro rendimento sta diminuendo. Si verificano spesso errori nella compilazione dei report e, alle tue richieste di spiegazioni, ricevi solo giustificazioni, alibi e risposte incomplete. Questo calo di rendimento, naturalmente, ti preoccupa molto, anche perché verrà certamente notato anche dai tuoi manager.

La lettura proposta: il gruppo non regge il margine di autonomia che gli è stato lasciato, quindi serve **risalire la scala dei comportamenti**, dalla partecipazione verso la direttività.

## Le risposte e la loro valutazione

Il modello è quello situazionale di Hersey e Blanchard, rielaborato per ingegni. Ogni risposta corrisponde a uno dei quattro stili di comportamento e riceve una classe con un punteggio:

| Risposta | Stile | Classe | Punteggio |
|---|---|---|---|
| A · Imponi procedure uniformi e le modalità che ritieni più adeguate | Guida | Appropriata | +2 |
| B · Apri una discussione sul calo per trovare una soluzione comune | Coinvolgimento | Abbastanza inappropriata | −1 |
| C · Ascolti il punto di vista dei collaboratori, poi ribadisci gli obiettivi e li persuadi | Persuasione | Abbastanza appropriata | +1 |
| D · Non intervieni, il gruppo dovrebbe essere autonomo | Delega | Inappropriata | −2 |

Ogni risposta ha un commento di un paragrafo (`feedback`) che spiega perché è stata valutata così.

## Struttura della pagina

La pagina ha due viste nello stesso file, una sola visibile alla volta:

| Vista | Contenuto |
|---|---|
| `#domanda` | Sopratitolo "Spuntino · Leadership situazionale · Situazione 1", titolo, istruzioni, scheda con il caso, le quattro opzioni (A–D) e il bottone "Vedi la valutazione", disattivato finché non si sceglie |
| `#risultato` | Scheda dell'esito (classe, punteggio, scala delle quattro classi, risposta scelta tra « », commento), scheda "La lettura della situazione", scheda "Le altre risposte" (richiudibili, ordinate dalla più alla meno appropriata, con un'etichetta colorata della classe), nota sul modello, bottone "Rifai il test" |

## Come funziona

Il codice è in un'unica funzione autoeseguita, scritta in JavaScript ES5 (`var`, `function`).

### Contenuti
- `CLASSI`: le quattro classi con `id` (1–4), nome e punteggio.
- `ALT`: le quattro risposte nell'ordine del questionario, con lettera, stile, classe, testo e commento.

### Interazione
- `renderOpzioni()` crea le opzioni come `<button role="radio">` dentro un contenitore `role="radiogroup"`, con una lettera in un cerchio e il testo. La tastiera è gestita a mano: le frecce spostano la scelta e il focus (con `tabindex` mobile).
- `seleziona(i)` aggiorna `aria-checked` e abilita il bottone di conferma.
- `mostraRisultato()` riempie la vista dell'esito:
  - imposta la classe `k1…k4` sulla scheda, che ne determina il colore;
  - scrive meta, classe, risposta e commento;
  - disegna la scala delle quattro classi, evidenziando quella ottenuta;
  - costruisce un `<details>` per ciascuna delle altre risposte;
  - nasconde la domanda, mostra il risultato, torna in cima e porta il focus sulla scheda dell'esito.
- "Rifai il test" azzera la scelta e torna alla domanda.

La scelta vive solo in una variabile: ricaricando la pagina si riparte da capo.

## Aspetto

- **Font**: Montserrat (titoli, pesi 600–800) e Source Sans 3 (testo, con il corsivo) da Google Fonts.
- **Logo**: SVG inline, definito come `<symbol>` e riusato nell'intestazione e nel piè di pagina.
- **Colori**: palette ingegni con valori leggermente diversi da quelli ufficiali (`#2C5E84`, `#68937A`, `#ED9F87`…) e una scala propria per le quattro classi:

  | Classe | Variabili | Tinta |
  |---|---|---|
  | Appropriata | `--c1`, `--c1-bg` | verde scuro |
  | Abbastanza appropriata | `--c2`, `--c2-bg` | verde chiaro |
  | Abbastanza inappropriata | `--c3`, `--c3-bg` | corallo |
  | Inappropriata | `--c4`, `--c4-bg` | rosso mattone |

  La scheda dell'esito ha una striscia colorata di 6 px a sinistra e lo sfondo della classe; il nome della classe è scritto nel colore pieno.
- **Tema scuro** automatico (`prefers-color-scheme`) o forzabile con `data-theme` su `<html>`.
- Contenuto largo al massimo 760 px; sotto i 520 px si nascondono l'etichetta del modulo e si rimpiccioliscono le schede.
- In stampa si nascondono intestazione, piè di pagina e bottoni.

## Accessibilità

- Opzioni con `role="radio"`, `aria-checked` e navigazione con le frecce.
- Bottone di conferma disattivato finché non c'è una scelta.
- Il focus va sulla scheda dell'esito quando compare.
- Le altre risposte usano `<details>`/`<summary>`, accessibili da tastiera.
- Il testo entra nella pagina con `textContent`; `innerHTML` è usato solo per svuotare i contenitori.

## Dipendenze esterne

| Risorsa | Uso | Se manca |
|---|---|---|
| Google Fonts | Tipografia | Font di sistema |

## Note per chi mantiene il file

- Per cambiare il caso si modifica l'HTML della scheda `.caso` e della scheda "La lettura della situazione"; per cambiare risposte o commenti, l'array `ALT`. I contenuti sono quindi divisi tra HTML e JavaScript.
- Il sopratitolo "Situazione 1" fa pensare a una serie di spuntini: per crearne altri oggi bisogna copiare il file e sostituire i testi in più punti.
- Lo stile non segue ancora le regole di design degli assignment: maiuscole spaziate, pesi 700–800, bottoni "a pillola", corsivo per la risposta scelta, colori delle classi fuori palette.
