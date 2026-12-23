# Speccy81-methode (basiseditie)

Een skill voor Claude Code die een project in een vaste volgorde van idee tot lancering brengt: onderzoek in delen, een geverifieerde kennisbank voor je AI-assistent, audit, een ontwerp dat je goedkeurt voordat er code wordt geschreven, veldtests en publicatie. De skill werkt op twee manieren: vanaf nul, of om een bestaand project door te lichten en voort te zetten. Dit is de basiseditie, bedoeld voor extensies en kleine projecten van een of twee dagen op één computer.

## Inhoud
- `skills/speccy81-methode-nl/SKILL.md`: de skill. Claude laadt die wanneer je vraagt om de methode toe te passen, een bestaand project door te lichten of de lancering voor te bereiden.
- `skills/speccy81-methode-nl/GIDS.md`: de methode, stap voor stap.
- `skills/speccy81-methode-nl/sjablonen/`: acht Markdown-sjablonen (contextblad, lijst met hiaten, ontwerp, canonieke feiten, veldtests, idempotent geheugen, incident en verantwoording).

## Wat het uitvoert, verstuurt of downloadt
Niets. De plugin bestaat alleen uit Markdown: geen scripts, geen hooks, geen MCP-servers, geen netwerktoegang, geen opdrachten. Claude leest de bestanden en schrijft alleen op jouw verzoek de ingevulde sjablonen in je eigen projectmap.

## Installatie
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install speccy81-methode-nl@speccy81
```

## Talen
Dezelfde methode bestaat in het Engels, Spaans, Catalaans, Frans, Italiaans, Portugees, Duits en Pools als aparte plugins.

## Licentie
Gids, skill en sjablonen: Creative Commons Naamsvermelding 4.0 (CC BY 4.0). Code, indien aanwezig: MIT. Voorgestelde naamsvermelding: „Speccy81-methode · Shania Webstudio”. De volledige editie valt niet onder deze licenties. Zie `LICENSE`.
