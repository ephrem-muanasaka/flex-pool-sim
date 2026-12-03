## 2026-11-30 — Cas jouet, 3 heures
**Compris :**
- c_t / d_t = puissance de charge / décharge, toujours ≥ 0 ; le sens est porté par la variable, pas par le signe.
- Rendement aller-retour = η² : sur 1 MWh acheté, je revends 0,81 MWh.
- L'arbitrage n'est rentable que si p_vente / p_achat > 1/η² ≈ 1,23 (pour des prix positifs).

## 2026-12-02 - lecture de rapports RTE et EPEX
Une batterie de 1 MW / 2 MWh. Chaque jour, elle a plusieurs façons de gagner de l'argent.

Option A, l'arbitrage day-ahead : charger à 3h du matin à 20 €/MWh, décharger à 19h à 150 €/MWh. Avec environ 10 % de pertes, la marge est d'à peu près 115 € par MWh déplacé.

Option B, la FCR : réserver 1 MW pendant un bloc de 4h. Elle touche le prix de capacité, disons 15 €/MW/h, soit 60 € pour le bloc. Elle doit rester proche de mi-charge, donc elle ne peut pas faire d'arbitrage en même temps sur ce MW.

Option C, l'aFRR : même logique, avec en plus une part de revenu aléatoire liée aux activations.
Le cœur de ton projet est donc un problème d'allocation : chaque jour, pour chaque bloc horaire, quelle part de la puissance de chaque actif mettre sur chaque marché pour maximiser le revenu ? Il faut respecter trois types de contraintes :

l'état de charge des batteries ;
les règles techniques de chaque produit (symétrie, durée tenue, délai de réaction) ;
le fait qu'un même MW ne peut pas être vendu deux fois.

Un pool, c'est le même problème avec plusieurs actifs (batteries, chauffe-eau pilotables, bornes de recharge…). Les regrouper permet d'atteindre les tailles minimales exigées et de compenser les défaillances d'un actif par les autres.

Mini-glossaire

MW : puissance (un débit). MWh : énergie (une quantité). 1 MW pendant 1 h donne 1 MWh.
Gate closure : l'heure limite pour envoyer ses offres.
Pay-as-clear : tout le monde est payé au prix de la dernière offre retenue. Son contraire, le pay-as-bid, paie chacun au prix qu'il a lui-même demandé.
Agrégateur : l'acteur qui gère un pool d'actifs et le présente comme une seule entité sur les marchés.


## 2026-12-03 — Environnement de travail et premières données

**Compris :**
- Git / GitHub : un repo existe en ligne et en local ; commit = version enregistrée,
  Sync = envoi sur GitHub. VS Code sert à tout (code, notebooks, commits).
- Un secret (token API) ne se met jamais dans le code : fichier `.env` à la racine,
  ignoré par Git grâce au `.gitignore`, lu avec `load_dotenv("../.env")`.
- `python -m pip install ...` plutôt que `pip` : on installe dans le Python qu'on utilise.
- `entsoe-py` inclut la borne `end` → un point de trop (673 au lieu de 672).
  Il faut filtrer `index < end`, sinon doublons quand on concatène plusieurs périodes.
- `freq = None` ne veut pas dire « pas irrégulier » : on vérifie le pas réel avec
  `index.to_series().diff().value_counts()`.
- Le day-ahead français est au pas de 15 min depuis octobre 2025, avec des sauts
  de prix forts d'un quart d'heure à l'autre.

**Bloqué / mal compris au début :**
- VS Code en Restricted Mode : pas de bouton Commit tant que le dossier n'est pas « Trusted ».
- Python n'était pas installé (`python` renvoyait vers le Microsoft Store) ;
  installé via le Python install manager (3.15.2).
- Premier `import pandas` très lent (compilation + antivirus), j'ai cru que ça plantait.
- `API key cannot be None` : le `.env` était au bon endroit, mais j'avais oublié d'y coller le token.

**Questions ouvertes :**
- Cas jouet, questions 3 et 4 : prix négatifs et état de charge final.
- Année de données : 2024 (horaire) ou 12 derniers mois (15 min) ?