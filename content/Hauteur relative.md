

## 2026-11-30 — La hauteur relative devient un contrôle de conformité
*Fusionné dans develop et dans main*

**Avant :** La règle de « hauteur relative » (hauteur comparée à la largeur de la rue en façade) ne produisait qu'un avertissement dans la vue 3D, et était silencieusement ignorée lorsque la largeur de la rue était inconnue.

**Maintenant :** Elle figure désormais comme ligne dans la liste de conformité et dans le rapport. Lorsque la largeur de la rue ou les côtés de la parcelle sont inconnus, elle est affichée « non vérifiable », jamais comme conforme.
