# Programme des versions

## 2026-12-02 — Avertissement quand une version suit un ancien programme
*Fusionné dans develop et dans main*

**Avant :** Une version gardait le programme du moment où elle avait été créée. Si le programme du projet changeait ensuite (par exemple de commerce à logement), seule la Version optimisée suivait ; les autres versions gardaient silencieusement les anciens usages, ce qui donnait des chiffres incompréhensibles (surface habitable à 0, déficit de logements).

**Maintenant :** Une version créée avec un ancien programme affiche un avertissement qui indique l'ancien et le programme actuel. Le bouton « Appliquer le programme actuel » change l'usage des étages sans toucher au bâtiment, et un seul « Annuler » revient en arrière. La Version optimisée n'est jamais concernée ; un utilisateur en lecture seule voit l'avertissement sans le bouton.

