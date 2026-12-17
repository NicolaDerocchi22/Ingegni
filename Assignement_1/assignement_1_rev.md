# `assignement_1_rev.html` — La scheda dell'autonomia (revisione)

Riscrittura da zero di `assignement_1.html`, che resta invariato. Le funzioni sono le stesse, con un aspetto allineato all'identità visiva ingegni e un codice organizzato per essere facile da mantenere.

Chi la usa: un **partecipante al corso**, che la compila come compito su un proprio collaboratore e consegna il PDF che ne risulta.

---

## Cosa fa

La pagina guida il partecipante nella **valutazione dell'autonomia di un collaboratore su un compito specifico**:

1. **Il collaboratore e il compito**: nome o iniziali del collaboratore, descrizione del compito, nome di chi compila (facoltativo), data della valutazione (precompilata con oggi).
2. **Capacità**: 4 domande guida e un voto da 0 a 5.
3. **Disponibilità**: 10 domande guida divise nelle tre componenti (Risorse, Motivazione, Sicurezza), un voto complessivo da 0 a 5 e la scelta della componente più critica.
4. **La lettura**, generata automaticamente: matrice capacità × disponibilità con la posizione del collaboratore, nome e commento del quadrante, leve da usare.
5. **Il prossimo passo**: l'azione concreta e la data della prossima valutazione.
6. **Scarica la scheda**: indica che cosa manca ancora, scarica il PDF da consegnare, permette di iniziare una nuova scheda.

### Il modello

```
Autonomia (rispetto a un compito) = Capacità + Disponibilità
                                               ├── Risorse
                                               ├── Motivazione
                                               └── Sicurezza
```

| Carenza | Leva |
|---|---|
| Capacità | Formazione |
| Risorse | Risorse |
| Motivazione | Incentivi positivi o negativi / Significato |
| Sicurezza | Coaching, mentoring |

### Regole di lettura (identiche all'originale)

- **Quadrante**: ogni voto si legge come basso (0–2) o alto (3–5). Le combinazioni danno *Capace e disponibile*, *Disponibile ma non ancora capace*, *Capace ma non disponibile*, *Né capace né disponibile*.
- **Leve**: un voto da 0 a 2 rende la leva **principale**, un voto da 3 a 4 la rende **da considerare**, un 5 nessuna delle due.
  - La *Formazione* segue il voto di capacità.
  - Le leve della disponibilità seguono il voto di disponibilità, ma si attiva **solo** quella della componente indicata come più critica.
  - Se la disponibilità è ≤ 4 e non è stata indicata una componente critica (o è stato scelto "Nessuna in particolare"), la pagina invita a indicarla.
- **PDF**: si scarica solo quando ci sono collaboratore, compito, voto sulla capacità e voto sulla disponibilità. Le risposte alle domande non sono obbligatorie: servono a ragionare.

---

## Come è fatto il file

È ancora **un unico file HTML**, senza passaggi di compilazione: si apre con un doppio clic o si pubblica così com'è. Al suo interno le parti sono separate e numerate.

### CSS (dentro `<style>`)

| Sezione | Contenuto |
|---|---|
| 1. Colori | Tutti i colori come variabili CSS su `:root`, con le varianti per il tema scuro e l'intensità delle tinte della matrice |
| 2. Base e tipografia | Font, titoli, contenitore |
| 3. Intestazione e piè di pagina | Logo, etichetta del modulo |
| 4. Introduzione e modello | Testo introduttivo e schema "Capacità + Disponibilità" |
| 5. Schede e campi | Card delle sezioni, campi di testo, domande |
| 6. Voto e componente critica | Scale 0–5, scelta della componente, il "punto del collaboratore" |
| 7. La lettura | Matrice con i colori dei quadranti (`.q-AA`, `.q-BA`…), quadrante, leve |
| 8. Consegna | Riepilogo di ciò che manca, pulsanti, messaggi |
| 9. Schermi piccoli | Adattamenti sotto i 640 px |

### JavaScript (due `<script>` in fondo al body)

1. **Logo**: `window.LOGO_INGEGNI = { src, larghezza, altezza }`, cioè il logo incorporato come PNG in base64 (vedi più avanti).
2. **Applicazione**, divisa in sezioni:

| Sezione | Cosa contiene | Quando modificarla |
|---|---|---|
| 1. Contenuti | `DOMANDE_CAPACITA`, `COMPONENTI` (con le loro domande), `ANCORE`, `LEVE`, `QUADRANTI`, `ETICHETTE_MATRICE`, soglie (`SOGLIA_ALTO`, `livelloLeva`) | Per cambiare **testi, domande o regole**. Quasi sempre si interviene solo qui |
| 2. Stato e salvataggio | `statoVuoto`, `carica`, `salva` | Se cambia la struttura dei dati |
| 3. Regole di lettura | `quadrante`, `statoLeve`, `serveComponenteCritica`, `mancanti`: funzioni pure, usate sia dalla pagina sia dal PDF | Se cambia la logica di valutazione |
| 4. Interfaccia | Costruzione dei campi da configurazione, `aggiorna`, matrice SVG, riepilogo di ciò che manca | Se cambia l'aspetto o il comportamento della pagina |
| 5. PDF | `creaPdf` e le sue funzioni di supporto | Se cambia il documento da consegnare |
| 6. Utilità | Date, slug del nome file, `testo()` | Raramente |
| 7. Pulsanti e avvio | Gestori di "Scarica il PDF" e "Nuova scheda", avvio | Raramente |

### Flusso dei dati

```
input dell'utente ──► stato (oggetto unico) ──► salva() in localStorage
                                    │
                                    └──► aggiorna() ──► voti, ancore, lettura, riepilogo di ciò che manca
                                    └──► creaPdf()  (stesse regole della sezione 3)
```

Lo stato ha la forma `{ campi: {...}, capacita, disponibilita, critica }`. `campi` contiene ogni testo: la chiave è l'attributo `data-campo` del campo, oppure l'id della domanda (`c1`…`s3`).

---

## Decisioni prese

### Aspetto: la direzione

La pagina è passata per una revisione di design ("unslop"), che ha tolto i segni tipici delle interfacce generate in automatico e ha dato alla pagina un carattere suo. Le sezioni, il loro ordine e i contenuti non sono cambiati. La direzione scelta:

- **Prodotto**: la scheda con cui il partecipante a un corso di management valuta l'autonomia di un collaboratore su un compito e consegna il PDF.
- **Carattere**: riflessivo, ordinato, caldo.
- **Mondo**: il quaderno di lavoro dell'aula di formazione, cioè carta, esercizi numerati, la matrice disegnata alla lavagna.
- **Momento di colore**: la matrice della lettura. È l'unico punto davvero colorato della pagina, e i colori hanno un significato (vedi sotto).
- **Firma**: il *punto del collaboratore*, un pallino blu che segna la sua posizione nella matrice e compare accanto al voto scelto, nel riepilogo del punteggio e nel PDF.

### Aspetto: le regole
- **Palette** presa da `palette.png` (valori letti dai pixel) e mantenuta: blu `#286182`, verde `#67947D`, corallo `#EEA089`, rosa antico `#BB8F86`, sabbia `#E6DBC9`, blu dei titoli `#003E58`.
- **Ogni colore ha un ruolo**:
  - **blu**: l'unico accento dell'interfaccia (bottone principale, voto scelto, punto del collaboratore, focus);
  - **verde, sabbia, corallo, rosa antico**: un colore per quadrante della matrice. Verde = *Capace e disponibile*, sabbia = *Disponibile, ma non ancora capace*, corallo = *Capace, ma non disponibile*, rosa antico = *Né capace né disponibile*. Il quadrante in cui cade il collaboratore ha una tinta più piena (55%) degli altri (20%);
  - **corallo e rosa antico** indicano anche lo stato delle leve: pallino corallo = *Leva principale*, pallino rosa = *Da considerare*;
  - **#003E58** è il colore dei titoli.
- **Superfici neutre calde** (carta `#F7F4EE`, schede bianche, `#F2EDE5` per gli elementi selezionati) e tre ruoli di testo: principale, secondario, attenuato. Le linee sono sottili e trasparenti (testo al 10%).
- **Varianti per il contrasto**: corallo, verde e rosa antico sono troppo chiari per il testo piccolo. Quando diventano testo si usa la variante `-testo`, più scura (`#A9573E`, `#456B57`, `#85594F`).
- **Tipografia**: Montserrat per i titoli (è il font della palette) a peso 500, solo il titolo principale a 600; Source Sans 3 per il testo, a 400–600. Niente maiuscole spaziate, niente corsivi. Le cifre dei voti sono tabulari.
- **Forme**: raggio 8 px per campi e voti, 10 per i bottoni, 12 per i riquadri interni, 16 per le schede. Niente più forme "a pillola".
- **Spaziature** su una griglia di 4 px: 32 di padding nelle schede (20 da telefono), 24 tra le schede, 20 tra i campi, 8 tra etichetta e campo.
- **Movimento**: solo transizioni di colore e bordo (150 ms, curva unica `cubic-bezier(.22,1,.36,1)`) e una leggera pressione sul bottone. Nessuna animazione in loop.
- **Tema scuro** con superfici calde scure e le stesse tinte della matrice, meno intense. Un solo blocco `@media (prefers-color-scheme: dark)` ridefinisce le variabili; il logo diventa bianco con un filtro CSS.
- Uno **schema del modello** nell'introduzione e le indicazioni "0–2 basso / 3–5 alto" sotto ogni scala rendono esplicita la regola di lettura a chi compila.

### Cosa ha tolto la revisione di design
| Prima | Dopo |
|---|---|
| Etichette maiuscole spaziate ("ASSIGNMENT · AUTONOMIA", assi e quadranti della matrice, "LEVA PRINCIPALE") | Maiuscole solo dove servono |
| Titoli a peso 700–800 | Gerarchia data da dimensione e colore, pesi 500–600 |
| Sei cerchi blu numerati, box sabbia del voto, riquadro corallo delle mancanze, leve su fondo colorato: l'accento era ovunque | Numeri di sezione grigi, voto separato da una linea, riepilogo neutro con un pallino di stato, leve come elenco con pallino colorato |
| Bottoni, componenti e badge "a pillola" | Raggi proporzionati alla dimensione |
| Spaziature casuali (11, 14, 15, 18, 22, 26 px) | Griglia di 4 px |
| Striscia decorativa a cinque colori in cima | Rimossa: i colori della palette ora stanno nella matrice, dove hanno un significato |
| Matrice piccola e grigia, etichette di 9,5 px | Matrice di 300 px con i quadranti colorati, etichette di 13 px, punto del collaboratore con alone |
| Corsivo per i testi vuoti | Colore attenuato |
| Punto finale su etichette e messaggi brevi | Tolto |

Il PDF segue le stesse regole: titoli di sezione numerati senza maiuscole, matrice con i colori dei quadranti, leve come elenco con pallino e dicitura colorata.

### Logo
- È `logo.png` della cartella, **ritagliato dei margini trasparenti** e ridotto a 800×217 px (circa 27 KB), poi **incorporato nel file** come data URI base64.
- Il motivo: la pagina deve funzionare anche aperta come file singolo (ad esempio scaricata dalla piattaforma del corso), e jsPDF deve poter inserire il logo nel PDF. Un'immagine esterna aperta da `file://` "sporca" il canvas e impedirebbe di metterla nel PDF.
- Il logo sta in un `<script>` dedicato, separato dal codice, così la stringa lunga non intralcia la lettura.
- **Per sostituirlo**: convertire il nuovo PNG in base64 e incollarlo in `LOGO_INGEGNI.src`, aggiornando `larghezza` e `altezza`. In PowerShell:
  ```powershell
  [Convert]::ToBase64String([IO.File]::ReadAllBytes("logo-nuovo.png")) | Set-Clipboard
  ```

### Struttura e codice
- **Contenuti separati dalla logica**: tutti i testi stanno in costanti in cima allo script. Domande, componenti e pulsanti di voto vengono generati da lì, quindi aggiungere una domanda significa aggiungere una riga.
- **Regole in funzioni pure** (sezione 3): pagina e PDF usano le stesse funzioni, quindi non possono divergere.
- **JavaScript moderno** (`const`/`let`, funzioni freccia, template string), supportato da tutti i browser attuali. Nessun framework, nessuna compilazione.
- **Veri radio button** per voti e componente critica, al posto dei `<button role="radio">` dell'originale: la navigazione con le frecce, la lettura con lo screen reader e il raggruppamento in `fieldset`/`legend` funzionano senza codice aggiuntivo.
- **Matrice SVG stilizzata via CSS** (classi `m-quad`, `q-AA`…, `m-punto`), al posto dei colori letti con `getComputedStyle`: segue il tema da sola. Gli angoli arrotondati si ottengono con un `clipPath`; l'intensità delle tinte è nelle variabili `--tinta-quadrante` e `--tinta-attivo`.
- **Sicurezza**: il testo scritto dall'utente entra nella pagina solo con `textContent`. `innerHTML` è usato solo per la lettura, che contiene testi fissi e numeri.
- **Caricamento difensivo**: `carica()` accetta dal `localStorage` solo stringhe, voti interi da 0 a 5 e componenti valide. Dati corrotti non rompono la pagina.

### Funzioni nuove o cambiate rispetto all'originale
| Cambiamento | Perché |
|---|---|
| Campo **"Il tuo nome"** (facoltativo), che nel PDF compare come "Compilata da" | La scheda è un compito da consegnare: il PDF deve dire chi l'ha compilata. È facoltativo per non bloccare chi preferisce non indicarlo |
| **Riepilogo sempre visibile** di ciò che manca, con link al campo | Prima l'elenco compariva solo cliccando il pulsante; ora chi compila sa in anticipo che cosa serve per la consegna |
| Cliccando "Scarica il PDF" con campi mancanti, il cursore va al **primo campo mancante** | Meno ricerca per chi compila |
| **"Nuova scheda" conserva il nome di chi compila** | Il partecipante può compilare più schede di seguito senza riscriverlo |
| Componente critica **non più deselezionabile** cliccandola di nuovo | Con i radio button nativi non si può deselezionare; la stessa scelta si fa con "Nessuna in particolare", come già previsto |
| Rimosso `window.__test` | Era un gancio per i test, non serviva all'utente |

La chiave di salvataggio è la stessa (`ingegni-scheda-autonomia-v1`) e lo stato ha la stessa forma: una scheda iniziata con la versione originale viene ritrovata dalla revisione, se aperta dallo stesso indirizzo.

### PDF
- Generato nel browser con **jsPDF 2.5.1** da cdnjs, come nell'originale. Font Helvetica, A4, misure in mm.
- Impaginazione: intestazione con logo, tabella dei dati (collaboratore, compito, data, compilata da), poi le sezioni numerate Capacità, Disponibilità, Lettura (matrice disegnata con primitive vettoriali, con gli stessi colori della pagina), Leve, Prossimo passo. Piè di pagina con linea, dicitura e numero di pagina su ogni pagina.
- jsPDF non gestisce la trasparenza in modo semplice: le tinte dei quadranti sono calcolate mescolando il colore della palette con il bianco (funzione `tinta`), con la stessa intensità usata nella pagina.
- **Corretto** un difetto dell'originale: la frase descrittiva del voto era allineata a destra nella stessa riga del voto e, se lunga, poteva uscire dal riquadro. Ora sta sotto il voto, e il riquadro si allunga in base al testo.
- `pulisci()` converte la punteggiatura tipografica in ASCII e rimuove i caratteri fuori da Latin-1, che Helvetica non sa disegnare (es. emoji). Poi elimina gli spazi doppi e gli spazi prima della punteggiatura lasciati dai caratteri rimossi.
- Le risposte vuote compaiono come "Nessuna risposta" in corsivo grigio.
- Nome del file: `autonomia-<collaboratore>-<data>.pdf`.

---

## Verifiche fatte

Ho caricato la pagina da un server locale in Chrome e controllato:
- la costruzione di domande, scale e scelte e il logo nell'intestazione;
- la compilazione completa: lettura con capacità 4 e disponibilità 2 → *Capace, ma non disponibile*, Formazione "da considerare", Motivazione (componente critica) "leva principale", le altre leve neutre;
- il riepilogo di ciò che manca, sia con la scheda vuota sia con la scheda completa;
- il salvataggio e il ripristino dopo il ricaricamento (voti, componente critica, testi);
- dopo la revisione di design: tema chiaro (forzato togliendo le regole del tema scuro), tema scuro, larghezza da telefono (375 px, in un riquadro della pagina: nessuno scorrimento orizzontale, matrice e leve leggibili);
- il PDF, visualizzato in anteprima nel browser senza scaricarlo: 3 pagine, logo, matrice a colori, leve, emoji rimosse.

Non ho controllato l'aspetto su un telefono reale e il pulsante "Nuova scheda", che apre una finestra di conferma del browser.

## Dipendenze esterne

| Risorsa | Uso | Senza connessione |
|---|---|---|
| Google Fonts | Tipografia | Si usano i font di sistema |
| jsPDF 2.5.1 (cdnjs) | Creazione del PDF | La pagina funziona, ma il PDF no: compare un messaggio, e i dati restano |

## Come modificare i casi più comuni

- **Cambiare o aggiungere una domanda**: modificare `DOMANDE_CAPACITA` o le `domande` di una voce di `COMPONENTI`. L'`id` deve essere unico e non va cambiato per le domande esistenti, perché è la chiave con cui la risposta è salvata.
- **Cambiare la soglia basso/alto**: `SOGLIA_ALTO`, e aggiornare le etichette "0–2 · basso / 3–5 · alto" nell'HTML.
- **Cambiare quando una leva è principale**: la funzione `livelloLeva`.
- **Cambiare un colore**: le variabili in `:root` (sezione 1 del CSS) e, per il PDF, `PDF_COLORI`. I colori dei quadranti sono nelle classi `.q-AA`, `.q-BA`, `.q-AB`, `.q-BB` (sezione 7 del CSS) e in `PDF_COLORI.quadranti`.
- **Cambiare la struttura dei dati salvati**: passare `CHIAVE_ARCHIVIO` a `-v2`, così le schede vecchie non vengono lette con il formato sbagliato.
