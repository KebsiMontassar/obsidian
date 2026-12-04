# Entrée des bâtiments

## 2026-12-02 — Le repère de l'entrée reste sur le bâtiment
*Fusionné dans develop et dans main*

**Avant :** Après avoir choisi l'entrée d'un bâtiment ou l'accès sur la rue, le point restait collé au même endroit de l'écran : en tournant ou en déplaçant la vue, il ne suivait plus le bâtiment.

**Maintenant :** Le repère reste sur la façade choisie (ou sur le point de la rue) quand on tourne, déplace ou zoome la vue.

## 2026-12-01 — Choisir la vraie entrée d'un bâtiment
*Fusionné dans develop et dans main*

**Avant :** Le bouton « Choisir l'entrée » ne choisissait pas l'entrée d'un bâtiment : il fixait seulement le point de la rue où arrivait la voie des voitures, n'acceptait qu'un clic à moins de 5 m d'une rue et annonçait un succès même quand aucune voie n'était tracée.

**Maintenant :** Chaque bâtiment peut avoir sa propre entrée : on clique sur son contour, la porte est dessinée à cet endroit et les chemins piétons et la voie jusqu'à la porte en partent. « Réinitialiser l'entrée » revient à la porte calculée. L'ancien bouton s'appelle « Choisir l'accès sur la rue » et explique clairement pourquoi aucune voie n'est tracée (pas de rue proche, pas de parking ni de rampe, voie impossible).

**Reste à décider :** Sur un bâtiment en L ou en U, la porte peut se placer sur la mauvaise façade quand deux façades regardent du même côté.
