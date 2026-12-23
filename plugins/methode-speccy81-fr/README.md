# Méthode Speccy81 (édition de base)

Une skill pour Claude Code qui mène un projet de l'idée au lancement dans un ordre fixe : recherche par parties, base de connaissances vérifiée pour votre assistant IA, audit, conception que vous approuvez avant d'écrire du code, essais sur le terrain et publication. Elle fonctionne de deux façons : à partir de zéro, ou pour diagnostiquer et poursuivre un projet déjà commencé. C'est l'édition de base, pensée pour les extensions et les petits projets d'un ou deux jours sur une seule machine.

## Contenu
- `skills/methode-speccy81-fr/SKILL.md`: la skill. Claude la charge quand vous demandez d'appliquer la méthode, de diagnostiquer un projet existant ou de préparer le lancement.
- `skills/methode-speccy81-fr/GUIDE.md`: la méthode, étape par étape.
- `skills/methode-speccy81-fr/modeles/`: huit modèles en Markdown (fiche de contexte, liste des lacunes, conception, faits canoniques, essais sur le terrain, mémoire idempotente, incident et reddition de comptes).

## Ce qu'il exécute, envoie ou télécharge
Rien. Le plugin ne contient que du Markdown : pas de scripts, pas de hooks, pas de serveurs MCP, pas d'accès au réseau, pas de commandes. Claude lit les fichiers et, seulement quand vous le demandez, écrit les modèles remplis dans le dossier de votre projet.

## Installation
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install methode-speccy81-fr@speccy81
```

## Langues
La même méthode existe en anglais, espagnol, catalan, italien, portugais, allemand, néerlandais et polonais sous forme de plugins séparés.

## Licence
Guide, skill et modèles : Creative Commons Attribution 4.0 (CC BY 4.0). Code, le cas échéant : MIT. Attribution suggérée : « Méthode Speccy81 · Shania Webstudio ». L'édition complète n'est pas couverte par ces licences. Voir `LICENSE`.
