

## 2026-12-04 — Champ « date de dépôt du permis » retiré
*Fusionné dans develop et dans main*

**Avant :** Le projet et chaque programme demandaient une date de dépôt du permis.

**Maintenant :** Le champ a disparu des formulaires ; seule la date de l'étude compte.

---

## 2026-12-03 — La date de dépôt du projet prime
*Fusionné dans develop et dans main*

**Avant :** Quand les programmes avaient des dates de dépôt différentes, l'avertissement restait affiché même après la saisie d'une date de dépôt pour le projet.

**Maintenant :** La date de dépôt du projet est la référence. Une fois saisie, l'avertissement disparaît, et les champs de date des programmes indiquent « Remplacée par la date de dépôt du projet si renseignée ». Chaque règle garde ses propres dates d'entrée en vigueur. Sans date de dépôt, plusieurs règles restent « À vérifier » (vélo, toitures, places adaptées des maisons, ascenseur).

## 2026-12-01 — Correction de la liste des projets
*Fusionné dans develop et dans main*

**Avant :** Après l'ajout de la date de dépôt du permis, la liste des projets ne s'affichait plus.

**Maintenant :** La liste des projets s'affiche de nouveau avec la date de dépôt.

## 2026-12-01 — Une date de dépôt du permis pour tout le projet
*Fusionné dans develop et dans main*

**Avant :** Il n'existait pas de date de dépôt du permis ; les règles qui en dépendent ne pouvaient pas être vérifiées.

**Maintenant :** Le projet a une date de dépôt du permis unique, modifiable dans l'étape Informations, qui peut rester vide. Une date saisie dans un programme sert encore en attendant. Si les dates diffèrent entre programmes, le projet affiche « à vérifier ».
