

## 2026-11-30 — Points à vérifier hors de Rotarchi
*Fusionné dans develop*

**Avant :** Un projet pouvait afficher « Excellent » ou « Faisable » même lorsqu'une OAP, une servitude, une zone non lue ou un document d'urbanisme douteux s'appliquait à la parcelle, car Rotarchi ne les vérifiait tout simplement pas.

**Maintenant :** Ces obligations sont désormais listées sur la fiche de score et dans le rapport sous « À vérifier hors de Rotarchi ». Tant qu'il en reste, le projet est affiché comme « Vérifications requises », jamais comme pleinement conforme.

## 2026-11-30 — Règles inconnues et « non réglementé »
*Fusionné dans develop*

**Avant :** Une règle que Rotarchi ne pouvait pas lire dans une zone comptait comme validée. Une règle que le règlement ne fixe pas (« non réglementé ») restait « en attente » indéfiniment et empêchait le projet d'être jamais complet.

**Maintenant :** Une règle non lue dans une zone où le projet construit affiche « Règle inconnue » : la conformité n'est pas établie, mais ce n'est pas un échec non plus. « Non réglementé » est affiché tel quel et ne compte ni pour ni contre le score. La checklist du rapport avertit des règles qu'elle n'a pas pu juger au lieu d'affirmer que tout va bien.
