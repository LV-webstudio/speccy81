# Mètode Speccy81 (edició bàsica)

Una skill per a Claude Code que porta un projecte de la idea al llançament en un ordre fix: recerca per parts, una base de coneixement verificada per al teu assistent d'IA, auditoria, un disseny que aproves abans d'escriure codi, proves de camp i publicació. Funciona de dues maneres: des de zero, o per diagnosticar i continuar un projecte ja començat. És l'edició bàsica, pensada per a extensions i projectes petits d'un o dos dies en un sol ordinador.

## Què conté
- `skills/metode-speccy81-ca/SKILL.md`: la skill. Claude la carrega quan demanes aplicar el mètode, diagnosticar un projecte existent o preparar el llançament.
- `skills/metode-speccy81-ca/GUIA.md`: el mètode, pas a pas.
- `skills/metode-speccy81-ca/plantilles/`: vuit plantilles en Markdown (fitxa de context, llista de buits, disseny, fets canònics, proves de camp, memòria idempotent, incident i rendició de comptes).

## Què executa, envia o descarrega
Res. El connector és només Markdown: sense scripts, sense hooks, sense servidors MCP, sense accés a la xarxa i sense ordres. Claude llegeix els fitxers i, només quan l'hi demanes, escriu les plantilles emplenades a la carpeta del teu projecte.

## Instal·lació
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install metode-speccy81-ca@speccy81
```

## Idiomes
El mateix mètode existeix en anglès, espanyol, francès, italià, portuguès, alemany, neerlandès i polonès com a connectors a part.

## Llicència
Guia, skill i plantilles: Creative Commons Reconeixement 4.0 (CC BY 4.0). Codi, si n'hi hagués: MIT. Atribució suggerida: «Mètode Speccy81 · Shania Webstudio». L'edició completa no està coberta per aquestes llicències. Vegeu `LICENSE`.
