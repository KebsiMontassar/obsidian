

## 2026-12-01 — Hauteur libre et autres déductions
*Fusionné dans develop*

**Avant :** La règle des 1,80 m comparait la hauteur d'étage plancher à plancher, et les parkings intérieurs, combles non aménageables, locaux techniques et caves ne pouvaient pas être déduits.

**Maintenant :** La règle des 1,80 m porte sur la hauteur libre sous plafond. Chaque bâtiment peut indiquer des surfaces de stationnement intérieur, combles non aménageables, locaux techniques et caves, déduites avant les 10 %. Le détail du calcul s'ouvre par paragraphe du code (1° à 8°).

## 2026-12-01 — Seules les vraies trémies sont déduites
*Fusionné dans develop*

**Avant :** Toute la surface de la cage d'escalier et de l'ascenseur était retirée de la surface de plancher à chaque étage.

**Maintenant :** Seule l'ouverture réelle dans la dalle (trémie) est retirée. Deux réglages par bâtiment, « Ouverture de dalle d'un escalier » et « Ouverture de dalle d'un ascenseur », peuvent valoir zéro. Par défaut, l'escalier reprend la taille de la cage, affichée « à préciser », et l'ascenseur celle de sa gaine. Au rez-de-chaussée, rien n'est retiré sans sous-sol desservi.

## 2026-12-01 — Le moteur de génération utilise de vraies formes de bâtiment
*Fusionné dans develop*

**Avant :** Avant qu'un bâtiment soit dessiné, le moteur estimait la surface de plancher avec une forme carrée simplifiée et ses propres règles, environ 10 % plus haute que le résultat dessiné (843 m² au lieu de 762 m² sur le bâtiment de référence).

**Maintenant :** Le moteur estime désormais la surface de plancher sur des barres de bâtiment simples, calculées avec les mêmes règles que les bâtiments dessinés : son estimation correspond. Les barres font au plus 60 m de long : c'est un réglage de génération validé par le product owner, pas une limite légale, et il ne sert jamais à juger la conformité.

## 2026-12-01 — Escaliers et ascenseurs au rez-de-chaussée
*Fusionné dans develop*

**Avant :** La surface des escaliers et des ascenseurs était retirée de la surface de plancher à chaque niveau, y compris dans les bâtiments de plain-pied qui n'ont pas d'escalier.

**Maintenant :** Elle compte comme surface de plancher au niveau le plus bas et n'est retirée qu'aux étages supérieurs (sauf lorsqu'un sous-sol est desservi). Les bâtiments de plain-pied n'ont pas d'escalier.

## 2026-12-01 — Déduction de 10 % pour les parties communes intérieures
*Fusionné dans develop*

**Avant :** La déduction de 10 % ne s'appliquait qu'aux bâtiments de plus de 2 logements, quelle que soit leur configuration.

**Maintenant :** Elle s'applique lorsque les logements sont desservis par des parties communes intérieures (hall, couloir, palier), ce qui peut être le cas avec 2 logements. Chaque bâtiment dispose d'un réglage « Parties communes intérieures » (Automatique / Oui / Non), et le détail de la surface de plancher indique s'il a été saisi ou déterminé par Rotarchi.

**Reste à décider :** En Automatique, un bâtiment de 2 logements ou plus avec un escalier reçoit la déduction ; passer sur Non pour les maisons en bande ou les logements desservis par l'extérieur.
