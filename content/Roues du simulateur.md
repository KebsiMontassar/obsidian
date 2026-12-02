# Roues du simulateur

## 2026-12-02 — La SDP agrandit le bâtiment là où il y a de la place
*Fusionné dans develop*

**Avant :** Augmenter la SDP agrandissait le bâtiment de la même façon dans toutes les directions. Dès qu'un côté touchait la limite de la parcelle, rien ne grandissait, même s'il restait beaucoup de place de l'autre côté ou en profondeur. Un refus pouvait aussi prendre plusieurs minutes à s'afficher.

**Maintenant :** Quand l'agrandissement régulier ne suffit pas, Rotarchi essaie d'allonger ou d'élargir le bâtiment dans un seul sens, ou de le faire grandir depuis un côté ou un coin, et retient la forme la plus proche de la surface demandée, sans jamais sortir de la parcelle. Si aucune ne suffit, le refus s'affiche en moins d'une seconde avec la surface maximale qui tient sur le terrain.

## 2026-12-01 — Glissement fluide et hauteur par étages entiers
*Fusionné dans develop*

**Avant :** Après le changement de calcul de l'aperçu, glisser une roue était très lent, et relâcher la hauteur d'un bâtiment le ramenait à sa hauteur d'origine sans explication.

**Maintenant :** Le glissement est de nouveau fluide. La hauteur avance par étages entiers ; si l'étage de plus dépasse la hauteur autorisée (mesurée depuis le terrain naturel), la poignée s'arrête à la hauteur permise et un message explique le refus.

## 2026-12-01 — Ce qu'on voit en glissant est ce qu'on obtient
*Fusionné dans develop*

**Avant :** L'aperçu pendant le glissement ne suivait pas les mêmes règles que le résultat final, le résultat arrivait avec un délai de 0,7 s et les bornes des roues grimpaient sans redescendre.

**Maintenant :** L'aperçu, le résultat et la suggestion de maximum viennent du même calcul, avec les mêmes limites (parcelle, reculs, emprise par zone, hauteur depuis le terrain naturel, chevauchements). Le résultat s'applique dès qu'on relâche, et un seul « annuler » défait tout le geste. Les bornes restent fixes pendant le geste et suivent ensuite la valeur ; les roues des bâtiments ne sont plus toujours au milieu.

## 2026-12-01 — La conformité ne suit plus la roue pendant un glissement
*Fusionné dans develop*

**Avant :** Pendant qu'on faisait glisser une roue, les cartes de conformité et le score pouvaient sauter à la valeur d'aperçu avant que quoi que ce soit soit construit. Les roues de bâtiment n'affichaient aucune limite propre.

**Maintenant :** Pendant un glissement, les cartes de conformité et le score restent sur ce qui est réellement dessiné, et se mettent à jour quand le bâtiment change. La jauge de hauteur de chaque bâtiment affiche sa propre limite.

## 2026-11-30 — Glisser-déposer et objectifs
*Fusionné dans develop*

**Avant :** Les roues des bâtiments pouvaient modifier leurs limites pendant le glissement, et des valeurs d'objectif invalides (places de stationnement, logements) pouvaient être enregistrées.

**Maintenant :** Les limites sont fixes pendant tout le glissement, et les objectifs invalides sont refusés avec une explication.
