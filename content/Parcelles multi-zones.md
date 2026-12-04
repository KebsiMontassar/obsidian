

## 2026-12-04 — Limite de hauteur propre à chaque bâtiment dans le rapport
*Fusionné dans develop et dans main*

**Avant :** Le tableau du terrain imprimait pour tous les bâtiments la hauteur la plus basse des zones, et pouvait déclarer « non conforme » un bâtiment conforme dans sa propre zone.

**Maintenant :** Chaque bâtiment est comparé à la limite de la zone où il se trouve.

---

## 2026-12-03 — Surface mesurée et précision des zones
*Fusionné dans develop et dans main*

**Avant :** Sur un terrain à plusieurs zones dont aucune règle n'était connue, la ligne affichait 0 m² pour l'emprise ou les espaces verts. Les surfaces par zone différaient aussi légèrement, de moins de 1 m², entre la roue et la vérification de conformité.

**Maintenant :** La surface réellement mesurée est affichée, avec la limite « Règle inconnue ». La roue et la vérification utilisent la même mesure et une précision plus fine.

## 2026-12-01 — Même calcul sur une ou plusieurs zones
*Fusionné dans develop et dans main*

**Avant :** Sur un terrain à plusieurs zones, la Version optimisée ne construisait que sur la première partie du terrain, et le placement des bâtiments ne suivait pas les mêmes règles qu'avec une seule zone.

**Maintenant :** La Version optimisée utilise toutes les parties du terrain en respectant le plafond d'emprise de chaque zone, et le placement suit les mêmes règles dans tous les cas.

## 2026-12-01 — Chaque zone garde ses propres règles
*Fusionné dans develop et dans main*

**Avant :** Une zone qui ne réglemente pas un point (emprise, hauteur, espaces verts) reprenait silencieusement la valeur de l'autre zone. Une règle de hauteur donnée uniquement sur le plan de zonage était ignorée.

**Maintenant :** Une zone « non réglementé » n'a pas de limite propre : son plafond d'emprise est sa propre surface constructible. Une règle de hauteur présente uniquement sur le plan est traitée comme inconnue, et la suggestion de hauteur issue du plan est toujours proposée.

**Reste à décider :** Les zones non lues utilisent encore la valeur du projet lorsque la Version optimisée les construit, par prudence.

## 2026-12-01 — Un secteur par zone
*Fusionné dans develop et dans main*

**Avant :** Une seule réponse de secteur (par exemple « Nh ») pouvait être conservée par projet ; répondre pour une deuxième zone effaçait la première.

**Maintenant :** Chaque zone garde sa propre réponse de secteur.

## 2026-11-30 — Totaux par zone
*Fusionné dans develop et dans main*

**Avant :** Sur une parcelle à cheval sur plusieurs zones, le total global pouvait additionner la surface bâtie d'une zone « non réglementé » sans sa limite, affichant par exemple 450 m² face à une limite de 200 m² marquée « Conforme ».

**Maintenant :** Les totaux n'additionnent que les zones dont la règle est connue, si bien que le chiffre et sa limite correspondent toujours. Une zone dont la règle n'a pas été lue est affichée « règle non lue », jamais jugée par rapport à une valeur empruntée à une autre zone.
