

## 2026-12-03 — Hypothèses des sous-sols et des trémies dans le PDF
*Fusionné dans develop et dans main*

**Avant :** Le PDF ne disait pas comment Rotarchi traite les ouvertures de dalle ni la desserte des sous-sols.

**Maintenant :** Les hypothèses du PDF l'expliquent. Lorsqu'un ascenseur est exigé, tous les sous-sols sont considérés comme desservis ; sinon, seul le premier sous-sol l'est. Les ouvertures d'escalier non saisies reprennent la taille de la cage, à préciser.

## 2026-12-03 — Maisons individuelles et niveau d'accès de référence
*Fusionné dans develop et dans main*

**Avant :** La règle de l'ascenseur ne distinguait pas les maisons individuelles des immeubles collectifs. Elle comptait les étages depuis le niveau le plus bas du bâtiment.

**Maintenant :** Quand tous les logements du projet sont des maisons individuelles, la règle des immeubles collectifs ne s'applique plus et aucun ascenseur n'est prévu. Pour les immeubles collectifs, la règle (plus de deux étages de logements, pour les permis déposés depuis le 1er octobre 2019) reste appliquée, toujours « À vérifier » : le niveau de référence est le niveau le plus bas du bâtiment, une hypothèse provisoire, car l'accès piéton n'est pas renseigné. Quand un ascenseur est exigé, tous les niveaux, sous-sols compris, sont desservis, et le PDF le dit.

**Reste à décider :** sur un terrain en pente, la manière exacte de compter depuis l'accès piéton le plus bas attend la réponse du juriste. Dans un projet qui mêle maisons et immeuble collectif, la règle reste appliquée à tous les bâtiments.

## 2026-12-01 — Seuls les étages de logement comptent
*Fusionné dans develop et dans main*

**Avant :** La règle comptait tous les étages, y compris les commerces ou bureaux.

**Maintenant :** Seuls les étages de logement comptent, à partir du niveau le plus bas.

**Reste à décider :** La desserte des sous-sols par l'ascenseur sera traitée plus tard, avec les ouvertures d'escalier.

## 2026-12-01 — La règle des ascenseurs suit la loi
*Fusionné dans develop et dans main*

**Avant :** Un ascenseur était exigé dès que le bâtiment comptait 4 niveaux, quel que soit leur usage.

**Maintenant :** Un ascenseur n'est exigé que lorsque plus de deux étages comportant des logements se situent au-dessus ou au-dessous du rez-de-chaussée, comme le dit la loi. Un commerce au rez-de-chaussée avec 3 étages d'habitation au-dessus en reçoit un ; des logements sur 3 niveaux avec un bureau au sommet n'en reçoivent pas.

**Reste à décider :** La manière de compter les étages dans les bâtiments à usage mixte attend la réponse du juriste.
