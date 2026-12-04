# Parkings extérieurs

## 2026-12-04 — Perméabilité jugée sur l'ensemble des parkings
*Fusionné dans develop et dans main*

**Avant :** La Version optimisée appliquait la règle des 500 m² parking par parking.

**Maintenant :** Comme le contrôle de conformité, elle juge l'ensemble des parkings du terrain : au-delà de 500 m² au total, chaque parking reçoit sa part perméable.

---

## 2026-12-03 — Toitures solaires ou végétalisées : bâtiments à usages mixtes
*Fusionné dans develop et dans main*

**Avant :** Chaque partie de bâtiment était jugée sur sa propre emprise, sans tenir compte de la part de surface de plancher occupée par les usages concernés.

**Maintenant :** Un bâtiment est jugé dans son ensemble : il est concerné quand au moins la moitié de sa surface de plancher est affectée aux usages visés par la loi (commerce, bureaux, industrie, entrepôt, santé, enseignement, sport…) et que son emprise dépasse 500 m². Ce jugement n'est définitif que pour les permis déposés à partir du 1er janvier 2025. Sans date de dépôt, avant 2025, ou avec un usage non classé : « À vérifier ». Le même résultat sert pour les parkings extérieurs. L'obligation de toiture elle-même reste non modélisée.

**Reste à décider :** les textes officiels ont été lus (la modification du 28 mai 2026 ne change pas le champ). Restent pour le juriste : les permis déposés en 2023 et 2024 (dates différentes entre la loi et le décret), la manière de mesurer l'emprise d'un bâtiment mixte, et le classement de certains usages (restaurants, hôtels, cinémas).

## 2026-12-01 — Parkings extérieurs de plus de 500 m² (L.111-19-1)
*Fusionné dans develop et dans main*

**Avant :** La règle sur les parkings extérieurs n'était qu'un avertissement générique, sans examen du champ d'application.

**Maintenant :** Rotarchi examine si un parking extérieur de plus de 500 m² est concerné, bâtiment par bâtiment et partie par partie, selon les usages réels ; un parking partagé entre parties visées et non visées est « à vérifier ». Il vérifie la part perméable (50 %) et l'ombrage (un arbre pour trois places, les ombrières restant possibles), rappelle les exemptions et solutions équivalentes prévues par la loi, et précise que certains articles viennent d'une copie non officielle : le résultat reste provisoire. Un parking peut être marqué « ouvert au public ». L'obligation d'ombrières au-delà de 1 500 m² est une simple information.

**Reste à décider :** Le classement des hôtels, centres de congrès, lieux de culte, salles de spectacle et locaux techniques reste à confirmer par le juriste.
