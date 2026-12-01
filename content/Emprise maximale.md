

## 2026-11-30 — Aucune tolérance au-dessus de la limite
*Fusionné dans develop*

**Avant :** Un bâtiment pouvait dépasser la limite d'emprise de 0,5 m² et rester affiché comme conforme, et l'arrondi pouvait faire apparaître une valeur légèrement au-dessus de la limite comme si elle était pile dessus.

**Maintenant :** Tout dépassement, même minime, est affiché comme non conforme. Près de la limite, le chiffre est affiché avec deux décimales et arrondi en défaveur de l'utilisateur, si bien qu'un nombre d'apparence conforme n'est jamais affiché au-dessus du plafond. Si aucun bâtiment ne peut tenir sous un plafond très bas, la Version optimisée l'indique.
