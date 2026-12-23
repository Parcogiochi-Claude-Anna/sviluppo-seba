# sviluppo-seba — spazio personale di Seba

Qui si caricano i progetti per le prove personali di Seba.
Sito: https://parcogiochi-claude-anna.github.io/sviluppo-seba/
Scrive solo Seba e chi è abilitato da un admin.

## Struttura
- `index.html`: elenco automatico dei progetti. Non modificarlo per aggiungerne uno.
- `autore-nomeprogetto/`: una cartella per progetto, minuscole e trattini.
  - `index.html`: la pagina del progetto (obbligatorio)
  - `info.json`: la scheda mostrata nell'elenco (obbligatorio)

## info.json
```json
{"titolo":"Nome","autore":"Soprannome","data":"GG/MM/AAAA","versione":"1.0","stato":"in prova","descrizione":"Cosa fa, in breve","modifica":"Ultima modifica"}
```
Versione: cambia solo per modifiche importanti.

## Regole per chi scrive il codice (anche modelli AI)
- Solo HTML, CSS e JavaScript, senza installazioni né compilazione.
- Percorsi relativi; niente database.
- Pensato prima per il telefono, leggibile su PC, tema chiaro e scuro.
- Nomi dei dati salvati nel browser con prefisso `autore-nomeprogetto:`.
- Codice leggibile a mano; le funzioni nuove importanti hanno un commento con data, autore, cosa e perché.
- Niente password, chiavi o dati personali: tutto è pubblico.
- Consegna sempre `index.html` e `info.json` completi, indicando la cartella.
- Non toccare cartelle di altri progetti.

## Pubblicare
Messaggio di commit chiaro: `nomeprogetto: cosa è cambiato`.
In Produzione si passa solo con l'ok di un admin.
