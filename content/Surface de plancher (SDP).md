

## 2026-12-04 — Déduction de 10 % devinée : signalée comme estimation
*Fusionné dans develop et dans main*

**Avant :** Quand l'utilisateur n'avait pas dit s'il y avait des parties communes intérieures, Rotarchi les devinait sans le signaler.

**Maintenant :** La déduction est présentée comme une estimation et l'utilisateur est invité à répondre.

---

## 2026-12-03 — Détail de la surface de plancher dans le PDF
*Fusionné dans develop et dans main*

**Avant :** Le détail des déductions n'était visible que dans la roue du simulateur. Le PDF ne donnait que le total. Un bâtiment qui reprenait le réglage « Parties communes intérieures » de la parcelle était affiché comme « saisi ».

**Maintenant :** Le PDF contient un tableau : surface brute, murs extérieurs, trémies, 10 % des parties communes, puis la surface de plancher. Il indique combien de bâtiments ont une valeur saisie, héritée de la parcelle ou déterminée par Rotarchi. Les anciens rapports restent lisibles, sans ce tableau.

## 2026-12-03 — Ouverture d'escalier estimée : signalée comme une estimation
*Fusionné dans develop et dans main*

**Avant :** Sans dimensions d'ouverture saisies, Rotarchi retirait toute la cage d'escalier à chaque étage. Cette origine n'apparaissait que dans le détail de la roue.

**Maintenant :** La surface de plancher des projets existants ne change pas. L'ouverture a trois états : saisie (la valeur réelle), estimée à partir des dimensions de cage du projet (« Ouverture d'escalier estimée (cage entière) — à confirmer »), ou non établie quand seules les dimensions par défaut existent (« Ouverture non établie (dimensions par défaut) — à vérifier »). L'état, la surface et les niveaux apparaissent dans la roue, la liste des vérifications et le PDF.

## 2026-12-03 — L'escalier dessert-il le sous-sol ?
*Fusionné dans develop et dans main*

**Avant :** Dès qu'un bâtiment avait un sous-sol, l'ouverture de l'escalier était retirée au rez-de-chaussée, même si l'escalier ne descendait pas au sous-sol.

**Maintenant :** Chaque bâtiment avec sous-sol a la question « L'escalier dessert-il le sous-sol ? » : Oui, Non ou Non renseigné. Oui : l'ouverture est retirée au rez-de-chaussée. Non : rien n'est retiré, et le PDF le dit. Non renseigné : le calcul actuel est gardé, avec le point « Desserte du sous-sol par l'escalier non renseignée — hypothèse : desservi ». Sans sous-sol, la question est sans effet.

## 2026-12-01 — Hauteur libre et autres déductions
*Fusionné dans develop et dans main*

**Avant :** La règle des 1,80 m comparait la hauteur d'étage plancher à plancher, et les parkings intérieurs, combles non aménageables, locaux techniques et caves ne pouvaient pas être déduits.

**Maintenant :** La règle des 1,80 m porte sur la hauteur libre sous plafond. Chaque bâtiment peut indiquer des surfaces de stationnement intérieur, combles non aménageables, locaux techniques et caves, déduites avant les 10 %. Le détail du calcul s'ouvre par paragraphe du code (1° à 8°).

## 2026-12-01 — Seules les vraies trémies sont déduites
*Fusionné dans develop et dans main*

**Avant :** Toute la surface de la cage d'escalier et de l'ascenseur était retirée de la surface de plancher à chaque étage.

**Maintenant :** Seule l'ouverture réelle dans la dalle (trémie) est retirée. Deux réglages par bâtiment, « Ouverture de dalle d'un escalier » et « Ouverture de dalle d'un ascenseur », peuvent valoir zéro. Par défaut, l'escalier reprend la taille de la cage, affichée « à préciser », et l'ascenseur celle de sa gaine. Au rez-de-chaussée, rien n'est retiré sans sous-sol desservi.

## 2026-12-01 — Le moteur de génération utilise de vraies formes de bâtiment
*Fusionné dans develop et dans main*

**Avant :** Avant qu'un bâtiment soit dessiné, le moteur estimait la surface de plancher avec une forme carrée simplifiée et ses propres règles, environ 10 % plus haute que le résultat dessiné (843 m² au lieu de 762 m² sur le bâtiment de référence).

**Maintenant :** Le moteur estime désormais la surface de plancher sur des barres de bâtiment simples, calculées avec les mêmes règles que les bâtiments dessinés : son estimation correspond. Les barres font au plus 60 m de long : c'est un réglage de génération validé par le product owner, pas une limite légale, et il ne sert jamais à juger la conformité.

## 2026-12-01 — Escaliers et ascenseurs au rez-de-chaussée
*Fusionné dans develop et dans main*

**Avant :** La surface des escaliers et des ascenseurs était retirée de la surface de plancher à chaque niveau, y compris dans les bâtiments de plain-pied qui n'ont pas d'escalier.

**Maintenant :** Elle compte comme surface de plancher au niveau le plus bas et n'est retirée qu'aux étages supérieurs (sauf lorsqu'un sous-sol est desservi). Les bâtiments de plain-pied n'ont pas d'escalier.

## 2026-12-01 — Déduction de 10 % pour les parties communes intérieures
*Fusionné dans develop et dans main*

**Avant :** La déduction de 10 % ne s'appliquait qu'aux bâtiments de plus de 2 logements, quelle que soit leur configuration.

**Maintenant :** Elle s'applique lorsque les logements sont desservis par des parties communes intérieures (hall, couloir, palier), ce qui peut être le cas avec 2 logements. Chaque bâtiment dispose d'un réglage « Parties communes intérieures » (Automatique / Oui / Non), et le détail de la surface de plancher indique s'il a été saisi ou déterminé par Rotarchi.

**Reste à décider :** En Automatique, un bâtiment de 2 logements ou plus avec un escalier reçoit la déduction ; passer sur Non pour les maisons en bande ou les logements desservis par l'extérieur.
