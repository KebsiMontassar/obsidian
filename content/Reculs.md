

## 2026-12-04 — Recul écrit en formule de hauteur : hypothèse confirmée par l'utilisateur
*Fusionné dans develop et dans main*

**Avant :** Quand le règlement fixe un recul par une formule de hauteur que Rotarchi ne sait pas lire (par exemple « H − 4 m »), la génération ne retenait que le minimum écrit, sans le dire clairement.

**Maintenant :** Dans l'analyse, sous l'extrait du règlement, l'utilisateur peut saisir et confirmer la distance retenue. La génération l'applique, jamais en dessous du minimum écrit. Le rapport indique « hypothèse non confirmée » ou « hypothèse confirmée par l'utilisateur », et le contrôle reste « à vérifier ». Le champ s'intitule « Distance retenue », car la formule n'est pas toujours une demi-hauteur. La mise à jour de la base de données nécessaire est appliquée.

---

## 2026-12-01 — Reculs écrits sous forme de formule de hauteur
*Fusionné dans develop et dans main*

**Avant :** Lorsque le règlement écrivait un recul sous forme de formule, comme « L ≥ (H − 3)/2 », Rotarchi traitait le nombre comme un minimum fixe ou supposait la moitié de la hauteur.

**Maintenant :** Lorsque Rotarchi ne peut pas lire une telle formule, le recul est affiché « non vérifiable », à contrôler à la main. Un bâtiment implanté en limite là où la règle le permet, ou un bâtiment qui enfreint clairement un autre recul, reçoit toujours une réponse ferme.
