# 🗃️ Cassetto dei Giochi
 
Giochini di gruppo, da usare prima di tutto sul telefono.
Sito: https://parcogiochi-claude-anna.github.io/sviluppo-seba/cassetto-giochi/
 
Regole comuni: [README di sviluppo-seba](https://github.com/Parcogiochi-Claude-Anna/sviluppo-seba#readme) e [CONVENZIONI.md](https://github.com/Parcogiochi-Claude-Anna/Main-Home/blob/main/CONVENZIONI.md).
 
## Per l'assistente AI
- Parti sempre dai file attuali: chiedili o leggili dal repository, non usare codice ricordato.
- Se la richiesta non è chiara, fai le domande in un solo giro prima di modificare.
- Fai solo ciò che è richiesto; le idee in più vanno proposte a parte.
- Modifiche mirate, ognuna con un breve commento. Per quelle importanti: data, autore, cosa e perché.
- Prima le funzioni, poi la grafica.
- Se ricevi un layout (immagine o codice), confrontalo e segnala anche cosa cambia nelle funzioni.
- Dialogo e commenti in italiano.
- Prova le modifiche e di' cosa è stato provato e cosa no.
 
## File
| File | Cosa contiene |
|---|---|
| `index.html` | Pagina principale: elenco dei giochi, filtro, ordine, note, idee |
| `domandeaghiaccio.html` | Gioco, con la sua scheda nei `meta` |
| `passalabomba.html` | Gioco, con la sua scheda nei `meta` |
| `spettro.html` | Gioco, con la sua scheda nei `meta` |
| `dieci.html` | Gioco È un 10 ma…, con la sua scheda nei `meta` |
| `taboo.html` | Gioco, con la sua scheda nei `meta` |
| `headsup.html` | Gioco, con la sua scheda nei `meta` |
| `img/` | Immagini dei riquadri, una per gioco |
| `info.json` | Scheda del progetto letta dall'elenco di `sviluppo-seba` |
| `README.md` | Questo file |
 
## Scheda di un gioco
Ogni gioco porta i propri dati in cima al suo file. La pagina principale li legge da lì.
 
```html
<meta name="gioco:id" content="dag">
<meta name="gioco:titolo" content="DomandeAGhiaccio">
<meta name="gioco:descrizione" content="Domande a freddo, divise per categorie">
<meta name="gioco:icona" content="❄️">
<meta name="gioco:immagine" content="img/dag.webp">
<meta name="gioco:giocatori" content="2+">
<meta name="gioco:timer" content="no">
<meta name="gioco:etichetta" content="Layout da rivedere">
<meta name="gioco:colore" content="#f59e0b">
```
 
- `id` e `titolo` sono obbligatori. L'`id` non va mai cambiato: ordine e note sono legati a quello.
- `timer`: `sì` solo se il timer è obbligatorio, altrimenti `no`.
- `etichetta` vuota: non compare. `colore`: `#` e sei cifre; vuoto = grigio.
- Etichette e colori si cambiano solo nel file, così sono uguali su tutti i dispositivi.
 
## Aggiungere o portare un gioco
1. Crea `nomegioco.html` con la scheda qui sopra.
2. Nella pagina includi: `viewport`, titolo con emoji, script e tasto del tema (`themeBtn`), link `index.html` per tornare. Copiali da `domandeaghiaccio.html`.
3. In `index.html`, nell'elenco `LIST`, scrivi il nome del file. Se il gioco ha già una voce provvisoria, sostituiscila con il nome del file e tieni lo stesso `id`.
4. Aggiorna `info.json` (`data`, `modifica`).
 
Voci provvisorie da portare: nessuna.
 
## Come funziona la pagina principale
- In alto: **Indietro** (elenco di `sviluppo-seba`) e **Home** (Main-Home); presenti anche nei giochi.
- Intestazione fissa: titolo, tema, filtro a scelta multipla, **Sposta**.
- Sposta: solo in quella modalità si trascinano i riquadri, con dito o mouse. Niente puntini sui riquadri.
- Note: pressione lunga e rilascio (telefono) o tasto destro (PC).
- Idee: le proprie si aggiungono e si eliminano, con annulla multiplo; quelle di base restano.
- Il filtro si azzera riaprendo la pagina.
- Aperta come file dal PC non legge le schede dei giochi: va provata dal sito o da un server locale.
 
## Dati nel browser
Prefisso `cassetto-giochi:` in `localStorage`. Valgono solo per quel dispositivo.
 
| Chiave | Contenuto |
|---|---|
| `order` | ordine dei riquadri |
| `notes` | note per gioco (max 140 caratteri) |
| `ideas` | idee aggiunte |
| `theme` | `light` o `dark`; se manca segue il dispositivo |
| `dag` | domande aggiunte ed eliminate di DomandeAGhiaccio |
| `bomba` | temi aggiunti ed eliminati e durata di Passa la bomba |
| `spettro` | spettri e parole aggiunti ed eliminati di Spettro |
| `dieci` | parole aggiunte ed eliminate di È un 10 ma… |
| `taboo` | carte aggiunte ed eliminate e durata di Taboo |
| `headsup` | parole aggiunte ed eliminate e durata di Heads Up! |
 
All'avvio i dati salvati col vecchio prefisso `seba-giochini:` vengono copiati.
 
## Regole tecniche
- Solo HTML, CSS e JavaScript, senza compilazione né database.
- Percorsi relativi, nessuna password, chiave o dato personale.
- Niente funzioni che consumano token di un'AI.
- Tema chiaro e scuro, leggibile su telefono e PC.
- Testi inseriti dall'utente mai trattati come codice (`textContent`, non `innerHTML`).
- Valori di comportamento in costanti (es. `HOLD_MS`, `UNDO_MS`).
 
## Regole dei giochi
Ognuna vale solo dove esiste la cosa a cui si riferisce.
- Una o due frasi su come si gioca, sempre visibili, anche durante il round.
- All'apertura nessuna voce del gioco in vista: categorie, opzioni e tasto Via.
- "Tutte" selezionata all'apertura e, di norma, su una riga a parte (in DomandeAGhiaccio per ora è in fila con le altre).
- Aggiunta ed eliminazione delle voci in una sola tendina chiusa; niente tasti "elimina" vicino al gioco.
- "Annulla" ripristina tutte le eliminazioni ancora annullabili.
- Le voci uscite restano usate anche cambiando categoria.
- Timer con durata modificabile, pausa e ripresa.
 
## Punti aperti
- "Tutte" in DomandeAGhiaccio: riga a parte o in fila.
- Da provare sul telefono: pressione lunga, Sposta, tema.
 
