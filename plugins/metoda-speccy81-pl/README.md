# Metoda Speccy81 (edycja podstawowa)

Skill dla Claude Code, który prowadzi projekt od pomysłu do premiery w ustalonej kolejności: badania po kawałku, zweryfikowana baza wiedzy dla twojego asystenta AI, audyt, projekt, który zatwierdzasz przed napisaniem kodu, testy terenowe i publikacja. Działa na dwa sposoby: od zera albo do zdiagnozowania i kontynuowania istniejącego projektu. To edycja podstawowa, przeznaczona do rozszerzeń i małych projektów na jeden lub dwa dni, na jednym komputerze.

## Co zawiera
- `skills/metoda-speccy81-pl/SKILL.md`: skill. Claude wczytuje go, gdy prosisz o zastosowanie metody, zdiagnozowanie istniejącego projektu lub przygotowanie premiery.
- `skills/metoda-speccy81-pl/PRZEWODNIK.md`: metoda krok po kroku.
- `skills/metoda-speccy81-pl/szablony/`: osiem szablonów w Markdownie (karta kontekstu, lista braków, projekt, fakty kanoniczne, testy terenowe, pamięć idempotentna, incydent i rozliczenie).

## Co uruchamia, wysyła lub pobiera
Nic. Wtyczka to wyłącznie Markdown: bez skryptów, hooków, serwerów MCP, dostępu do sieci i poleceń. Claude czyta pliki i tylko na twoją prośbę zapisuje wypełnione szablony w folderze twojego projektu.

## Instalacja
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install metoda-speccy81-pl@speccy81
```

## Języki
Ta sama metoda istnieje po angielsku, hiszpańsku, katalońsku, francusku, włosku, portugalsku, niemiecku i niderlandzku jako osobne wtyczki.

## Licencja
Przewodnik, skill i szablony: Creative Commons Uznanie autorstwa 4.0 (CC BY 4.0). Kod, jeśli występuje: MIT. Sugerowane oznaczenie autorstwa: „Metoda Speccy81 · Shania Webstudio”. Edycja pełna nie jest objęta tymi licencjami. Zobacz `LICENSE`.
