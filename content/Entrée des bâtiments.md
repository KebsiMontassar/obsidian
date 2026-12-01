# Entrée des bâtiments

## 2026-12-01 — Choisir la vraie entrée d'un bâtiment
*Fusionné dans develop*

**Avant :** Le bouton « Choisir l'entrée » ne choisissait pas l'entrée d'un bâtiment : il fixait seulement le point de la rue où arrivait la voie des voitures, n'acceptait qu'un clic à moins de 5 m d'une rue et annonçait un succès même quand aucune voie n'était tracée.

**Maintenant :** Chaque bâtiment peut avoir sa propre entrée : on clique sur son contour, la porte est dessinée à cet endroit et les chemins piétons et la voie jusqu'à la porte en partent. « Réinitialiser l'entrée » revient à la porte calculée. L'ancien bouton s'appelle « Choisir l'accès sur la rue » et explique clairement pourquoi aucune voie n'est tracée (pas de rue proche, pas de parking ni de rampe, voie impossible).

**Reste à décider :** Sur un bâtiment en L ou en U, la porte peut se placer sur la mauvaise façade quand deux façades regardent du même côté.
