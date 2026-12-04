

## 2026-12-03 — Le majorant n'est plus présenté comme une valeur établie
*Fusionné dans develop et dans main*

**Avant :** Dans un bâtiment collectif sans parties communes dessinées, la surface habitable n'est qu'un majorant. Elle servait pourtant, sans le dire, à estimer le nombre de logements, à proposer une réduction de surface habitable pour le stationnement, et à remplir la « Surface utile » et les fiches par niveau du rapport. Les anciens rapports estimaient aussi le nombre de logements à 60 m² par logement.

**Maintenant :** Quand le nombre de logements n'est pas déclaré et qu'il vient de ce majorant, Rotarchi le dit et invite à déclarer le nombre de logements. La proposition de réduction pour le stationnement s'exprime en surface de plancher. La « Surface utile » et les fiches par niveau portent la mention « majorant indicatif ». Pour les anciens rapports sans nombre de logements, celui-ci n'est plus inventé.

## 2026-12-01 — Majorant indicatif au lieu d'une valeur
*Fusionné dans develop et dans main*

**Avant :** Dans les bâtiments collectifs, la surface habitable affichait la surface de plancher, marquée « estimation ».

**Maintenant :** Quand elle est plafonnée par la surface de plancher, elle s'affiche « SHAB non calculée — majorant indicatif », partout.

## 2026-12-01 — La surface habitable (SHAB) suit sa propre définition
*Fusionné dans develop et dans main*

**Avant :** La surface habitable était la surface de plancher moins les murs mitoyens, avec un ratio fixe de 0,96 utilisé à plusieurs endroits. Dans les bâtiments collectifs, elle pouvait ressortir plus grande que la surface de plancher (SDP), ce qui est juridiquement impossible.

**Maintenant :** La surface habitable suit sa propre définition légale : les murs, les escaliers à chaque étage et les espaces de moins de 1,80 m sont retirés, sans ratio fixe. Elle est libellée « estimation » partout, et Rotarchi liste ce qu'elle ne peut pas retirer (cloisons, gaines, couloirs non dessinés). Elle ne dépasse jamais la surface de plancher : lorsqu'elle le ferait, la surface de plancher est affichée comme limite haute. Le nombre de logements découle désormais de la surface habitable.

**Reste à décider :** Dans les bâtiments collectifs, la surface habitable affiche actuellement le même nombre que la surface de plancher, car les couloirs et les halls ne sont pas encore dessinés.
