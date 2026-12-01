

## 2026-12-01 — Espaces verts sur la géométrie dessinée
*Fusionné dans develop*

**Avant :** Sur un terrain à plusieurs zones, la roue utilisait la surface cadastrale et la conformité la surface dessinée : les espaces verts pouvaient différer.

**Maintenant :** Tous les écrans utilisent la géométrie dessinée de la parcelle ; la surface cadastrale ne sert que s'il n'y a pas de dessin.

## 2026-12-01 — Un seul jeu de chiffres dans toute l'application
*Fusionné dans develop*

**Avant :** Le récapitulatif du projet affichait les estimations du moteur de génération (emprise, surface de plancher, stationnement), qui pouvaient différer du Simulateur, du rapport de variante et du PDF. Les avertissements enregistrés à la génération de la Version optimisée disparaissaient du récapitulatif.

**Maintenant :** Le récapitulatif, le Simulateur, le rapport de variante et le PDF lisent les mêmes chiffres, tirés des bâtiments dessinés : surface de plancher, surface habitable, logements, emprise, stationnement, espaces verts et verdict. Sans bâtiment dessiné, le récapitulatif affiche les chiffres du moteur, clairement marqués « Capacité théorique (estimation) ». Les avertissements de génération sont conservés. Quand aucune règle de stationnement n'a été lue, le récapitulatif le dit au lieu de masquer la ligne.

**Reste à décider :** Le stationnement réellement utilisable (places effectivement accessibles) arrive dans un sprint ultérieur ; pour l'instant le récapitulatif affiche les places prévues.
