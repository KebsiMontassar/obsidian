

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
