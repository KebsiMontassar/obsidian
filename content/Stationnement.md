## 2026-12-01 — Documentation du réglage de répartition du stationnement

## 2026-12-01 — Stationnement calculé sur les logements déclarés, écart signalé
*Fusionné dans develop*

**Avant :** Quand les bâtiments dessinés contenaient un autre nombre de logements que celui déclaré au programme, rien n'indiquait quel nombre servait au calcul du stationnement.

**Maintenant :** Le stationnement suit le nombre déclaré ; quand il diffère des bâtiments dessinés, ou que rien n'est déclaré, une note précise le nombre utilisé (par exemple « Stationnement calculé sur 14 logements déclarés ; la scène en contient 12. »).

*Fusionné dans develop*

**Avant :** L'ouverture de la fenêtre Documentation de la page Constantes plantait, car le réglage « Répartition du stationnement » n'avait aucune explication rédigée.

**Maintenant :** La fenêtre s'ouvre et explique le réglage : en Automatique, le stationnement est placé d'abord en surface et les sous-sols prennent le reste ; en « Moitié surface, moitié sous-sol », seule la moitié des places requises reste en surface. Un contrôle vérifie désormais que chaque réglage de cette page possède son explication en français et en anglais.



## 2026-11-30 — Pas de plafonds sans logements
*Fusionné dans develop*

**Avant :** Les plafonds nationaux de stationnement étaient appliqués même lorsque le projet n'avait aucun logement, ce qui pouvait donner une exigence trompeuse.

**Maintenant :** Sans logements, les plafonds ne sont pas appliqués, et Rotarchi indique que la base de calcul de l'exigence de stationnement est manquante.

## 2026-11-30 — Corrections du rapport
*Fusionné dans develop*

**Avant :** Le rapport pouvait attribuer à chaque niveau de sous-sol plus de places de stationnement qu'il n'en contient réellement, affichait la date de la dernière modification comme date d'analyse, et vérifiait les voies d'accès par rapport à la largeur par défaut au lieu de la règle et des pentes propres à la zone.

**Maintenant :** Les places par niveau s'additionnent au vrai total, la date d'analyse est celle de la fin de l'analyse, et les contrôles d'accès utilisent la largeur de la zone et les vraies pentes.
