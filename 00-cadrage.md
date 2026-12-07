# Cadrage

## Question
Combien rapporte une batterie de 1 MW / 2 MWh sur les marchés français de l'électricité,
et combien gagne-t-on en agrégeant plusieurs actifs flexibles dans un pool ?

## Sources de revenus étudiées
- **Day-ahead (EPEX Spot)** : arbitrage temporel. On achète quand le prix est bas, on revend
  quand il est haut. La valeur vient de l'écart de prix dans la journée, pas du niveau des prix.
- **Réserves (FCR, puis aFRR)** : rémunération pour la puissance tenue à disposition (€/MW/h).
  Source des prix à confirmer (résultats des appels d'offres FCR sur regelleistung.net).

## Hypothèses de la batterie
| Paramètre | Valeur | Commentaire |
|---|---|---|
| Puissance P | 1 MW | |
| Capacité E | 2 MWh | durée de 2 h |
| Rendement par sens η | 0,95 (cas jouet) | rendement aller-retour η² = 0,9 ; **À décider** pour le cas réel (Li-ion ≈ 85-90 % aller-retour) |
| État de charge initial | 0 | **À décider** : contrainte sur l'état de charge final |

## Données
- Prix day-ahead France via l'API ENTSO-E Transparency (`entsoe-py`).
- Le day-ahead européen est passé au pas de 15 min le 1er octobre 2025 (avant : pas horaire).
- **À décider** : année 2024 (horaire) ou 12 derniers mois (quart-horaire). Justification : je choisis les 12 derniers mois pour être le plus à jour et pour que cela s'applique au marché concret de l'énergie
-Le 21/11/2026 est absent de la plateforme ENTSO-E (requête vide). Il est exclu des calculs jour par jour, et le revenu est annualisé × 365/364. » 
## Premiers enseignements
- **Cas jouet** (3 h, prix 10 / 100 / 10 €/MWh, η = 0,9) : charger 1 MW à l'heure 1,
  décharger 0,81 MW à l'heure 2. Revenu de 71 €, contre 90 € avec η = 1.
- **Seuil de rentabilité** : l'arbitrage ne rapporte que si p_vente / p_achat > 1/η² ≈ 1,23
  (pour des prix positifs ; avec un prix d'achat négatif, il est toujours rentable).
- **Premières données** (semaine du 3 novembre 2025) : 672 points au pas de 15 min. On observe
  des sauts de prix importants d'un quart d'heure à l'autre (75,80 → 29,89 €/MWh), qui sont
  une source de valeur supplémentaire pour une batterie.
  Dans l'hypothèse η = 0,9 on obtient le résultat : 73 k€/MW/an (estimation à 1 cycle par jour, sans dégradation).

- **Prix négatifs** : … quarts d'heure, surtout en milieu de journée au printemps et en été
  (surplus solaire, production peu flexible, exports limités).
- **Marge journalière** m = η²·p_haut − p_bas (8 quarts d'heure les plus chers et les moins chers) :
  positive 100 % des jours avec η = 0,95.
- **Revenu estimé** : ≈ 73 k€/MW/an (un cycle par jour, prévision parfaite, sans dégradation).
- **Saisonnalité** : marges les plus fortes en fin d'année. Elles suivent le niveau des prix,
  pas le nombre de prix négatifs.
- **Moteurs du prix** : en hiver, nucléaire et éolien élevés font baisser le prix (février) ;
  le gaz le fait monter (janvier). La hausse de juillet à novembre 2026 suit le prix du gaz
  européen, pas les volumes français.

## Limites connues
- Revenu brut : sans dégradation, sans coûts d'accès au réseau (TURPE), sans frais de marché.
- Prévision parfaite : la batterie connaît les prix à l'avance (corrigé à l'étape 4).
- Dépendance à l'année : l'automne 2026 est exceptionnellement cher.

## Questions ouvertes
- Prix négatifs : charge et décharge simultanées dans le modèle ?
- Contrainte sur l'état de charge en fin d'horizon.