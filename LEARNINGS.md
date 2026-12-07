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

## 2026 - 12 - 07 : 
Les contrôles de cohérence ont détecté un trou qui ne se voyait pas sur le graphique.

## 2026-12-07 — Une année de prix : téléchargement, contrôles, exploration, premier revenu

**Compris :**

*Données et contrôles*
- Télécharger mois par mois, exclure la borne `end` à chaque fois (entsoe-py l'inclut),
  puis supprimer les doublons après `pd.concat`.
- Contrôles sur une année au pas de 15 min : 365 × 96 = 35 040 points attendus.
  Les changements d'heure donnent 92 points le 29/03 et 100 le 25/10 : ce ne sont pas des trous.
- Comparer à une grille théorique (`pd.date_range` + `.difference`) détecte aussi les trous
  en début ou en fin de série, que `.diff()` ne voit pas.
- Il manquait 96 points : le 21/11/2026. Une requête sur ce seul jour renvoie une série vide,
  donc le trou vient de la plateforme ENTSO-E (les prix existent chez EPEX).
  Choix : ne pas inventer de prix, exclure le jour des calculs jour par jour et annualiser × 365/364.
  Pour le MPC : reprendre le même jour de la semaine précédente, en le signalant.
- Le token API est stocké dans `.env` sur ma machine. L'API est un service sur les serveurs
  d'ENTSO-E ; le token est mon badge d'accès, envoyé avec chaque requête.

*Outils pandas*
- `groupby` : découper par clé (mois, heure, jour), appliquer une opération (`size`, `mean`,
  `max`…), recombiner.
- `idxmin` / `idxmax` donnent la date du minimum et du maximum ; `nsmallest` / `nlargest`
  donnent les valeurs extrêmes.

*Prix négatifs*
-2149 quarts d'heure à prix négatif (6,1 % de l'année), surtout entre 10 h et 17 h, au printemps et en été.
- Cause : surplus solaire en milieu de journée, demande modérée, production peu flexible
  (nucléaire, renouvelables subventionnés), exports limités.
  Le prix négatif signale un manque de moyens de stockage ou de flexibilité.
- Prix min : -498.65 €/MWh le 2026-05-01 ; prix max : 624.18 €/MWh le 2026-11-09.


*Valeur de la batterie*
- L'écart brut max − min surestime la valeur : une batterie de 2 h exploite plutôt
  les 8 quarts d'heure les moins chers et les 8 plus chers de chaque jour.
- Le bon critère de rentabilité est la marge m = η²·p_haut − p_bas (> 0).
  Il reste valable avec des prix négatifs, contrairement au rapport 1/η².
- Avec η = 0,90, un cycle par jour est rentable 100 % des jours.
  Première estimation : ≈ 73 k€/MW/an (un cycle par jour, sans dégradation, prévision parfaite).
- La batterie charge naturellement à midi (creux solaire) et décharge à la pointe du soir.

*Ce qui fait le prix*
- Le prix dépend de deux choses distinctes :
  1. QUELLE centrale est la dernière appelée (volumes : nucléaire, vent, gaz) ;
  2. COMBIEN coûte son combustible (prix du gaz, du CO₂).
- Hiver 2025-26 : nucléaire et éolien élevés → février le moins cher (≈ 45 €/MWh) ;
  janvier cher (≈ 100 €/MWh) avec le gaz au plus haut (≈ 5 GW).
- Juillet → novembre 2026 : le prix monte de ≈ 95 à ≈ 213 €/MWh alors que la production
  de gaz française reste faible → effet du prix du gaz européen (hausse depuis fin février 2026),
  pas des volumes français. Comparaison avec l'Allemagne : pic similaire

**Bloqué / mal compris au début :**
- `import pandas` bloqué par le Contrôle intelligent des applications de Windows 11
  (DLL non signées). Ça marchait le 03/12, puis la fonction est passée en mode actif.
- Je pensais que les données manquantes venaient d'un bug de téléchargement :
  c'était un vrai trou dans la source.
- Je pensais que les mois avec le plus de prix négatifs seraient les plus rentables.
  C'est l'inverse : la marge est un écart en €, donc elle grandit avec le niveau des prix (hiver).

**Questions ouvertes :**
- Pronostic avant l'étape 3 : le programme linéaire donnera-t-il plus ou moins que 73 k€ ? → ?
- Quelle part du revenu vient de l'automne 2026 exceptionnellement cher ?
- Vérifier l'effet week-end sur les prix négatifs.
- Cas jouet, questions 3 et 4 : prix négatifs (c_t et d_t > 0 en même temps)
  et contrainte sur l'état de charge final.