

## 2026-12-04 — Emprise des volumes modélisés, même chiffre partout
*Fusionné dans develop et dans main*

**Avant :** Le plan DWG et l'assistant pouvaient donner une emprise différente de la roue et du rapport, et l'emprise était présentée comme mesurée selon le Code de l'urbanisme.

**Maintenant :** Le plan, l'assistant, la roue et le rapport donnent la même emprise, nommée « Emprise des volumes modélisés » : les balcons et débords ne sont pas dessinés, ce n'est donc pas l'emprise au sol réglementaire.

---

## 2026-12-03 — Définition de l'emprise affichée
*Fusionné dans develop et dans main*

**Avant :** L'emprise était mesurée selon la définition nationale (projection verticale, débords inclus) sans le dire. La définition propre au PLU, quand le règlement en donne une, était seulement affichée dans le guide de lecture.

**Maintenant :** L'écran et les nouveaux PDF indiquent « Emprise mesurée selon R.420-1 (projection verticale, débords inclus) ». Quand le PLU donne sa propre définition, le point « Définition locale de l'emprise détectée — calcul à vérifier » apparaît. Rotarchi n'interprète pas les définitions locales. Les anciens rapports restent inchangés.

## 2026-11-30 — Aucune tolérance au-dessus de la limite
*Fusionné dans develop et dans main*

**Avant :** Un bâtiment pouvait dépasser la limite d'emprise de 0,5 m² et rester affiché comme conforme, et l'arrondi pouvait faire apparaître une valeur légèrement au-dessus de la limite comme si elle était pile dessus.

**Maintenant :** Tout dépassement, même minime, est affiché comme non conforme. Près de la limite, le chiffre est affiché avec deux décimales et arrondi en défaveur de l'utilisateur, si bien qu'un nombre d'apparence conforme n'est jamais affiché au-dessus du plafond. Si aucun bâtiment ne peut tenir sous un plafond très bas, la Version optimisée l'indique.
