# Speccy81-Methode (Basis-Edition)

Eine Skill für Claude Code, die ein Projekt in fester Reihenfolge von der Idee bis zum Launch führt: Recherche in Etappen, eine geprüfte Wissensbasis für deinen KI-Assistenten, Audit, ein Design, das du freigibst, bevor Code geschrieben wird, Feldtests und Veröffentlichung. Sie funktioniert auf zwei Arten: von Grund auf oder um ein bestehendes Projekt zu analysieren und fortzuführen. Dies ist die Basis-Edition für Erweiterungen und kleine Projekte von ein bis zwei Tagen auf einem einzigen Rechner.

## Inhalt
- `skills/speccy81-methode-de/SKILL.md`: die Skill. Claude lädt sie, wenn du darum bittest, die Methode anzuwenden, ein bestehendes Projekt zu analysieren oder den Launch vorzubereiten.
- `skills/speccy81-methode-de/LEITFADEN.md`: die Methode, Schritt für Schritt.
- `skills/speccy81-methode-de/vorlagen/`: acht Markdown-Vorlagen (Kontextblatt, Lückenliste, Design, kanonische Fakten, Feldtests, idempotentes Gedächtnis, Vorfall und Rechenschaft).

## Was es ausführt, sendet oder herunterlädt
Nichts. Das Plugin besteht nur aus Markdown: keine Skripte, keine Hooks, keine MCP-Server, kein Netzwerkzugriff, keine Befehle. Claude liest die Dateien und schreibt nur auf deine Bitte die ausgefüllten Vorlagen in deinen eigenen Projektordner.

## Installation
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install speccy81-methode-de@speccy81
```

## Sprachen
Dieselbe Methode gibt es auf Englisch, Spanisch, Katalanisch, Französisch, Italienisch, Portugiesisch, Niederländisch und Polnisch als eigene Plugins.

## Lizenz
Leitfaden, Skill und Vorlagen: Creative Commons Namensnennung 4.0 (CC BY 4.0). Code, falls vorhanden: MIT. Vorgeschlagene Namensnennung: „Speccy81-Methode · Shania Webstudio“. Die vollständige Edition fällt nicht unter diese Lizenzen. Siehe `LICENSE`.
