

## 2026-12-01 — La conformité ne suit plus la roue pendant un glissement
*Fusionné dans develop*

**Avant :** Pendant qu'on faisait glisser une roue, les cartes de conformité et le score pouvaient sauter à la valeur d'aperçu avant que quoi que ce soit soit construit. Les roues de bâtiment n'affichaient aucune limite propre.

**Maintenant :** Pendant un glissement, les cartes de conformité et le score restent sur ce qui est réellement dessiné, et se mettent à jour quand le bâtiment change. La jauge de hauteur de chaque bâtiment affiche sa propre limite.

## 2026-11-30 — Glisser-déposer et objectifs
*Fusionné dans develop*

**Avant :** Les roues des bâtiments pouvaient modifier leurs limites pendant le glissement, et des valeurs d'objectif invalides (places de stationnement, logements) pouvaient être enregistrées.

**Maintenant :** Les limites sont fixes pendant tout le glissement, et les objectifs invalides sont refusés avec une explication.
