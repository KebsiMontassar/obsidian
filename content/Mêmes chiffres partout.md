

## 2026-12-04 — Surface de plancher, lots, espaces verts et imperméabilisation
*Fusionné dans develop et dans main*

**Avant :** La surface de plancher, le nombre de lots et les espaces verts étaient calculés ou arrondis de plusieurs façons selon l'écran.

**Maintenant :** La roue, la fenêtre de détail et le rapport affichent le même total. Le détail des surfaces (pleine terre, imperméable, eau, autres) s'additionne exactement à la surface du terrain.

---

## 2026-12-01 — Origine des valeurs et surfaces moyennes par bâtiment
*Fusionné dans develop et dans main*

**Avant :** La page des constantes ne montrait pas quand Rotarchi appliquait une autre valeur que celle saisie, et la surface moyenne du premier programme servait à tous les bâtiments.

**Maintenant :** La page des constantes indique la valeur réellement appliquée et son origine (minimum légal PMR, moyenne du programme, largeur exigée par le PLU). Chaque bâtiment utilise la surface moyenne du programme qu'il porte ; la parcelle utilise une moyenne pondérée.

## 2026-12-01 — Espaces verts sur la géométrie dessinée
*Fusionné dans develop et dans main*

**Avant :** Sur un terrain à plusieurs zones, la roue utilisait la surface cadastrale et la conformité la surface dessinée : les espaces verts pouvaient différer.

**Maintenant :** Tous les écrans utilisent la géométrie dessinée de la parcelle ; la surface cadastrale ne sert que s'il n'y a pas de dessin.

## 2026-12-01 — Un seul jeu de chiffres dans toute l'application
*Fusionné dans develop et dans main*

**Avant :** Le récapitulatif du projet affichait les estimations du moteur de génération (emprise, surface de plancher, stationnement), qui pouvaient différer du Simulateur, du rapport de variante et du PDF. Les avertissements enregistrés à la génération de la Version optimisée disparaissaient du récapitulatif.

**Maintenant :** Le récapitulatif, le Simulateur, le rapport de variante et le PDF lisent les mêmes chiffres, tirés des bâtiments dessinés : surface de plancher, surface habitable, logements, emprise, stationnement, espaces verts et verdict. Sans bâtiment dessiné, le récapitulatif affiche les chiffres du moteur, clairement marqués « Capacité théorique (estimation) ». Les avertissements de génération sont conservés. Quand aucune règle de stationnement n'a été lue, le récapitulatif le dit au lieu de masquer la ligne.

**Reste à décider :** Le stationnement réellement utilisable (places effectivement accessibles) arrive dans un sprint ultérieur ; pour l'instant le récapitulatif affiche les places prévues.
