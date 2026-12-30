# Audit de DosiPrev, v4.6 vers v5.0

30 décembre 2026. Comparaison avec l'arrêté du 16 novembre 2023, l'annexe électronique OIR 2022 de la CIPR, les exemples publiés par la SFRP et l'ASNR, et les présentations publiques de MIODOSE. Le logiciel MIODOSE lui-même n'a pas été exécuté : il n'est pas public.

## Erreurs qui changeaient la dose

| Constat dans la v4.6 | Effet | v5.0 |
|---|---|---|
| Fractions m(t) approximatives, sans source. Sur 1 643 points comparés à la CIPR, écart médian d'un facteur 13, supérieur à 10 dans 57 % des cas | Uranium type F, urines à J+90 : fraction 1 660 fois trop élevée, donc dose sous-estimée d'autant | Fonctions CIPR chargées par l'utilisateur ; sinon, aucune dose à partir d'une mesure |
| Am-241, Cm-244, Cf-252, Np-237, Pu-238 restés sur d'anciennes valeurs alors que « OIR » était affiché | Inhalation type M surestimée de 3,4 à 4,9 fois | Valeurs de l'arrêté |
| Ir-192, K-40 et Th-232 dans le même cas | Th-232 : 4,3·10⁻⁵ au lieu de 8,2·10⁻⁶ (M) | Valeurs de l'arrêté |
| Plaie : coefficient d'ingestion ou ancienne valeur | Am-241 sous-estimé 3 fois, Pu-239 5 fois, U-238 34 fois | Coefficient d'injection CIPR, ou majorant e(ingestion) ÷ fA |
| Chaîne du Th-232 : sept coefficients périmés | Pb-212 sous-estimé 5 fois, Th-228 surestimé 3,6 fois | Valeurs de l'arrêté |
| Peau : fraction absorbée appliquée au coefficient d'ingestion | Absorption comptée deux fois | Appliquée au coefficient d'injection |
| « Dose ajustée » multipliée par 1,2 à 2 selon un score de radiosensibilité | Sans base scientifique : E(50) est définie pour une personne de référence | Supprimé, remplacé par des points d'attention |
| Réduction de dose par le DTPA calculée par une formule attribuée à tort au NCRP 161 | Résultat invérifiable | Hypothèse choisie par l'utilisateur, comme l'efficacité personnalisable de MIODOSE |

## Autres corrections

- « Dose létale » à partir de 500 mSv : faux pour une dose efficace engagée. Repères refaits à 0,1, 1, 5 et 20 mSv.
- DMD jugée « acceptable » jusqu'à 6 mSv : l'objectif est de 1 mSv.
- État « personnalisé » d'une chaîne : calculait en fait l'équilibre complet.
- DTPA proposé pour le neptunium : retiré, efficacité non établie.
- Option CIPR 68 retirée : arrêté de 2003 abrogé, et plusieurs valeurs saisies étaient inexactes.
- Classement en catégorie A « impératif » selon un score : contraire à l'article R. 4451-57.
- Pourcentages de répartition par organe sans source : remplacés par une liste qualitative.
- Fragment de code `id="ph">` visible en bas de page.

## Ajouts

- DAMA 1 µm, toutes les formes chimiques de l'arrêté, 12 radionucléides (Co-58, U-234, Pu-241, Lu-177, Ac-225, Pb-212, Ra-223, Y-90, I-123, In-111, Pb-210, Th-228).
- Facteur de protection respiratoire, DMD à mi-intervalle, thème clair ou sombre, polices intégrées (Atkinson Hyperlegible, licence OFL), aucun appel réseau.

## Méthode

Les 67 radionucléides du fichier (48 proposés et les descendants des chaînes) ont été extraits de l'arrêté, puis recoupés un à un avec l'annexe CIPR, à 5 et 1 µm : aucun écart. Dans le texte publié en ligne, la valeur du K-40 type M à 5 µm est mal placée ; 5,8·10⁻⁹ est confirmée par la CIPR.

## Points à faire valider par un expert

1. Le choix du défaut réglementaire (type M pour le césium, par exemple) face aux pratiques de terrain.
2. Les fractions d'absorption par la peau et les muqueuses : hypothèses sans source.
3. Le facteur 50 proposé pour les urines sous DTPA.
4. Les SF proposés par type d'examen.
