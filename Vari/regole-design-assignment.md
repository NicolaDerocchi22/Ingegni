# Regole di design per gli assignment ingegni

Questo documento fissa le regole visive, di scrittura e tecniche che tutte le pagine assignment devono seguire, perché sembrino parte dello stesso corso.

**Implementazione di riferimento**: `assignement_1_rev.html` (La scheda dell'autonomia). Quando una regola non basta, si guarda come è fatta lì. Il modo più semplice per iniziare un nuovo assignment è copiare quel file e sostituire i contenuti.

---

## 1. Principi

1. **È un quaderno di lavoro, non un'app.** Chi compila è un partecipante al corso che svolge un esercizio. La pagina deve essere calma, leggibile a lungo e ordinata come un eserciziario: sezioni numerate, domande chiare, spazio per scrivere.
2. **Interfaccia neutra, un solo momento di colore.** Superfici, testi e controlli restano neutri; il blu è l'unico accento. I colori pieni della palette compaiono in **un solo punto**: il risultato dell'esercizio (nella scheda dell'autonomia è la matrice della lettura). Ogni colore lì ha un significato.
3. **Il risultato è il PDF.** Ogni assignment termina con un documento da consegnare. La pagina indica sempre che cosa manca per poterlo scaricare, e il PDF segue le stesse regole visive della pagina.
4. **Un file, nessun server.** Ogni assignment è un unico file HTML che funziona aperto con un doppio clic: i dati restano nel browser e il logo è incorporato nel file.
5. **I contenuti stanno separati dal codice.** Domande, testi e regole di valutazione vivono in costanti in cima allo script, così chi gestisce il corso li può cambiare senza toccare la logica.

Il carattere da trasmettere: **riflessivo, ordinato, caldo**.

---

## 2. Colori

### Palette del brand (da `palette.png`)

| Nome        | Valore    | Ruolo                                |
| ----------- | --------- | ------------------------------------ |
| Blu         | `#286182` | **Unico accento dell'interfaccia**   |
| Blu titoli  | `#003E58` | Titoli                               |
| Verde       | `#67947D` | Momento di colore / stato positivo   |
| Corallo     | `#EEA089` | Momento di colore / attenzione       |
| Rosa antico | `#BB8F86` | Momento di colore / stato intermedio |
| Sabbia      | `#E6DBC9` | Momento di colore / categoria neutra |

### Regole d'uso

- **Il blu** si usa solo per: il bottone principale, l'elemento selezionato (voto, scelta), il "punto" che segna la posizione dell'utente o del soggetto valutato, il focus da tastiera e i link. Mai per decorare.
- **Verde, corallo, rosa antico e sabbia** si usano solo nel momento di colore e negli indicatori di stato collegati, come pallini di 8 px accanto a una dicitura. A ogni colore corrisponde un significato fisso dentro l'assignment, e il significato va scritto nel codice (commento) e nella documentazione.
- Significati consigliati, da mantenere uguali tra un assignment e l'altro:
  - verde = situazione positiva o completa;
  - corallo = priorità o urgenza (es. "Leva principale", "Manca…");
  - rosa antico = livello intermedio (es. "Da considerare");
  - sabbia = categoria neutra.
- **Mai** usare colori pieni come sfondo di schede, sezioni o bottoni secondari. Niente gradienti, ombre colorate, bagliori o strisce decorative.
- **Testo colorato**: corallo, verde e rosa antico sono troppo chiari per il testo su bianco. Quando diventano testo si usano le varianti `-testo`.

### Variabili CSS (da copiare così)

```css
:root {
  --blu: #286182;
  --blu-hover: #1f4f6b;
  --su-blu: #ffffff;
  --blu-alone: rgba(40, 97, 130, 0.16);
  --verde: #67947d;
  --corallo: #eea089;
  --rosa: #bb8f86;
  --sabbia: #e6dbc9;
  --verde-testo: #456b57;
  --corallo-testo: #a9573e;
  --rosa-testo: #85594f;

  --carta: #f7f4ee; /* sfondo della pagina */
  --superficie: #ffffff; /* schede */
  --rialzo: #f2ede5; /* elementi selezionati, riquadri interni */
  --titoli: #003e58;
  --testo: #1f2a30;
  --testo-2: #58616a;
  --muto: #6e757b;
  --linea: rgba(31, 42, 48, 0.1);
  --linea-forte: rgba(31, 42, 48, 0.2);
  --ombra: 0 1px 2px rgba(31, 42, 48, 0.04);
  --curva: cubic-bezier(0.22, 1, 0.36, 1);
}
@media (prefers-color-scheme: dark) {
  :root {
    --blu: #8fb9d4;
    --blu-hover: #a9cae0;
    --su-blu: #161513;
    --blu-alone: rgba(143, 185, 212, 0.22);
    --verde-testo: #9acbb0;
    --corallo-testo: #f2b39f;
    --rosa-testo: #d7b3ab;
    --carta: #161513;
    --superficie: #1c1a18;
    --rialzo: #262421;
    --titoli: #efe9de;
    --testo: #efe9de;
    --testo-2: #aaa398;
    --muto: #8f887e;
    --linea: rgba(239, 233, 222, 0.09);
    --linea-forte: rgba(239, 233, 222, 0.18);
    --ombra: none;
  }
  .logo {
    filter: brightness(0) invert(1);
  }
}
```

- **Tre ruoli di testo**: `--testo` (principale), `--testo-2` (secondario: descrizioni, commenti), `--muto` (meta: note, numeri di sezione, segnaposto). Non introdurne altri.
- Nel codice si usano **solo variabili**, mai valori esadecimali sparsi. Unica eccezione: le costanti RGB del PDF (vedi §9).
- **Tema scuro**: obbligatorio, con un solo blocco `@media` che ridefinisce le variabili. Le tinte del momento di colore restano le stesse, con un'intensità più bassa.

---

## 3. Tipografia

| Uso                                            | Font                       | Dimensione / interlinea                              | Peso    |
| ---------------------------------------------- | -------------------------- | ---------------------------------------------------- | ------- |
| Titolo della pagina (h1)                       | Montserrat                 | 40 px / 1.15 (32 px da telefono), spaziatura -0.02em | 600     |
| Titolo di sezione (h2)                         | Montserrat                 | 20 px / 1.3                                          | 500     |
| Sottotitolo, legenda di un voto (h3, legend)   | Montserrat                 | 17 px / 1.4                                          | 500     |
| Risultato in evidenza (es. nome del quadrante) | Montserrat                 | 24 px / 1.25                                         | 600     |
| Testo introduttivo                             | Source Sans 3              | 18 px / 1.6, `--testo-2`, max 640 px di larghezza    | 400     |
| Testo, campi                                   | Source Sans 3              | 17 px / 1.6 (campi 16 px)                            | 400     |
| Etichette dei campi, domande                   | Source Sans 3              | 17 px / 1.45                                         | 500     |
| Note, meta, numeri di sezione                  | Source Sans 3 / Montserrat | 14–15 px                                             | 400–500 |

```html
<link
  href="https://fonts.googleapis.com/css2?family=Montserrat:wght@500;600&family=Source+Sans+3:wght@400;500;600&display=swap"
  rel="stylesheet"
/>
```

- La gerarchia nasce da **dimensione e colore**, non dal peso. Pesi ammessi: 400, 500, 600. Mai 700–900.
- **Niente maiuscole spaziate** (`text-transform: uppercase` + `letter-spacing`) per etichette, badge, assi o sopratitoli. Si scrive con le maiuscole normali: "Team management · Assignment", non "TEAM MANAGEMENT · ASSIGNMENT".
- **Niente corsivo** per enfasi o per i testi vuoti: si usa il colore `--muto`.
- Numeri, voti e punteggi con `font-variant-numeric: tabular-nums` (classe `.cifre`).
- Spaziatura negativa tra le lettere solo sul titolo h1.

---

## 4. Spaziature e forme

### Griglia di 4 px

Ogni margine, padding, distanza o altezza fissa è un multiplo di 4. Valori di riferimento:

| Dove                                                    | Valore                                                     |
| ------------------------------------------------------- | ---------------------------------------------------------- |
| Margine laterale della pagina                           | 24 px (16 da telefono)                                     |
| Larghezza massima del contenuto                         | 1120 px (uguale in tutti gli assignment)                   |
| Padding delle schede                                    | 32 px (24×20 da telefono)                                  |
| Tra una scheda e la successiva                          | 24 px                                                      |
| Tra titolo di sezione e contenuto                       | 24 px                                                      |
| Tra un campo e il successivo                            | 20 px                                                      |
| Tra etichetta e campo                                   | 8 px                                                       |
| Tra blocchi interni a una scheda (es. componenti, voto) | 32 px, con una linea `--linea` sopra e 24 px dopo la linea |
| Tra elementi di una scala o di una scelta               | 8 px (4 da telefono)                                       |
| Introduzione                                            | 56 px sopra (40 da telefono)                               |

Elementi uguali hanno misure uguali: tutte le schede lo stesso padding, tutti i bottoni di una scala la stessa altezza.

### Raggi

| Elemento                                | Raggio |
| --------------------------------------- | ------ |
| Etichette piccole, campioni di colore   | 4–6 px |
| Campi di testo, bottoni di voto, scelte | 8 px   |
| Bottoni d'azione                        | 10 px  |
| Riquadri interni (riepilogo, tessere)   | 12 px  |
| Schede                                  | 16 px  |

Niente forme "a pillola" (`border-radius: 999px`) per bottoni o scelte. Sono ammesse solo per i pallini di stato.

### Profondità

Le schede hanno un bordo `--linea` e al massimo l'ombra `--ombra`. Nel tema scuro niente ombre: la profondità viene dai passaggi di superficie (`--carta` → `--superficie` → `--rialzo`).

---

## 5. Struttura della pagina

Ordine fisso per ogni assignment:

1. **Intestazione** (64 px, sfondo `--superficie`, linea sotto): logo a sinistra (24 px di altezza), a destra il nome del modulo in `--muto` 14 px (es. "Team management · Assignment"). Il nome del modulo si nasconde sotto i 640 px.
2. **Introduzione**: sopratitolo in `--verde-testo` 15 px peso 500 ("Assignment · <tema>"), h1, uno o due paragrafi di testo introduttivo, e se aiuta uno schema del modello con tessere (bordo `--linea`, raggio 12).
3. **Sezioni numerate**: una scheda (`.scheda`) per ogni passo dell'esercizio. Intestazione con il numero in `--muto` Montserrat 20 px in una colonna di 32 px, il titolo h2 e una descrizione facoltativa in `--testo-2`, allineata al titolo.
4. **Sezione del risultato**: il momento di colore (vedi §7).
5. **Sezione di consegna**, sempre l'ultima: riepilogo di ciò che manca, bottone "Scarica il PDF", bottone secondario (es. "Nuova scheda"), nota sulla privacy in `--muto`.
6. **Piè di pagina**: logo piccolo (16 px) e "Training per lo sviluppo manageriale".

Per assignment a più passi (come il manifesto di `assignement_2.html`) valgono le stesse schede e regole. La navigazione tra i passi usa un bottone principale ("Avanti") e uno secondario ("Indietro"), e la mappa dei passi segue le regole del momento di colore solo se mostra il risultato.

---

## 6. Componenti

| Componente                     | Regole                                                                                                                                                                                                                                                                                                   |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Campo di testo / area**      | Sfondo `--superficie`, bordo 1 px `--linea-forte`, raggio 8, padding 10×12, 16 px. Focus: bordo `--blu` e anello `0 0 0 3px var(--blu-alone)`. Le aree di testo partono da 80 px di altezza e si allungano in verticale.                                                                                 |
| **Etichetta facoltativa**      | Dopo l'etichetta, `<span class="facoltativo">· facoltativo</span>` in `--muto` 15 px.                                                                                                                                                                                                                    |
| **Scala di voto**              | Veri `<input type="radio">` dentro `<fieldset>` + `<legend>`, nascosti visivamente sopra uno `<span>` che li disegna. Bottoni alti 48 px, Montserrat 18 px a cifre tabulari, raggio 8. Selezionato: sfondo `--blu`, testo `--su-blu`. Sotto, gli estremi in `--muto` 14 px (es. "0–2 basso / 3–5 alto"). |
| **Descrizione del voto**       | Dopo la scelta: pallino blu + "**N su 5** · descrizione".                                                                                                                                                                                                                                                |
| **Scelta tra opzioni**         | Radio nativi, alti 40 px, padding 0×16, raggio 8. Selezionata: sfondo `--rialzo`, bordo `--blu`, testo `--titoli`. Per "nessuna scelta" si aggiunge un'opzione esplicita ("Nessuna in particolare"), non si deseleziona.                                                                                 |
| **Bottone principale**         | 48 px di altezza, padding 0×24, raggio 10, Source Sans 16 px peso 600, sfondo `--blu`, hover `--blu-hover`, pressione `scale(.98)`. Uno solo per sezione.                                                                                                                                                |
| **Bottone secondario**         | Come il principale, con sfondo `--superficie`, bordo `--linea-forte` e testo `--testo`; hover `--rialzo`.                                                                                                                                                                                                |
| **Riepilogo di ciò che manca** | Riquadro `--rialzo`, raggio 12, padding 16×20. Titolo con un pallino di 8 px (corallo se manca qualcosa, verde se è tutto pronto). Ogni mancanza è un link che porta il focus sul campo.                                                                                                                 |
| **Elenco di stati** (es. leve) | Righe separate da linee `--linea`, padding verticale 12. Gli elementi attivi hanno il testo in `--testo` peso 600, gli inattivi in `--testo-2`. Lo stato è a destra: pallino colorato di 8 px + dicitura nella variante `-testo`. Niente badge pieni.                                                    |
| **Il punto** (firma)           | Pallino blu di 10 px con anello: `.punto`. Segna sempre "dove sta il soggetto valutato", nella pagina e nel PDF, e non si usa per altro.                                                                                                                                                                 |
| **Messaggio d'errore**         | Testo `--corallo-testo` 16 px, `role="alert"`, senza riquadro.                                                                                                                                                                                                                                           |

Niente emoji e niente icone decorative. Se in futuro servissero icone: un solo set (lucide), 16–18 px, tratto 1.5, colore del testo che accompagnano.

---

## 7. Il momento di colore

Ogni assignment ha **un solo** elemento ricco: la rappresentazione del risultato. Nella scheda dell'autonomia è la matrice 2×2; in altri assignment può essere uno schema, una mappa o un grafico.

- È l'unico punto in cui verde, corallo, rosa antico e sabbia si usano come superficie.
- Ogni colore indica una categoria, e la corrispondenza è dichiarata nel CSS (es. classi `.q-AA`, `.q-BA`…) e nella documentazione.
- Le categorie non attive hanno una tinta leggera (opacità 0.20 in chiaro, 0.16 in scuro). Quella attiva ha una tinta piena (0.55 in chiaro, 0.42 in scuro) ed etichetta in peso 600.
- La posizione del soggetto si segna con **il punto** (blu, anello `--superficie`, alone blu al 18%).
- Accanto al grafico: punteggio in `--testo-2` con il punto, nome del risultato in Montserrat 24 px peso 600 con un campione di colore di 16 px, commento in `--testo-2`.
- Va disegnato in SVG inline stilizzato con le classi CSS, così segue il tema da solo. Etichette di almeno 13 px.

---

## 8. Scrittura

- Si scrive in **italiano**, dando del **tu** a chi compila.
- **Titoli, etichette, bottoni e messaggi brevi senza punto finale**. Il punto resta solo nei paragrafi di più frasi e nelle descrizioni dei voti.
- Niente punti esclamativi, niente enfasi commerciale.
- I bottoni dicono che cosa fanno: "Scarica il PDF", "Nuova scheda", "Avanti".
- I segnaposto dei campi aiutano a rispondere bene, senza ripetere l'etichetta. Esempio: "Descrivilo in modo specifico: la stessa persona può essere autonoma su un compito e non su un altro".
- Le mancanze si scrivono come "Manca il compito", "Manca il voto sulla capacità".
- Si usano le virgolette e gli apostrofi tipografici (’ « ») nella pagina; il PDF li converte da solo.
- In ogni pagina compare la nota sulla privacy: "I dati restano su questo dispositivo: la pagina li conserva nel browser e non li invia a nessuno."

---

## 9. PDF

- Generato nel browser con **jsPDF 2.5.1** da cdnjs, formato A4, mm, font Helvetica.
- Margini di 18 mm. Salto pagina automatico sotto i 274 mm. Piè di pagina a 284–289 mm con linea, "ingegni · Training per lo sviluppo manageriale" e numero "n / totale".
- **Intestazione**: logo largo 30 mm, a destra il nome del modulo in grigio 9 pt, titolo dell'assignment 20 pt in grassetto `#003E58`, poi una tabella etichetta/valore (etichette in grigio, valori in testo principale).
- **Sezioni**: linea sottile, numero della sezione in grigio e titolo 13 pt in grassetto `#003E58`. Niente maiuscole.
- **Risposte vuote**: "Nessuna risposta" in grigio, senza corsivo.
- **Momento di colore**: ridisegnato con le primitive vettoriali, con gli stessi colori della pagina. Le tinte trasparenti si ottengono mescolando il colore con il bianco (funzione `tinta`).
- Colori del PDF in una sola costante `PDF_COLORI` (RGB), allineata alle variabili CSS.
- Il testo passa sempre da `pulisci()`, che converte la punteggiatura tipografica e toglie i caratteri che Helvetica non sa disegnare (emoji, alfabeti non latini).
- Nome del file: `<assignment>-<soggetto>-<data>.pdf`, senza accenti né spazi.
- Si scarica solo quando i campi essenziali sono compilati. Le risposte alle domande guida restano facoltative, salvo motivi didattici.

---

## 10. Struttura tecnica

### File

- Un solo file `.html` con CSS e JavaScript inline. Nessun framework e nessuna compilazione.
- Dipendenze esterne ammesse: Google Fonts e jsPDF 2.5.1 da cdnjs, a versione fissa.
- **Logo**: `logo.png` ritagliato dei margini (800×217 px) e incorporato in base64 in uno `<script>` dedicato, separato dal codice:
  ```html
  <script>
    window.LOGO_INGEGNI = {
      src: 'data:image/png;base64,…',
      larghezza: 800,
      altezza: 217,
    };
  </script>
  ```
  Nella pagina lo si usa con `<img class="logo" data-logo alt="ingegni">`.

### CSS, in sezioni numerate e sempre in quest'ordine

1. Colori · 2. Base e tipografia · 3. Intestazione e piè di pagina · 4. Introduzione · 5. Schede e campi · 6. Controlli specifici dell'assignment · 7. Momento di colore · 8. Consegna · 9. Schermi piccoli (`max-width: 640px`)

### JavaScript, in sezioni numerate e sempre in quest'ordine

1. **Contenuti**: costanti con tutti i testi, le domande e le regole (soglie, livelli). Ogni domanda ha un `id` stabile, che è la chiave con cui la risposta viene salvata.
2. **Stato e salvataggio**: un unico oggetto `stato`, salvato in `localStorage` con chiave `ingegni-<nome-assignment>-v1`. `carica()` controlla tipo e valori di ciò che legge.
3. **Regole**: funzioni pure, usate sia dalla pagina sia dal PDF (es. `quadrante`, `mancanti`).
4. **Interfaccia**: campi generati dai contenuti, `aggiorna()` per ridisegnare.
5. **PDF**: `creaPdf()` e le sue funzioni di supporto.
6. **Utilità**: date, slug, ecc.
7. **Pulsanti e avvio**.

### Convenzioni

- Nomi di variabili, funzioni e classi CSS in **italiano**, come nel resto del progetto.
- I campi di testo si collegano allo stato con l'attributo `data-campo="<chiave>"`.
- Il testo scritto dall'utente entra nella pagina solo con `textContent`. `innerHTML` è ammesso solo per testi fissi e numeri.
- Se cambia la forma dei dati salvati, si passa da `-v1` a `-v2` nella chiave.
- Transizioni solo su `background-color`, `border-color`, `color`, `box-shadow`, `transform`: 150 ms con `var(--curva)`. Niente animazioni in loop o di ingresso.

### Accessibilità

- Campi sempre con `<label for>`, gruppi di scelte in `<fieldset>` + `<legend>`.
- Focus visibile (`outline: 2px solid var(--blu)` o anello `--blu-alone`).
- Contrasto del testo almeno 4.5:1. È il motivo delle varianti `-testo`.
- Regioni che si aggiornano con `aria-live="polite"`, messaggi d'errore con `role="alert"`.
- Il grafico del risultato ha un `aria-label` che descrive il risultato a parole.

---

## 11. Checklist per un nuovo assignment

- [ ] Parte da una copia di `assignement_1_rev.html`, con le variabili colore della §2 invariate
- [ ] Il blu è l'unico accento; i colori pieni della palette sono solo nel momento di colore, ciascuno con un significato documentato
- [ ] Nessuna maiuscola spaziata, nessun corsivo, pesi tra 400 e 600
- [ ] Tutte le misure sono multipli di 4; raggi 8 / 10 / 12 / 16
- [ ] Sezioni numerate nell'ordine: introduzione → passi → risultato → consegna
- [ ] Riepilogo di ciò che manca visibile nella sezione di consegna
- [ ] Il PDF ha le stesse sezioni, gli stessi colori e la stessa intestazione
- [ ] Il PDF passa da `pulisci()` e ha il piè di pagina con la numerazione
- [ ] Il tema scuro funziona e il logo diventa bianco
- [ ] A 375 px di larghezza non c'è scorrimento orizzontale
- [ ] Contenuti in costanti in cima allo script, chiave di salvataggio `ingegni-<nome>-v1`
- [ ] Testo dell'utente inserito solo con `textContent`
- [ ] Nessun punto finale su titoli, etichette e bottoni; nessun punto esclamativo
- [ ] Nota sulla privacy presente
- [ ] Un file `<assignment>.md` accanto alla pagina spiega che cosa fa e le scelte specifiche
