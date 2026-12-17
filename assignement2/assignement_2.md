# `assignement_2.html` — Il manifesto di pre-progetto

## In breve

È una pagina web autonoma (un solo file HTML con CSS e JavaScript al suo interno) che guida il partecipante a un percorso formativo nella compilazione del **manifesto di pre-progetto**: uno schema a nove caselle costruito intorno a un **salto di qualità** personale (uno *step up* nelle proprie competenze o metacompetenze).

La pagina funziona come una **procedura guidata passo per passo**:

- presenta una casella alla volta, con istruzioni e consigli "dal video" del corso;
- mostra a lato una **mappa dello schema** che indica a che punto si è e quali caselle sono già complete;
- **salva automaticamente** nel browser e permette di **esportare/importare il lavoro in un file `.json`**;
- alla fine mostra il **manifesto compilato** e permette di **scaricarlo in PDF** (una pagina con lo schema + pagine con il testo per esteso).

Fa parte del materiale *ingegni — Training per lo sviluppo manageriale*, modulo "Empowerment".

## Lo schema del manifesto

```
                 ( SALTO DI QUALITÀ )            ← passo 0
┌──────────────────────┬────┬────┬──────────────────────┐
│ 2 · Azioni           │ B  │ D  │ 1 · Vision           │
│                      │    │    │  (data + indicatori) │
├──────────┬───────────┤ 3  │ 3  │                      │
│Prossima  │Prossima   │    │    │                      │
│operativa │simbolica  │    │    │                      │
└──────────┴───────────┴────┴────┴──────────────────────┘
┌─────────────────────────────┬─────────────────────────┐
│ 4 · Risorse interne         │ 5 · Intervenienti pos.  │
├─────────────────────────────┼─────────────────────────┤
│ 6 · Risorse esterne         │ 7 · Sponsor             │
├─────────────────────────────┼─────────────────────────┤
│ 8 · Bypassing dei "killer"  │ 9 · Generatività        │
└─────────────────────────────┴─────────────────────────┘
```

## I passi della procedura

La costante `PASSI` definisce 11 passi. Ognuno ha titolo, istruzioni (`istr`), consigli dal video (`video`) e una funzione `campi()` che costruisce il modulo.

| Passo | Casella | Cosa si compila |
|---|---|---|
| 0 | Il salto di qualità | Frase del salto, titolo (facoltativo, "ispirazionale"), nome (facoltativo, va nel PDF), data di compilazione |
| 1 | Vision | Frase della vision ("il giorno dopo il traguardo"), data entro cui, indicatori di risultato raggiunto, indicatori di progresso (facoltativi) |
| 2 | Azioni | Elenco libero di azioni, ognuna con categoria facoltativa (*Continuare a / Smettere di / Cominciare a*); prossima azione **operativa** con data; prossima azione **simbolica** con data |
| 3 | Bisogni & desideri | Due elenchi: B (bisogni) e D (desideri) |
| 4 | Risorse interne | Coppie *caratteristica* + *situazioni in cui sarà utile* (le "pepite") |
| 5 | Intervenienti positivi | Elenco di eventi esterni che faciliterebbero il salto |
| 6 | Risorse esterne | Elenco di strumenti su cui si può contare |
| 7 | Sponsor | Coppie *persona (nome e cognome)* + *contributo* |
| 8 | Strategie di bypassing dei "killer" | Coppie *killer (facoltativo)* + *strategia* |
| 9 | Generatività | Testo libero: perché vale davvero la pena |
| 10 | Il tuo manifesto | Riepilogo: verifica della completezza, schema compilato, PDF, salvataggio JSON |

Si naviga con **Avanti / Indietro** o cliccando direttamente una casella della mappa. La navigazione **non è bloccata** dalla completezza: si può saltare ovunque.

## Modello dei dati

Lo stato è `{ dati, passo }`, dove `dati` ha questa forma (vedi `vuoto()`):

```js
{
  nome, data, titolo, salto,
  vision:  { frase, data, risultato: [..], progresso: [..] },
  azioni:  { elenco: [{ testo, cat }], operativa: { testo, data }, simbolica: { testo, data } },
  bisogni: [..], desideri: [..],
  risorseInterne: [{ car, quando }],
  intervenienti: [..], risorseEsterne: [..],
  sponsor:   [{ nome, aiuto }],
  bypassing: [{ killer, strategie }],
  generativita
}
```

- `get(path)` / `set(path, v)` leggono e scrivono campi annidati con percorsi come `"vision.data"` o `"azioni.operativa.testo"`.
- `normalizza(d)` riceve qualunque oggetto (dal `localStorage` o da un file) e lo riporta esattamente a questa forma: tipi sbagliati diventano stringhe vuote, gli elenchi vuoti ricevono una voce vuota, le chiavi sconosciute vengono scartate. È la difesa contro file manomessi o di versioni precedenti.

## I componenti del modulo

### `campo(path, etichetta, opzioni)`
Crea un singolo campo (`input` di testo/data o `textarea`) collegato al percorso nei dati. A ogni digitazione aggiorna lo stato, salva e, se il passo ha una funzione `dopo`, la esegue (usata per gli avvisi sulle date).

### `lista(path, etichetta, opzioni)`
Crea un elenco dinamico di voci con pulsante **+ Aggiungi** e pulsante **×** per togliere una voce. Tre varianti:

- **semplice**: un campo per voce; nei campi a riga singola premere **Invio** crea una nuova voce subito sotto e ci sposta il cursore;
- **categoria** (solo Azioni): menu a tendina con la categoria + testo dell'azione;
- **coppia**: due campi per voce (es. persona + contributo).

Togliere l'ultima voce rimasta non la elimina, la svuota: ogni elenco ha sempre almeno una riga.

### Avvisi sulle date (`avvisiDate()`)
Controlli non bloccanti mostrati sotto i campi data:

- data della vision **già passata**, oppure **oltre 36 mesi** da oggi → invito a scegliere uno *step up* intermedio entro tre anni;
- data di un'azione operativa/simbolica **già passata** o **successiva alla data della vision** → la prossima azione dovrebbe essere vicina a oggi.

## Completezza e mappa

`verifica()` restituisce l'elenco di ciò che manca, con il passo a cui si riferisce. Una casella è "compilata" quando ha almeno:

- passo 0: il salto;
- passo 1: frase, data e almeno un indicatore di risultato;
- passo 2: almeno un'azione, e sia l'operativa sia la simbolica con testo **e** data;
- passo 3: almeno un bisogno **e** almeno un desiderio;
- passi 4–8: almeno una voce (per le coppie conta il campo principale: caratteristica, nome, strategia);
- passo 9: il testo della generatività.

La **mappa laterale** (`schema("mini")`) è ridisegnata a ogni salvataggio:

- casella del passo corrente → evidenziata in azzurro (*in compilazione*);
- casella completa → verde (*compilato*);
- sotto, una barra di avanzamento "N caselle su 10 compilate" (il salto di qualità conta come decima casella).

Le caselle della mappa sono pulsanti accessibili da tastiera (Invio/Spazio) e portano al passo relativo. Sotto i 920 px di larghezza la mappa diventa un pannello richiudibile (`<details>`), chiuso di default su schermi piccoli.

## Il riepilogo (passo 10)

- Se manca qualcosa compare un riquadro "Il manifesto non è ancora completo." con l'elenco delle mancanze; ognuna è un link che porta al passo da completare.
- Se è tutto compilato compare un messaggio di conferma.
- Sotto viene mostrato lo **schema a grandezza piena** (`schema("pieno")`) con il contenuto di ogni casella (le caselle restano cliccabili per correggerle).
- Pulsanti: **Scarica il PDF** (anche incompleto, in quel caso l'etichetta lo dice) e **Salva il lavoro (.json)**.

Il contenuto delle caselle è prodotto una sola volta da `paragrafi(chiave)`, che restituisce una lista di paragrafi astratti (`{ t, b, h, li, m }` = testo, prefisso in grassetto, titoletto, voce di elenco, nota). La stessa lista viene resa in HTML da `htmlParagrafi()` e nel PDF da `impagina()`/`scriviRiga()`: pagina e PDF mostrano quindi sempre gli stessi contenuti. Nelle Azioni, se almeno un'azione ha una categoria, le azioni vengono raggruppate per *Continuare a / Smettere di / Cominciare a / Altre azioni*; altrimenti restano un elenco semplice.

## Salvataggio

### Automatico (browser)
Ogni modifica salva `{ dati, passo }` nel **`localStorage`** con chiave `ingegni-manifesto-pre-progetto-v1`. La barra in alto mostra "Salvato su questo dispositivo alle HH:MM" (aggiornata con un ritardo di 400 ms per non lampeggiare a ogni tasto). Riaprendo la pagina si riparte dallo stesso passo.

### File `.json` (portabilità)
- **Salva il lavoro (.json)** scarica un file `manifesto-pre-progetto-<nome>-<data>.json` con questo involucro:
  ```json
  { "app": "ingegni-manifesto-pre-progetto", "versione": 1, "salvato": "<ISO>", "passo": 3, "dati": { ... } }
  ```
- **Riprendi da un file** apre un selettore file nascosto, legge il JSON con `FileReader` e:
  - rifiuta file non validi o il cui campo `app` non corrisponde;
  - se nella pagina c'è già un manifesto con contenuti (`haContenuti()`), chiede conferma prima di sostituirlo;
  - normalizza i dati e riprende dal passo salvato.

Serve per continuare su un altro computer o browser, o per tenere una copia di sicurezza.

### Nuovo manifesto
Azzera tutto (con conferma se ci sono contenuti) e torna al passo 0.

Nessun dato viene inviato a un server.

## Generazione del PDF

Il PDF è creato nel browser con [jsPDF 2.5.1](https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js) (da CDN). Il logo SVG inline viene prima convertito in PNG tramite `<canvas>` (`logoPng()`).

### Pagina 1 — lo schema compilato
Riproduce lo schema su un unico A4:

- intestazione con logo, "MANIFESTO DI PRE-PROGETTO", nome e data; il titolo del manifesto tra «» (max due righe);
- un'**ellisse** con il salto di qualità: il corpo del testo scende da 11 a 6,5 pt finché non entra; se ancora non basta, il testo viene troncato con "...";
- il blocco alto (Azioni con le due prossime azioni nella fascia bassa, B, D, Vision) e sotto tre righe di due riquadri ciascuna (4–9). Le altezze vengono calcolate in base allo spazio rimasto.

Il riempimento di ogni riquadro (`riempi()`) prova corpi decrescenti (9,5 → 6 pt) finché il testo non entra. Se il contenuto è troppo anche al corpo minimo, viene tagliato con l'indicazione **"[segue nelle pagine successive]"** (o "[segue]" nei riquadri stretti) e nel piè di pagina compare la nota "alcune caselle continuano nelle pagine successive". Le caselle vuote mostrano "da compilare".

### Pagine successive — il manifesto per esteso
Tutte le caselle, in ordine dal salto di qualità alla generatività, scritte per intero a 10,5 pt con titoli di sezione, con salto pagina automatico. Le caselle vuote riportano "(non compilato)".

Ogni pagina ha numero `n / totale`. Il file si chiama `manifesto-pre-progetto-<nome>-<data>.pdf`.

`pulisci()` converte la punteggiatura tipografica in ASCII ed **elimina i caratteri fuori da Latin-1**, che il font Helvetica standard di jsPDF non sa disegnare: emoji o alfabeti non latini spariscono dal PDF.

Se jsPDF non è caricato (ad esempio offline) compare un messaggio, e i dati restano salvati.

## Aspetto e accessibilità

- **Font**: Montserrat e Source Sans 3 da Google Fonts; stessa palette e stesso logo di `assignement_1.html`.
- **Tema scuro** automatico (`prefers-color-scheme`) o forzabile con `data-theme` su `<html>`.
- **Layout**: due colonne (mappa fissa a sinistra da 320 px + scheda del passo) fino a 920 px; poi una colonna. Sotto i 640 px i campi in coppia vanno uno sotto l'altro e lo schema pieno si riorganizza su due colonne.
- **Accessibilità**: caselle dello schema con `role="button"`, `tabindex` e gestione tastiera; il focus viene ripristinato dopo il ridisegno della mappa; voci degli elenchi con `aria-label` numerati; scheda del passo con `aria-live="polite"`; messaggi con `role="status"`.
- I testi dell'utente sono inseriti sempre come testo (`textContent` / nodi di testo); l'HTML (`innerHTML`) è usato solo per istruzioni e consigli fissi scritti nel codice, quindi non c'è rischio di iniezione.

## Dipendenze esterne

| Risorsa | Uso | Se manca |
|---|---|---|
| Google Fonts | Tipografia | Font di sistema |
| jsPDF 2.5.1 (cdnjs) | Creazione del PDF | Il resto funziona, il PDF no (messaggio d'errore) |

## Note per chi mantiene il file

- I contenuti didattici (istruzioni, consigli "dal video", etichette, segnaposto) sono tutti nella costante `PASSI`; le categorie delle azioni in `CATEGORIE`.
- Per aggiungere un campo ai dati: aggiornarlo in `vuoto()`, in `normalizza()` (altrimenti verrebbe scartato al caricamento), in `paragrafi()` per la resa e, se obbligatorio, in `verifica()`.
- Cambiando la struttura dei dati conviene incrementare `VERSIONE` e la chiave `CHIAVE`. Oggi `apriJson()` controlla solo il campo `app`, non `versione`: per gestire file di versioni diverse bisognerebbe aggiungere lì una migrazione.
- La geometria della pagina 1 del PDF è calcolata in millimetri dentro `creaPdf()` (margine 12 mm, larghezza utile 186 mm, limite inferiore 282 mm): modificare lo schema significa rivedere quei numeri.
- Nella mappa piccola sia B sia D mostrano il numero 3; nello schema pieno lo mostra solo B, per non ripeterlo.
