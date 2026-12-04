

## 2026-12-03 — Nombre estimé : toujours signalé comme une estimation
*Fusionné dans develop et dans main*

**Avant :** Sans nombre de logements déclaré, Rotarchi estimait le nombre à partir du majorant de surface habitable, mais certains écrans et le rapport PDF l'affichaient comme un chiffre établi.

**Maintenant :** L'estimation est conservée pour explorer le projet sans obliger à déclarer un nombre. Elle est signalée « estimation, majorant SHAB » partout où elle est reprise : indicateur du simulateur, base du stationnement, synthèse et typologie du rapport, récapitulatif du projet, Version optimisée. Un nombre déclaré au programme ou fixé sur un bâtiment reste présenté comme déclaré. Pour les anciens rapports, quand on ne peut plus savoir d'où venait le nombre, Rotarchi affiche « Logements (origine non établie) » et garde le chiffre, sans le présenter ni comme une estimation ni comme un nombre déclaré.

## 2026-12-01 — Petits programmes de 1 à 3 logements
*Fusionné dans develop et dans main*

**Avant :** Pour 1 à 3 logements déclarés, la Version optimisée en construisait 4, car son plus petit module en contenait 4.

**Maintenant :** Elle construit exactement le nombre déclaré, en réduisant le nombre de niveaux ; si c'est impossible, un avertissement le dit.

## 2026-12-01 — La Version optimisée atteint le nombre déclaré
*Fusionné dans develop et dans main*

**Avant :** La Version optimisée dimensionnait son emprise avec un ratio fixe, et pouvait donc construire moins de logements que le programme n'en déclarait. Une estimation fixe de 0,96 restait utilisée à quelques endroits.

**Maintenant :** La Version optimisée est dimensionnée pour atteindre le nombre de logements déclaré (vérifié pour 5, 12 et 40). L'estimation fixe a disparu partout.

**Reste à décider :** Pour les très petits programmes (1 à 3 logements), elle en construit encore 4, car son plus petit module de bâtiment en contient 4.

## 2026-12-01 — Comptage par bâtiment
*Fusionné dans develop et dans main*

**Avant :** Rotarchi plaçait au moins un logement à chaque étage d'habitation, si bien qu'une petite maison de 3 niveaux devenait 3 logements et était traitée comme un bâtiment collectif.

**Maintenant :** Le nombre de logements est calculé pour l'ensemble du bâtiment, puis réparti sur ses étages ; un étage peut n'en avoir aucun. Le bâtiment de référence de 20 × 12 m sur quatre niveaux passe de 16 à 14 logements.

**Reste à décider :** Une petite maison de 3 niveaux d'environ 106 m² peut encore donner 2 logements ; le nombre peut être fixé à la main.

## 2026-11-30 — La conformité utilise les logements réellement dessinés
*Fusionné dans develop et dans main*

**Avant :** Les contrôles de conformité, de typologie et de surface moyenne utilisaient le nombre de logements saisi dans le programme, même lorsque les bâtiments dessinés en contenaient un nombre différent.

**Maintenant :** Ils utilisent les logements des bâtiments dessinés.
