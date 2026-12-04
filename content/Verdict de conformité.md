

## 2026-12-04 — Proche de la limite : à vérifier
*Fusionné dans develop et dans main*

**Avant :** Un dépassement de quelques centimètres d'une hauteur ou d'un retrait était toléré sans le dire.

**Maintenant :** Un dépassement de 1 à 5 cm s'affiche « Proche de la limite : à vérifier », avec l'écart (par exemple « 3 cm au-dessus de la limite »). La Version optimisée ne construit jamais au-dessus de la limite ; vérifié sur 33 projets de test, aucun ne change.

---

## 2026-12-04 — Calcul géométrique impossible : à vérifier
*Fusionné dans develop et dans main*

**Avant :** Quand le découpage d'un bâtiment par zone échouait, le rapport pouvait afficher « non conforme ».

**Maintenant :** Il affiche « À vérifier — calcul géométrique impossible ».

---

## 2026-12-04 — Score calculé sur les seuls contrôles évaluables
*Fusionné dans develop et dans main*

**Avant :** Un contrôle qui ne pouvait pas conclure (donnée manquante, règle inconnue) comptait comme un échec dans le score et dans le tableau de bord.

**Maintenant :** Le score porte sur les contrôles qui peuvent conclure ; il s'intitule « Conformité des contrôles évaluables », avec à côté le nombre de points à revoir. Le tableau de bord ne compte que les dépassements certains. Les rapports déjà émis gardent leur score.

---

## 2026-12-03 — Une vérification requise n'est plus un dépassement
*Fusionné dans develop et dans main*

**Avant :** Avant la génération du rapport, une ligne « Vérification requise », par exemple le vélo ou les places adaptées, pouvait être comptée parmi les indicateurs qui « dépassent leur limite ».

**Maintenant :** Elle est comptée parmi les points non concluants, jamais comme un dépassement. Les rapports existants sont marqués « à régénérer ».

## 2026-12-03 — Valeur saisie à la main : scénario ou règle confirmée
*Fusionné dans develop et dans main*

**Avant :** Une valeur d'emprise, de hauteur ou d'espaces verts saisie à la main rendait la règle « connue », même sans aucune source. Le projet pouvait alors être jugé « Conforme » sur un chiffre que personne n'avait vérifié dans le règlement.

**Maintenant :** Une valeur saisie sans source est une valeur de scénario : elle sert toujours à générer et à explorer le projet, mais la règle reste « Règle inconnue » et apparaît dans la liste des points à vérifier. Pour la confirmer, il suffit d'indiquer l'article, la page ou la zone vérifiés dans le champ « Source », désormais visible dans le formulaire de correction (par exemple « art. UB 9 » ou « Annexe A »). Un texte sans signification, comme « 1 » ou « ok », ne confirme rien : un avertissement s'affiche et la valeur reste une valeur de scénario. Si l'on modifie ensuite la valeur ou son unité, l'ancienne source est retirée : il faut la ressaisir pour confirmer la nouvelle valeur. Avec une source valable, la valeur est jugée normalement. Une règle inconnue n'est jamais présentée comme un échec, et le tableau des règles comme le bilan des espaces verts l'indiquent aussi.

**Reste à décider :** Cette distinction ne couvre que l'emprise au sol, la hauteur et les espaces verts. Les reculs, le stationnement, la pleine terre et le coefficient de biotope n'en bénéficient pas encore : une valeur saisie à la main y reste jugée comme avant (piste pour un prochain audit). Rotarchi vérifie la forme de la source, pas son contenu dans le règlement.

## 2026-12-03 — Règles inconnues sur un terrain à une seule zone
*Fusionné dans develop et dans main*

**Avant :** Sur un terrain couvert par une seule zone, une règle d'emprise, de hauteur ou d'espaces verts que Rotarchi n'avait pas pu lire (règle seulement dessinée sur la carte, valeur introuvable) était jugée avec la valeur saisie dans le projet. Le projet pouvait alors s'afficher « Conforme » et « Excellent ». Une zone lue mais sans règle connue, où aucun bâtiment n'était encore posé, ne déclenchait aucune vérification.

**Maintenant :** Une seule zone se comporte comme plusieurs : une règle inconnue affiche « Règle inconnue » (ni conforme, ni en échec) et la jauge de la roue ne la traite plus comme un plafond. Chaque zone lue dont une règle reste inconnue apparaît dans la liste « Vérifications requises », même avant de dessiner un bâtiment. Le scénario peut toujours être généré avec les valeurs saisies.


## 2026-12-01 — Libellés sans promesse de conformité
*Fusionné dans develop et dans main*

**Avant :** Le verdict pouvait afficher « Faisable » ou « Excellent », ce qui laissait croire à une conformité établie.

**Maintenant :** Le verdict dit « Conforme aux règles chiffrées contrôlées » ou « Règles chiffrées respectées — ce n'est pas un avis de conformité ». Une absence d'interdiction relevée est présentée comme un résultat de lecture, pas une conclusion juridique. Les décisions de calcul restantes sont listées dans les hypothèses de calcul.

**Reste à décider :** L'arrondi vers le bas des plafonds de stationnement reste à confirmer.

## 2026-12-01 — Revues enregistrées
*Fusionné dans develop et dans main*

**Avant :** Il n'existait aucun moyen de noter qu'une personne avait examiné un point à vérifier.

**Maintenant :** Le propriétaire ou un administrateur peut enregistrer une revue sur chaque point à vérifier (note, document et version examinés, lien vers un justificatif). Elle s'affiche « Revue enregistrée — non vérifiée par Rotarchi » avec le rôle et la date. Une revue ne change jamais le statut : le point reste à vérifier et le projet reste « Vérifications requises ». L'historique est conservé ; si le document change de version, la revue est signalée comme ancienne.

## 2026-11-30 — Points à vérifier hors de Rotarchi
*Fusionné dans develop et dans main*

**Avant :** Un projet pouvait afficher « Excellent » ou « Faisable » même lorsqu'une OAP, une servitude, une zone non lue ou un document d'urbanisme douteux s'appliquait à la parcelle, car Rotarchi ne les vérifiait tout simplement pas.

**Maintenant :** Ces obligations sont désormais listées sur la fiche de score et dans le rapport sous « À vérifier hors de Rotarchi ». Tant qu'il en reste, le projet est affiché comme « Vérifications requises », jamais comme pleinement conforme.

## 2026-11-30 — Règles inconnues et « non réglementé »
*Fusionné dans develop et dans main*

**Avant :** Une règle que Rotarchi ne pouvait pas lire dans une zone comptait comme validée. Une règle que le règlement ne fixe pas (« non réglementé ») restait « en attente » indéfiniment et empêchait le projet d'être jamais complet.

**Maintenant :** Une règle non lue dans une zone où le projet construit affiche « Règle inconnue » : la conformité n'est pas établie, mais ce n'est pas un échec non plus. « Non réglementé » est affiché tel quel et ne compte ni pour ni contre le score. La checklist du rapport avertit des règles qu'elle n'a pas pu juger au lieu d'affirmer que tout va bien.
