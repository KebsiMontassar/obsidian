
## 2026-12-01 — Majorant indicatif au lieu d'une valeur
*Fusionné dans develop*

**Avant :** Dans les bâtiments collectifs, la surface habitable affichait la surface de plancher, marquée « estimation ».

**Maintenant :** Quand elle est plafonnée par la surface de plancher, elle s'affiche « SHAB non calculée — majorant indicatif », partout.

## 2026-12-01 — La surface habitable (SHAB) suit sa propre définition
*Fusionné dans develop*

**Avant :** La surface habitable était la surface de plancher moins les murs mitoyens, avec un ratio fixe de 0,96 utilisé à plusieurs endroits. Dans les bâtiments collectifs, elle pouvait ressortir plus grande que la surface de plancher (SDP), ce qui est juridiquement impossible.

**Maintenant :** La surface habitable suit sa propre définition légale : les murs, les escaliers à chaque étage et les espaces de moins de 1,80 m sont retirés, sans ratio fixe. Elle est libellée « estimation » partout, et Rotarchi liste ce qu'elle ne peut pas retirer (cloisons, gaines, couloirs non dessinés). Elle ne dépasse jamais la surface de plancher : lorsqu'elle le ferait, la surface de plancher est affichée comme limite haute. Le nombre de logements découle désormais de la surface habitable.

**Reste à décider :** Dans les bâtiments collectifs, la surface habitable affiche actuellement le même nombre que la surface de plancher, car les couloirs et les halls ne sont pas encore dessinés.
