# La Vigie — journal étudiant fictif

> **Ceci est un journal fictif de test.** Le « Cégep fictif de Saint-Exemple », ses personnes et ses articles n’existent pas. Ce dépôt sert uniquement à tester l’installation, la publication et la mise à jour d’un journal étudiant avec [Le Kiosque](https://github.com/azdak919/le-kiosque) et [Le Socle](https://github.com/azdak919/le-socle). L’indexation par les moteurs de recherche est bloquée.

- **Site publié :** <https://azdak919.github.io/la-vigie/>
- **Plateforme :** [Le Kiosque](https://github.com/azdak919/le-kiosque) (<https://kiosque.le-radar.ca/>) et [Le Socle](https://github.com/azdak919/le-socle) (<https://socle.le-radar.ca/>)

## Démarrage local et vérification

```bash
git clone https://github.com/azdak919/la-vigie.git
cd la-vigie
npm ci
npm test
npm run build
```

Commandes principales définies dans `package.json` :

- `npm test` : exécute la suite de tests du dépôt.
- `npm run build` : reconstruit le site statique à partir du contenu du dépôt.
- `npm run site` : génère la vitrine et la démonstration locale.
- `npm run typecheck` : vérifie les types TypeScript.

## Structure du dépôt

```
la-vigie/
├── content/              # Articles et contenus éditoriaux fictifs
├── media/                # Images et médias du journal de test
├── theme/                # Personnalisation visuelle du journal
├── kiosque-config.json   # Configuration du journal (nom, établissement, apparence)
├── kiosque.config.ts     # Configuration technique du générateur
├── packages/             # Modules du Kiosque embarqués dans ce dépôt de test
├── site/                 # Gabarits et ressources de présentation
└── tests/                # Tests automatisés
```

## Licence et crédits

- **Auteur du code :** Azdak (2026) — [azdak-qc@proton.me](mailto:azdak-qc@proton.me)
- **Licence du code :** [GNU GPL v2](LICENSE) (`GPL-2.0-only`), telle que définie dans `LICENSE` et `package.json`.
- **Composants tiers et médias :** voir [`THIRD_PARTY.md`](THIRD_PARTY.md). Les photos de test conservent leurs crédits et licences d’origine.
