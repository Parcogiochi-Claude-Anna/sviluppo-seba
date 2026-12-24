# sviluppo-seba: ambiente personale di Seba

## Questo ambiente
- **A cosa serve:** prove personali di Seba; è anche l'esempio per chi crea il proprio ambiente.
- **Chi scrive:** Seba e chi è abilitato da un admin.
- **Sito:** https://parcogiochi-claude-anna.github.io/sviluppo-seba/

## Come si lavora qui
- Qui si prova liberamente.
- Quando un progetto è pronto, va proposto allo sviluppo ufficiale o alla Produzione.
- Se copi `index.html` per il tuo ambiente, **cambia tutti i `meta`**.

## Scheda dell'ambiente
In `index.html` (nella pagina principale di questo repository), subito sotto la riga `viewport`:

```html
<meta name="spazio" content="sviluppo-SEBA🍁">
<meta name="descrizione" content="Faccio cose, vedo gente">
<meta name="versione" content="v1.0">
<meta name="proprietario" content="Don Bastiano">
```

## Aggiungere o modificare un progetto
1. Crea la cartella `autore-nomeprogetto/` con `index.html` e `info.json`.
2. In `info.json` compila `titolo`, `autore`, `data` e `modifica` (esempio completo nelle convenzioni).
3. Commit: `nomeprogetto: cosa è cambiato`.
4. Controlla la pagina: `sviluppo-seba/autore-nomeprogetto/`.

L'elenco si aggiorna da solo: per un progetto nuovo non toccare l'`index.html` principale.

## Regole comuni
Meta, `info.json`, codice e stati: [CONVENZIONI.md](https://github.com/Parcogiochi-Claude-Anna/Main-Home/blob/main/CONVENZIONI.md). Se usi un'AI, passale questo README e quel file.
