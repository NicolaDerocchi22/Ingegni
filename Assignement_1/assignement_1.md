# `assignement_1.html` — La scheda dell'autonomia

## In breve

È una pagina web autonoma (un solo file HTML, con CSS e JavaScript al suo interno) che guida un manager nella **valutazione dell'autonomia di un collaboratore su un compito specifico**. Il manager risponde ad alcune domande guida, dà due voti da 0 a 5 (**capacità** e **disponibilità**), e la pagina:

1. colloca il collaboratore in una **matrice 2×2** (capace/non capace × disponibile/non disponibile);
2. mostra una **lettura** del quadrante e le **leve** su cui agire per far crescere l'autonomia;
3. permette di **scaricare tutta la scheda in PDF**, da archiviare e confrontare con una valutazione successiva.

Fa parte del materiale formativo *ingegni — Training per lo sviluppo manageriale*, modulo "Team management".

## Il modello concettuale

La pagina implementa questo modello:

```
Autonomia (rispetto a un compito)
├── Capacità        → ciò che sa e sa fare (conoscenze, esperienza, abilità)
└── Disponibilità   → la spinta a trasformare la capacità in azione
    ├── Risorse      (tempo, strumenti, informazioni, potere/sponsorship)
    ├── Motivazione  (valore attribuito, ritorno personale, senso)
    └── Sicurezza    (sentirsi all'altezza, coerenza col proprio ruolo)
```

A ogni possibile carenza corrisponde una leva diversa:

| Carenza | Leva |
|---|---|
| Capacità | Formazione |
| Risorse | Risorse |
| Motivazione | Incentivi positivi o negativi / Significato |
| Sicurezza | Coaching, mentoring |

## Struttura della pagina

La pagina è divisa in cinque schede (`section.card`):

| # | Sezione | Contenuto |
|---|---|---|
| 1 | Il collaboratore e il compito | Nome/iniziali, descrizione del compito, data della valutazione (precompilata con la data di oggi) |
| 2 | Capacità | 4 domande aperte (c1–c4) + voto 0–5 |
| 3 | Disponibilità | 10 domande aperte divise in Risorse (r1–r4), Motivazione (m1–m3), Sicurezza (s1–s3) + voto complessivo 0–5 + scelta della componente più critica |
| 4 | La lettura | Generata automaticamente: matrice, quadrante, testo di commento, leve |
| 5 | Il prossimo passo | Azione concreta che il manager intende fare + data della prossima valutazione |

In fondo ci sono i pulsanti **Scarica il PDF** e **Nuova scheda**.

Le domande non sono scritte nell'HTML: sono definite nell'oggetto `DOMANDE` nello script e i campi vengono generati dinamicamente da `costruisci()`.

## Come funziona la logica

### Stato e salvataggio

Tutto lo stato vive in un unico oggetto:

```js
stato = { campi: {...}, capacita: 0-5|null, disponibilita: 0-5|null, critica: "Risorse"|"Motivazione"|"Sicurezza"|"Nessuna in particolare"|null }
```

- `campi` contiene il testo di ogni campo che ha l'attributo `data-k` (collaboratore, compito, data, risposte alle domande, azione, data di rivalutazione).
- A ogni modifica lo stato viene serializzato in **`localStorage`** con la chiave `ingegni-scheda-autonomia-v1` (`salva()`), e ricaricato all'apertura della pagina (`carica()`). Quindi la scheda sopravvive alla chiusura del browser, **ma solo su quel dispositivo e quel browser**.
- Nessun dato viene inviato a un server.

### I voti e le "ancore"

Le due scale 0–5 sono gruppi di pulsanti con `role="radio"`. Quando si seleziona un voto, sotto compare una frase descrittiva (oggetto `ANCORE`) che aiuta a calibrarlo, ad esempio per la capacità:

- 0 → "Non ha le conoscenze né l'esperienza per svolgere il compito."
- 3 → "Lo svolge da solo nelle situazioni ordinarie."
- 5 → "Lo padroneggia: sa gestire gli imprevisti e potrebbe insegnarlo."

La componente critica (chips) si può deselezionare cliccandola di nuovo.

### Il quadrante (`quadrante()`)

Ogni voto viene letto come **basso (0–2)** o **alto (3–5)**. La combinazione dà un codice di due lettere (prima capacità, poi disponibilità):

| Codice | Quadrante |
|---|---|
| `AA` | Capace e disponibile |
| `BA` | Disponibile, ma non ancora capace |
| `AB` | Capace, ma non disponibile |
| `BB` | Né capace né disponibile |

Per ogni quadrante l'oggetto `QUADRANTI` contiene un testo di commento.

### La matrice

`svgMatrice()` genera al volo un SVG 300×300 con le quattro aree etichettate e un **punto blu** posizionato in proporzione ai voti (x = capacità, y = disponibilità). I colori sono letti dalle variabili CSS, quindi la matrice si adatta anche al tema scuro.

### Le leve (`statoLeve()`)

Ogni leva può essere marcata in tre modi:

- **Leva principale** (evidenziata in corallo) → il voto relativo è 0–2;
- **Da considerare** (evidenziata in verde) → il voto è 3–4;
- nessuna evidenza → voto 5 o non pertinente.

Regola applicata:

- la leva **Formazione** dipende direttamente dal voto di capacità;
- le tre leve della disponibilità (Risorse, Motivazione, Sicurezza) ricevono il livello del voto di disponibilità **solo se** quella componente è stata scelta come "più critica". Le altre restano neutre.

Se la disponibilità è ≤ 4 e non è stata indicata una componente critica (o si è scelto "Nessuna in particolare"), compare un invito a indicarla.

`aggiorna()` ridisegna tutta la sezione "La lettura" a ogni cambio di voto o di componente critica.

## Generazione del PDF

Il PDF viene creato **interamente nel browser** con la libreria [jsPDF 2.5.1](https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js) caricata da CDN.

Flusso al clic su **Scarica il PDF**:

1. **Validazione**: servono almeno collaboratore, compito, voto capacità e voto disponibilità; altrimenti un messaggio elenca cosa manca.
2. Se jsPDF non è stato caricato (es. offline) compare un messaggio di errore.
3. `logoPng()` converte il logo SVG (definito inline come `<symbol id="logo">`) in PNG passando per un `<canvas>`, per poterlo inserire nel PDF.
4. `creaPdf()` impagina un A4 verticale con:
   - intestazione con logo, titolo, collaboratore, data, compito;
   - sezione Capacità: ogni domanda con la risposta (o "-" in corsivo se vuota) e un riquadro col voto e la sua ancora;
   - sezione Disponibilità: le tre sottosezioni, il voto, la componente critica;
   - **La lettura**: la matrice ridisegnata con le primitive di jsPDF, il nome del quadrante e il commento a fianco, poi l'elenco delle leve con evidenziazione;
   - il prossimo passo e la data di rivalutazione;
   - piè di pagina con numero di pagina su ogni pagina.
5. Il file viene salvato come `autonomia-<nome-collaboratore>-<data>.pdf` (il nome è normalizzato: minuscole, senza accenti, spazi → trattini).

Dettagli tecnici:

- `spazio(h)` gestisce il salto pagina quando il contenuto supera i 280 mm.
- `pulisci()` sostituisce le virgolette tipografiche, i trattini lunghi, i puntini di sospensione e le frecce con equivalenti ASCII, ed **elimina ogni carattere fuori da Latin-1**, perché il font standard Helvetica di jsPDF non li supporta. Emoji o caratteri non latini scritti nelle risposte spariscono quindi dal PDF.

## Pulsante "Nuova scheda"

Chiede conferma (`confirm`), poi azzera stato e campi, reimposta la data a oggi, salva lo stato vuoto e torna in cima alla pagina. La scheda precedente, se non è stata scaricata in PDF, è persa.

## Aspetto e accessibilità

- **Font**: Montserrat (titoli) e Source Sans 3 (testo) da Google Fonts.
- **Palette** definita con variabili CSS su `:root`, con **tema scuro** automatico (`prefers-color-scheme`) o forzabile con `data-theme="dark"`/`"light"` sull'elemento `<html>`.
- **Responsive**: colonna max 760 px; sotto i 520 px le griglie a due colonne diventano a una e il tag nell'header sparisce.
- **Accessibilità**: le scale di voto e le chips usano `role="radiogroup"`/`role="radio"` con `aria-checked`; il messaggio di errore ha `role="status"`; la matrice SVG ha un `aria-label` descrittivo.
- I testi dell'utente vengono inseriti con `textContent` (mai come HTML), quindi non c'è rischio di iniezione di codice.

## Dipendenze esterne

| Risorsa | Uso | Se manca |
|---|---|---|
| Google Fonts | Tipografia | Si usano i font di sistema |
| jsPDF 2.5.1 (cdnjs) | Creazione del PDF | La pagina funziona, ma il PDF non si genera (compare un messaggio) |

## Note per chi mantiene il file

- Domande, ancore, leve e testi dei quadranti sono tutti in costanti in cima allo script (`DOMANDE`, `ANCORE`, `LEVE`, `QUADRANTI`, `CRITICHE`): per modificare i contenuti basta intervenire lì.
- La soglia basso/alto (3) è scritta in `quadrante()`; quella delle leve (≤2 principale, ≤4 da considerare) in `statoLeve()`.
- Cambiando la struttura di `stato` conviene cambiare anche la chiave `CHIAVE` (es. `-v2`), altrimenti verrebbero caricati dati vecchi incompatibili.
- `window.__test` espone `stato`, `creaPdf` e `logoPng`: è un gancio per test automatici, non serve all'utente.
- Nel PDF, la frase "ancora" accanto al voto è allineata a destra con larghezza massima `W - 70` mm: le ancore più lunghe potrebbero andare a capo e uscire dal riquadro grigio alto 11 mm. Vale la pena controllarlo su un PDF reale.
