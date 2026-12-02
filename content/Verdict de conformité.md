

## 2026-12-01 — Libellés sans promesse de conformité
*Fusionné dans develop*

**Avant :** Le verdict pouvait afficher « Faisable » ou « Excellent », ce qui laissait croire à une conformité établie.

**Maintenant :** Le verdict dit « Conforme aux règles chiffrées contrôlées » ou « Règles chiffrées respectées — ce n'est pas un avis de conformité ». Une absence d'interdiction relevée est présentée comme un résultat de lecture, pas une conclusion juridique. Les décisions de calcul restantes sont listées dans les hypothèses de calcul.

**Reste à décider :** L'arrondi vers le bas des plafonds de stationnement reste à confirmer.

## 2026-12-01 — Revues enregistrées
*Fusionné dans develop*

**Avant :** Il n'existait aucun moyen de noter qu'une personne avait examiné un point à vérifier.

**Maintenant :** Le propriétaire ou un administrateur peut enregistrer une revue sur chaque point à vérifier (note, document et version examinés, lien vers un justificatif). Elle s'affiche « Revue enregistrée — non vérifiée par Rotarchi » avec le rôle et la date. Une revue ne change jamais le statut : le point reste à vérifier et le projet reste « Vérifications requises ». L'historique est conservé ; si le document change de version, la revue est signalée comme ancienne.

## 2026-11-30 — Points à vérifier hors de Rotarchi
*Fusionné dans develop*

**Avant :** Un projet pouvait afficher « Excellent » ou « Faisable » même lorsqu'une OAP, une servitude, une zone non lue ou un document d'urbanisme douteux s'appliquait à la parcelle, car Rotarchi ne les vérifiait tout simplement pas.

**Maintenant :** Ces obligations sont désormais listées sur la fiche de score et dans le rapport sous « À vérifier hors de Rotarchi ». Tant qu'il en reste, le projet est affiché comme « Vérifications requises », jamais comme pleinement conforme.

## 2026-11-30 — Règles inconnues et « non réglementé »
*Fusionné dans develop*

**Avant :** Une règle que Rotarchi ne pouvait pas lire dans une zone comptait comme validée. Une règle que le règlement ne fixe pas (« non réglementé ») restait « en attente » indéfiniment et empêchait le projet d'être jamais complet.

**Maintenant :** Une règle non lue dans une zone où le projet construit affiche « Règle inconnue » : la conformité n'est pas établie, mais ce n'est pas un échec non plus. « Non réglementé » est affiché tel quel et ne compte ni pour ni contre le score. La checklist du rapport avertit des règles qu'elle n'a pas pu juger au lieu d'affirmer que tout va bien.
