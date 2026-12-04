# Stationnement

## 2026-12-04 — Nombre de sous-sols : une limite du générateur, réglable
*Fusionné dans develop et dans main*

**Avant :** Rotarchi ne créait jamais plus de 3 niveaux de sous-sol, sans le dire ni permettre de changer cette limite.

**Maintenant :** Le plafond (3 par défaut) se règle dans les constantes ; il est présenté comme une limite du générateur Rotarchi, pas comme une règle légale. L'alerte de hauteur de 2,20 m sous dalle est retirée : ce seuil ne concerne que la décence d'un logement.

---

## 2026-12-04 — Terrain sur plusieurs zones : estimation prudente
*Fusionné dans develop et dans main*

**Avant :** Le besoin affiché reprenait la zone la plus exigeante, sans le dire clairement.

**Maintenant :** Le besoin est présenté comme une « estimation prudente (zone la plus exigeante) », avec à côté le chiffre de la zone la moins exigeante.

---

## 2026-12-04 — Le stationnement suit le programme automatiquement
*Fusionné dans develop et dans main*

**Avant :** Changer le nombre de logements ou de commerces ne changeait pas les places dessinées ; il fallait relancer le placement à la main.

**Maintenant :** Les places en surface et en sous-sol suivent le besoin, à la hausse comme à la baisse, sans clic, avec la répartition habituelle. Les parkings dessinés à la main suivent aussi. Les accès sont refaits dans la même étape, annulable d'un coup. Un chiffre verrouillé demande confirmation.

---

## 2026-12-03 — Logements déclarés sans bâtiment dessiné
*Fusionné dans develop et dans main*

**Avant :** Quand des logements étaient déclarés au programme mais que la scène n'avait encore aucun bâtiment, aucun écart n'était signalé.

**Maintenant :** L'écart est signalé : « Stationnement calculé sur N logements déclarés ; la scène en contient 0 ».

## 2026-12-03 — Réduction de 30 % : limitée aux logements pour l'instant
*Fusionné dans develop et dans main*

**Avant :** La réduction de 30 % (véhicules électriques mis à disposition, autopartage de véhicules propres, aire de covoiturage proche) ne s'appliquait qu'aux logements, sans que l'utilisateur sache que cette limite était provisoire.

**Maintenant :** La réduction reste appliquée aux seuls logements, et les explications du programme précisent que son application aux autres destinations (bureaux, commerces, activités) reste à confirmer par un juriste. Les trois conditions restent des réponses séparées ; des bornes de recharge seules ne suffisent pas.

**Reste à décider :** Extension aux autres destinations et sens de « l'environnement immédiat » (questions pour un juriste).

## 2026-12-03 — Places utilisables et places dessinées
*Fusionné dans develop et dans main*

**Avant :** La roue, l'indicateur clé et la synthèse du rapport comptaient toutes les places dessinées comme places réalisées, même celles d'un sous-sol inaccessible (rayon de giration, rampe trop courte) ou d'un parking hors de la parcelle. La fiche de conformité, elle, ne comptait que les places utilisables : deux chiffres différents sur le même écran.

**Maintenant :** Partout où Rotarchi présente les places réalisées, il affiche les places utilisables. Quand certaines places dessinées ne sont pas utilisables, une note l'indique (« 18 utilisables sur 30 dessinées »). Les tableaux du rapport parlent de « places dessinées » lorsqu'ils comptent les places dessinées.

## 2026-12-03 — Réduction de 30 % : arrondi et trois conditions
*Fusionné dans develop et dans main*

**Avant :** La réduction de l'obligation de stationnement (article L.151-31) était arrondie au supérieur, ce qui pouvait donner moins que les 30 % prévus par la loi (33 places devenaient 24). Une seule question regroupait autopartage et covoiturage, et les véhicules électriques n'étaient pas proposés.

**Maintenant :** L'obligation réduite est arrondie à l'inférieur, donc la réduction atteint toujours au moins 30 % (33 places deviennent 23). Trois questions distinctes reprennent les conditions de la loi : véhicules électriques mis à disposition avec recharge adaptée, véhicules propres en autopartage, aire de covoiturage existante à proximité immédiate. Des bornes seules, sans véhicules mis à disposition, ne suffisent pas. Le détail du calcul indique la condition déclarée. Pour un projet existant où ces nouvelles questions n'ont pas de réponse, la réduction est signalée « à vérifier ».

**Reste à décider :** Faut-il appliquer la réduction aux autres destinations que le logement ? Que recouvre « l'environnement immédiat » ? (questions pour un juriste)

## 2026-12-02 — La Version optimisée pose aussi son parking dans toute la parcelle
*Fusionné dans develop et dans main*

**Avant :** La Version optimisée posait son parking de surface uniquement dans la zone constructible, à 2 m des bâtiments, alors que la roue du Simulateur pouvait déjà utiliser toute la parcelle à 1 m.

**Maintenant :** La Version optimisée suit la même règle : parking de surface dans toute la parcelle, à 1 m des bâtiments, toujours desservi et en respectant le minimum d'espaces verts. Sur plusieurs projets, cela donne plus de places en surface et parfois un sous-sol en moins. Les Versions optimisées existantes changent à leur prochaine régénération.

## 2026-12-02 — Parking de surface posé partout dans la parcelle
*Fusionné dans develop et dans main*

**Avant :** Le parking posé automatiquement devait tenir dans la zone constructible, après les reculs du PLU, toujours sous la même orientation et avec au moins deux rangées de places. Sur un petit terrain, Rotarchi annonçait souvent « pas la place », même pour deux places, alors qu'on pouvait en poser à la main.

**Maintenant :** Le parking de surface peut occuper toute la parcelle, hors bâtiments, voies et arbres, en gardant 1 m autour des bâtiments (les reculs du PLU visent les bâtiments, pas le stationnement de surface). Rotarchi essaie plusieurs orientations alignées sur les bords du terrain, pose une seule rangée pour quelques places, et quand le nombre demandé ne tient pas, pose le plus grand parking possible au lieu de rien.

**Reste à décider :** Un PLU qui impose de planter la bande de recul sur rue n'est pas vérifié.

## 2026-12-02 — Arrondi des plafonds légaux confirmé
*Fusionné dans develop et dans main*

**Avant :** Un plafond légal fractionnaire était arrondi vers le bas (16,5 places donnaient 16), mais c'était une lecture proposée, signalée « à confirmer ».

**Maintenant :** Le responsable produit a confirmé cette règle : un plafond est un maximum, il est toujours arrondi vers le bas pour ne jamais exiger plus que la loi. La mention « à confirmer » a disparu des hypothèses de calcul.

## 2026-12-01 — Documentation du réglage de répartition du stationnement

## 2026-12-01 — Barème incomplet et suggestion de réduction
*Fusionné dans develop et dans main*

**Avant :** Une destination sans règle de stationnement comptait pour zéro place, et la suggestion « réduire le nombre de logements » appliquait un simple ratio.

**Maintenant :** Une destination sans règle lue est listée et le stationnement est « à vérifier », jamais conforme par oubli. La suggestion recalcule le besoin avec les mêmes étapes (catégories, réduction, plafond). Sur un terrain à plusieurs zones, le ratio le plus exigeant est présenté comme une hypothèse de calcul : un manque qui n'existe que sous cette hypothèse est « à vérifier ».

## 2026-12-01 — Catégories de logements et plafonds légaux
*Fusionné dans develop et dans main*

**Avant :** Tous les logements suivaient la même règle ; seul le logement social avait un plafond, et l'ordre entre réduction et plafond n'était pas montré.

**Maintenant :** Le programme indique combien de logements sont locatifs aidés par l'État, LLI, BRS ou logements-foyers (le reste est du logement libre), ainsi que les résidences pour personnes âgées ou étudiantes avec leur capacité. Le calcul suit toujours l'ordre : obligation du PLU, puis réduction pour autopartage, puis plafond légal, et chaque étape est affichée. LLI, BRS et logements-foyers ne sont jamais plafonnés à 0,5 place. Un plafond légal est arrondi vers le bas, pour ne jamais exiger plus que la loi. Quand une condition n'est pas connue (distance aux transports, qualité de la desserte), le résultat est « à vérifier ».

## 2026-12-01 — Places exigées, dessinées et réellement utilisables
*Fusionné dans develop et dans main*

**Avant :** Rotarchi comptait toutes les places dessinées comme conformes, même celles d'un sous-sol où l'on ne peut pas manœuvrer, d'une rampe trop courte ou d'un parking hors de la parcelle. Quand la Version optimisée ne logeait pas tout le stationnement, elle ne disait pas pourquoi.

**Maintenant :** Rotarchi distingue les places exigées, les places dessinées et les places réellement utilisables, et dit pourquoi une place ne compte pas (manœuvre impossible, rampe, hors parcelle). Les places non utilisables restent visibles comme capacité théorique. La Version optimisée élargit le sous-sol quand le bâtiment est trop étroit pour manœuvrer, et indique la raison quand des places manquent (pas de place, rampe bloquée, sous-sol désactivé, nombre de niveaux maximal atteint). Les sous-sols sont limités à 3 niveaux.

**Reste à décider :** Aucun contrôle ne vérifie encore qu'un parking est relié à une voie.

## 2026-12-01 — Stationnement calculé sur les logements déclarés, écart signalé
*Fusionné dans develop et dans main*

**Avant :** Quand les bâtiments dessinés contenaient un autre nombre de logements que celui déclaré au programme, rien n'indiquait quel nombre servait au calcul du stationnement.

**Maintenant :** Le stationnement suit le nombre déclaré ; quand il diffère des bâtiments dessinés, ou que rien n'est déclaré, une note précise le nombre utilisé (par exemple « Stationnement calculé sur 14 logements déclarés ; la scène en contient 12. »).

*Fusionné dans develop et dans main*

**Avant :** L'ouverture de la fenêtre Documentation de la page Constantes plantait, car le réglage « Répartition du stationnement » n'avait aucune explication rédigée.

**Maintenant :** La fenêtre s'ouvre et explique le réglage : en Automatique, le stationnement est placé d'abord en surface et les sous-sols prennent le reste ; en « Moitié surface, moitié sous-sol », seule la moitié des places requises reste en surface. Un contrôle vérifie désormais que chaque réglage de cette page possède son explication en français et en anglais.



## 2026-11-30 — Pas de plafonds sans logements
*Fusionné dans develop et dans main*

**Avant :** Les plafonds nationaux de stationnement étaient appliqués même lorsque le projet n'avait aucun logement, ce qui pouvait donner une exigence trompeuse.

**Maintenant :** Sans logements, les plafonds ne sont pas appliqués, et Rotarchi indique que la base de calcul de l'exigence de stationnement est manquante.

## 2026-11-30 — Corrections du rapport
*Fusionné dans develop et dans main*

**Avant :** Le rapport pouvait attribuer à chaque niveau de sous-sol plus de places de stationnement qu'il n'en contient réellement, affichait la date de la dernière modification comme date d'analyse, et vérifiait les voies d'accès par rapport à la largeur par défaut au lieu de la règle et des pentes propres à la zone.

**Maintenant :** Les places par niveau s'additionnent au vrai total, la date d'analyse est celle de la fin de l'analyse, et les contrôles d'accès utilisent la largeur de la zone et les vraies pentes.
