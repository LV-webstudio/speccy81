# Metodo Speccy81 (edizione base)

Una skill per Claude Code che porta un progetto dall'idea al lancio in un ordine fisso: ricerca per parti, una base di conoscenza verificata per il tuo assistente IA, audit, una progettazione che approvi prima di scrivere codice, prove sul campo e pubblicazione. Funziona in due modi: da zero, oppure per diagnosticare e continuare un progetto già iniziato. È l'edizione base, pensata per estensioni e piccoli progetti di uno o due giorni su un solo computer.

## Contenuto
- `skills/metodo-speccy81-it/SKILL.md`: la skill. Claude la carica quando chiedi di applicare il metodo, diagnosticare un progetto esistente o preparare il lancio.
- `skills/metodo-speccy81-it/GUIDA.md`: il metodo, passo per passo.
- `skills/metodo-speccy81-it/modelli/`: otto modelli in Markdown (scheda di contesto, lista delle lacune, progettazione, fatti canonici, prove sul campo, memoria idempotente, incidente e rendicontazione).

## Che cosa esegue, invia o scarica
Niente. Il plugin è solo Markdown: nessuno script, nessun hook, nessun server MCP, nessun accesso alla rete, nessun comando. Claude legge i file e, solo quando lo chiedi, scrive i modelli compilati nella cartella del tuo progetto.

## Installazione
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install metodo-speccy81-it@speccy81
```

## Lingue
Lo stesso metodo esiste in inglese, spagnolo, catalano, francese, portoghese, tedesco, olandese e polacco come plugin separati.

## Licenza
Guida, skill e modelli: Creative Commons Attribuzione 4.0 (CC BY 4.0). Codice, se presente: MIT. Attribuzione suggerita: «Metodo Speccy81 · Shania Webstudio». L'edizione completa non è coperta da queste licenze. Vedi `LICENSE`.
