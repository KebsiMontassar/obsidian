# Roues du simulateur

## 2026-12-04 — Cadenas des chiffres de la roue : confirmation avant tout changement
*Fusionné dans develop et dans main*

**Avant :** Verrouiller une place de parking ou un nombre de logements n'empêchait pas une réorganisation, le placement du parking ou l'assistant de le modifier sans prévenir.

**Maintenant :** Quand une action changerait un chiffre verrouillé, une fenêtre le nomme et propose « Déverrouiller et appliquer » ou « Annuler ». « Annuler » ne change rien. L'assistant ne peut pas déverrouiller.

---

## 2026-12-04 — Plus de cadenas sur les éléments du plan
*Fusionné dans develop et dans main*

**Avant :** Un bâtiment, un parking, une voie ou un arbre pouvait être verrouillé : les changements automatiques le laissaient en place.

**Maintenant :** Rien n'est figé sur le plan : tout changement automatique peut déplacer n'importe quel élément, et l'utilisateur annule ou rétablit avec Annuler / Rétablir. Les anciens projets avec des éléments verrouillés s'ouvrent normalement.

---

## 2026-12-02 — Réorganisation autour des objets verrouillés et pour le stationnement
*Fusionné dans develop et dans main*

**Avant :** La réorganisation automatique ne traitait que les logements et la surface de plancher, et ne se lançait pas du tout dès qu'un bâtiment était verrouillé ; la valeur demandée revenait parfois en arrière sans message.

**Maintenant :** Les bâtiments et objets verrouillés restent exactement en place : le nouveau plan s'organise autour d'eux en respectant l'écart réglementaire, et leurs surfaces comptent dans la cible. Les places en surface et en sous-sol déclenchent aussi une réorganisation quand elles ne tiennent pas (bâtiment plus compact, niveaux de sous-sol en plus, jusqu'à trois). Rotarchi ne réduit jamais les logements ni la surface de plancher pour faire de la place au stationnement, et dit toujours pourquoi une demande ne peut pas être satisfaite.

## 2026-12-02 — Réorganisation automatique du plan
*Fusionné dans develop et dans main*

**Avant :** Quand on demandait plus de logements ou de surface de plancher, Rotarchi ne faisait qu'agrandir le bâtiment là où il était. S'il était mal placé ou mal orienté, la demande était refusée, même si un autre plan aurait permis de l'atteindre.

**Maintenant :** Si la cible ne tient pas en agrandissant sur place, Rotarchi réorganise le plan tout seul quand on relâche la roue : il replace et réoriente le bâtiment dans la zone constructible, ajuste son emprise et ses étages, et refait parkings et voies, en gardant les usages des étages, les arbres existants et les objets verrouillés. Un message résume ce qui a changé et un seul « Annuler » revient au plan d'avant. Si la cible est hors de portée, rien n'est appliqué : Rotarchi propose le maximum atteignable en réorganisant.

**Reste à décider :** Les voies ou parkings dessinés à la main sont refaits par la réorganisation (les verrouiller pour les garder).

## 2026-12-02 — La SDP agrandit le bâtiment là où il y a de la place
*Fusionné dans develop et dans main*

**Avant :** Augmenter la SDP agrandissait le bâtiment de la même façon dans toutes les directions. Dès qu'un côté touchait la limite de la parcelle, rien ne grandissait, même s'il restait beaucoup de place de l'autre côté ou en profondeur. Un refus pouvait aussi prendre plusieurs minutes à s'afficher.

**Maintenant :** Quand l'agrandissement régulier ne suffit pas, Rotarchi essaie d'allonger ou d'élargir le bâtiment dans un seul sens, ou de le faire grandir depuis un côté ou un coin, et retient la forme la plus proche de la surface demandée, sans jamais sortir de la parcelle. Si aucune ne suffit, le refus s'affiche en moins d'une seconde avec la surface maximale qui tient sur le terrain.

## 2026-12-01 — Glissement fluide et hauteur par étages entiers
*Fusionné dans develop et dans main*

**Avant :** Après le changement de calcul de l'aperçu, glisser une roue était très lent, et relâcher la hauteur d'un bâtiment le ramenait à sa hauteur d'origine sans explication.

**Maintenant :** Le glissement est de nouveau fluide. La hauteur avance par étages entiers ; si l'étage de plus dépasse la hauteur autorisée (mesurée depuis le terrain naturel), la poignée s'arrête à la hauteur permise et un message explique le refus.

## 2026-12-01 — Ce qu'on voit en glissant est ce qu'on obtient
*Fusionné dans develop et dans main*

**Avant :** L'aperçu pendant le glissement ne suivait pas les mêmes règles que le résultat final, le résultat arrivait avec un délai de 0,7 s et les bornes des roues grimpaient sans redescendre.

**Maintenant :** L'aperçu, le résultat et la suggestion de maximum viennent du même calcul, avec les mêmes limites (parcelle, reculs, emprise par zone, hauteur depuis le terrain naturel, chevauchements). Le résultat s'applique dès qu'on relâche, et un seul « annuler » défait tout le geste. Les bornes restent fixes pendant le geste et suivent ensuite la valeur ; les roues des bâtiments ne sont plus toujours au milieu.

## 2026-12-01 — La conformité ne suit plus la roue pendant un glissement
*Fusionné dans develop et dans main*

**Avant :** Pendant qu'on faisait glisser une roue, les cartes de conformité et le score pouvaient sauter à la valeur d'aperçu avant que quoi que ce soit soit construit. Les roues de bâtiment n'affichaient aucune limite propre.

**Maintenant :** Pendant un glissement, les cartes de conformité et le score restent sur ce qui est réellement dessiné, et se mettent à jour quand le bâtiment change. La jauge de hauteur de chaque bâtiment affiche sa propre limite.

## 2026-11-30 — Glisser-déposer et objectifs
*Fusionné dans develop et dans main*

**Avant :** Les roues des bâtiments pouvaient modifier leurs limites pendant le glissement, et des valeurs d'objectif invalides (places de stationnement, logements) pouvaient être enregistrées.

**Maintenant :** Les limites sont fixes pendant tout le glissement, et les objectifs invalides sont refusés avec une explication.
