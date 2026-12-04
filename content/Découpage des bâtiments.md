# Découpage des bâtiments

## 2026-12-04 — Plus d'écart de 8 m imposé : seule la distance du PLU compte
*Fusionné dans develop et dans main*

**Avant :** La Version optimisée laissait au moins 8 m entre ses bâtiments, alors qu'aucune règle ne l'impose quand le PLU ne fixe pas de distance.

**Maintenant :** Par défaut, seuls les écarts exigés par le PLU s'appliquent. Le générateur essaie aussi la disposition avec 8 m et garde celle qui offre le plus de surface : retirer l'écart ne fait donc jamais perdre de logements. Sur 33 projets de test, 8 gagnent (par exemple de 20 à 30 logements), aucun ne perd. L'écart de 8 m reste disponible comme choix de conception dans une version modifiable. Sans distance dans le PLU, deux bâtiments peuvent être accolés (5 cm de joint).

---

## 2026-12-04 — Écart entre bâtiments : 8 m réglable, plus de demi-hauteur automatique
*Fusionné dans develop et dans main*

**Avant :** La Version optimisée écartait ses bâtiments d'au moins 8 m, ou de la moitié de leur hauteur si c'était plus, même quand le PLU ne le demandait pas.

**Maintenant :** La demi-hauteur n'est appliquée que si le PLU l'impose. L'écart de 8 m reste actif par défaut, et peut être désactivé dans les constantes d'une version modifiable ; sans cet écart, le rendement peut augmenter ou diminuer selon le terrain. Sur 33 projets de test, rien ne change avec le réglage par défaut.

**Décidé :** la Version optimisée garde le plafond de 3 sous-sols ; l'écart de 8 m n'étant pas une obligation légale, il n'est plus imposé (voir l'entrée ci-dessus).

---

## 2026-12-03 — Barres de 60 m : une limite technique, pas une règle
*Fusionné dans develop et dans main*

**Avant :** Avant de dessiner, Rotarchi estime les bâtiments comme des barres de 60 m au plus, sans le dire.

**Maintenant :** Le PDF précise qu'il s'agit d'une limitation technique temporaire de l'estimation, et non d'une règle d'urbanisme ou d'architecture. Les chiffres qui font foi sont ceux de la scène dessinée (Version optimisée ou version utilisateur).
