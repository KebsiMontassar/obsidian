# Rapports

## 2026-12-04 — Logo figé dans le rapport et date de la synthèse
*Fusionné dans develop et dans main*

**Avant :** Un rapport déjà émis affichait toujours le logo actuel de l'organisation.

**Maintenant :** Chaque nouveau rapport garde le logo du moment où il a été généré ; si ce fichier a été remplacé depuis, le logo actuel est repris. La synthèse du projet indique « Synthèse actuelle du projet, mise à jour le … ».

---

## 2026-12-04 — Un seul bouton pour le rapport et un bandeau unique
*Fusionné dans develop et dans main*

**Avant :** Plusieurs bandeaux « pas à jour » s'empilaient dans le simulateur, et le rapport se générait par « Terminer », « Régénérer » ou un lien selon l'écran.

**Maintenant :** Un seul bandeau « Cette version n'est plus à jour » liste dans l'ordre ce qu'il faut faire (analyse, programme, rapport). Partout, un même bouton « Mettre à jour le rapport » (« Générer le rapport » la première fois) ; Rotarchi choisit seul le bon type de rapport.

---

## 2026-12-04 — Nouvelle version de calcul : anciens rapports obsolètes une fois
*Fusionné dans develop et dans main*

**Avant :** Les rapports existants avaient été calculés avec les règles précédentes.

**Maintenant :** Après ces changements, chaque rapport existant apparaît « Obsolète » une fois ; il suffit de le régénérer. Un rapport déjà émis s'ouvre et s'imprime toujours avec ses chiffres d'origine.

---

## 2026-12-04 — Deux enregistrements simultanés d'un même rapport
*Fusionné dans develop et dans main*

**Avant :** Deux générations du même rapport au même moment pouvaient s'écraser l'une l'autre.

**Maintenant :** La seconde est refusée avec un message clair ; aucune version n'est perdue en silence. La Version optimisée et ses réglages sont aussi créés à l'ouverture de la page, et non plus pendant son affichage.

---

## 2026-12-04 — Règle à périmètre modifiée : rapport et Version optimisée à refaire
*Fusionné dans develop et dans main*

**Avant :** Ajouter, modifier ou supprimer une règle dessinée sur la carte ne marquait ni le rapport ni la Version optimisée comme dépassés.

**Maintenant :** Le rapport passe « Obsolète » et la Version optimisée est recalculée.

---

## 2026-12-04 — Rapport refusé si les données sont illisibles
*Fusionné dans develop et dans main*

**Avant :** Des constantes ou une roue illisibles étaient remplacées par des valeurs par défaut sans prévenir.

**Maintenant :** Le rapport n'est pas généré et un message explique que les données de la version sont illisibles.

---

