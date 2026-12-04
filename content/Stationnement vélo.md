
## 2026-12-03 — Un manque de places dessinées n'est plus un échec automatique
*Fusionné dans develop et dans main*

**Avant :** Si moins de places vélo étaient dessinées que le minimum, la ligne était « Non conforme », même si le local prévu n'était pas encore entièrement dessiné.

**Maintenant :** Un manque dessiné est « À vérifier ». Il ne devient « Non conforme » que si l'utilisateur confirme, dans les réglages de stationnement, que le dessin représente tout le stationnement vélo prévu. Assez de places : conforme, comme avant.

## 2026-12-03 — Limite inconnue : plus de 0 affiché
*Fusionné dans develop et dans main*

**Avant :** Quand le nombre de places vélo exigé n'était pas établi, le PDF pouvait afficher une limite de 0.

**Maintenant :** Le PDF affiche « Règle inconnue ». Le résultat reste « Vérification requise ».

## 2026-12-01 — Stationnement vélo selon la loi, à titre de recommandation
*Fusionné dans develop et dans main*

**Avant :** Le stationnement vélo n'était pas calculé.

**Maintenant :** Rotarchi calcule le stationnement vélo seulement quand l'obligation nationale s'applique, à partir du vrai nombre de pièces principales des logements et de l'effectif présent en même temps sur les lieux de travail. Le résultat est une recommandation arrondie à l'unité supérieure (convention de calcul) et reste provisoire. Hors du champ de l'obligation, Rotarchi le dit avec la raison. Si rien n'est dessiné, la ligne est « à prévoir » (le local peut être dans le bâtiment). Sans effectif saisi : « Effectif non renseigné », sans chiffre inventé.
