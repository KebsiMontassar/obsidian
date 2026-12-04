# Assistant de simulation

## 2026-12-04 — Voies, places et bâtiments modifiables par l'assistant
*Fusionné dans develop et dans main*

**Avant :** L'assistant ne pouvait retirer qu'une voie à la fois et ne pouvait toucher ni à l'usage, ni aux dimensions, ni à l'orientation des bâtiments.

**Maintenant :** Il peut supprimer des voies (toutes, par type ou une seule), refaire toute la desserte, ajouter ou retirer des places, et changer l'usage, la largeur, la profondeur et l'orientation d'un bâtiment. Avant de supprimer plusieurs voies ou de refaire la desserte, il demande confirmation dans la discussion et n'agit qu'après « oui ». Quand une demande dépasse ses possibilités, il le dit.

**Reste à décider :** Ces nouveautés n'ont pas encore été essayées avec le vrai modèle de l'assistant (crédit Mistral épuisé en développement).

---

## 2026-12-04 — Suggestions adaptées au projet
*Fusionné dans develop et dans main*

**Avant :** Les suggestions de la discussion étaient fixes et parfois sans rapport avec le projet (« bâtiment 1 » sans bâtiment, sous-sol impossible).

**Maintenant :** Les suggestions dépendent de l'état du projet : créer un bâtiment quand il n'y en a pas, ajouter un sous-sol seulement s'il est possible, expliquer la conformité quand elle est calculée.

---

## 2026-12-04 — L'assistant connaît la conformité et le stationnement
*Fusionné dans develop et dans main*

**Avant :** L'assistant voyait la géométrie de la scène mais pas les résultats : logements, surface, besoin en places, verdicts.

**Maintenant :** Il reçoit un résumé des verdicts, des chiffres clés et du stationnement (besoin, places, manque), et le type, la largeur et le sens des voies. Il cite ces chiffres sans en inventer.

---

