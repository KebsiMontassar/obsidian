
## 2026-12-03 — Lieux de travail sans place et logements sans type
*Fusionné dans develop et dans main*

**Avant :** Un lieu de travail neuf sans place de stationnement n'avait aucune ligne d'accessibilité. Un programme de logement sans indication collectif ou individuel ne produisait rien. Le PDF pouvait afficher une limite de 0.

**Maintenant :** Le lieu de travail apparaît toujours, « À vérifier ». Un logement sans type affiche un point à vérifier : Rotarchi ne choisit pas la règle à la place de l'utilisateur. La limite inconnue s'affiche « Règle inconnue », jamais 0.

## 2026-12-03 — Lieux de travail existants
*Fusionné dans develop et dans main*

**Avant :** Tous les lieux de travail étaient traités comme des constructions neuves.

**Maintenant :** Pour les bureaux, industries et entrepôts, une question distingue la construction neuve, le bâtiment existant avec travaux et le bâtiment existant sans travaux. Avec travaux : « À vérifier », en citant le nouveau régime des bâtiments professionnels existants (en vigueur le 1er octobre 2026). Sans travaux : les exigences du neuf ne s'appliquent pas. Non renseigné : « À vérifier ». Aucun nombre de places adaptées n'est calculé.

## 2026-12-03 — Maisons individuelles : vente, location ou usage propre
*Fusionné dans develop et dans main*

**Avant :** Rotarchi exigeait une place adaptée par maison, mais n'en dessinait pas assez, si bien que la vérification échouait toujours.

**Maintenant :** Une question indique si les maisons sont destinées à la vente ou à la location, ou à l'usage propre du propriétaire. Vente ou location : une place adaptée par maison lorsque des places existent (permis déposés depuis le 1er avril 2016) ; pour l'étude, toutes les places de ces maisons sont dessinées adaptées, ce qui est prudent et dit dans le PDF. Usage propre : la règle ne s'applique pas. Non renseigné : « À vérifier ». Les règles des immeubles collectifs ne changent pas. De plus, une ligne de places adaptées n'est plus jamais « conforme » tant qu'un point reste à vérifier.

## 2026-12-01 — Places adaptées selon la catégorie du bâtiment
*Fusionné dans develop et dans main*

**Avant :** Le nombre de places adaptées était un pourcentage unique, et les places réellement prévues n'étaient jamais comparées à ce qui était exigé.

**Maintenant :** Le nombre exigé suit la catégorie du bâtiment : logements collectifs, maison individuelle, établissement recevant du public. Les places prévues sont comptées parmi les places utilisables, sur des niveaux réellement desservis ; sans ascenseur, le premier sous-sol porte toute l'exigence. Pour les lieux de travail, les textes d'application ne sont pas encore identifiés : le projet affiche « Vérifications requises », jamais un échec. Sans aucune place de stationnement, la ligne est « sans objet ». Chaque affichage rappelle que des dérogations restent possibles. La hauteur libre légale est de 2,00 m, 2,20 m étant une recommandation.

**Reste à décider :** Places visiteurs, places ouvertes au public et desserte du sous-sol par l'ascenseur n'ont pas encore de saisie.
