# ☢️ RadioPrev Pro

**La radioprotection, de l'évaluation à la décision.**

Suite de 5 outils web de radioprotection pour les médecins du travail, les infirmiers en santé au travail et les PCR (personnes compétentes en radioprotection) : dosimétrie interne, exposition externe, décontamination, suivi dosimétrique et surveillance d'ambiance.

Chaque module est une page HTML autonome. Il n'y a rien à installer, aucun serveur à faire tourner, et aucune donnée n'est envoyée sur Internet.

> ⚠️ **Outil d'aide à la décision.** RadioPrev Pro ne remplace ni l'expertise d'un professionnel qualifié, ni les logiciels de référence (MIODOSE, IRSN). Toute dose réglementaire doit être confirmée par un organisme agréé.

---

## Les modules

| # | Module | Rôle | Version |
|---|---|---|---|
| 1 | **DosiPrev** | Dosimétrie interne : dose efficace engagée E(50) après incorporation | v5.0 |
| 2 | **IrradPrev** | Exposition externe : γ, rayons X, β peau, neutrons, écrans, zonage | v1.1 |
| 3 | **DecoPrev** | Décontamination : triage des radio-victimes, décorporation, plaie contaminée | v1.0 |
| 4 | **SuiviDosi** | Suivi dosimétrique : registre individuel, catégorie A/B, aptitude, ESS | v1.0 |
| 5 | **AmbiPrev** | Surveillance d'ambiance : DAC/LDCA, contamination surfacique, radon | v1.0 |

### 1. DosiPrev — dosimétrie interne
- 48 radionucléides, 5 voies d'entrée, toutes les formes chimiques de l'arrêté.
- Coefficients de l'**arrêté du 16 novembre 2023** (annexe III), DAMA 5 µm et 1 µm.
- Interprétation des mesures (urines, selles, corps entier, thyroïde, poumons) avec les **fonctions m(t) officielles de la CIPR**, à charger une fois depuis icrp.org.
- Ajustement multi-mesures : maximum de vraisemblance log-normal, χ² et p-value, comparaison des formes chimiques.
- Dose minimale détectable (DMD) et comparaison des intervalles de surveillance.
- Quatre chaînes de filiation, mélanges d'uranium, check-list du médecin.
- Auto-contrôle : 29 vérifications, dont les exemples publiés par la SFRP et l'ASNR.

### 2. IrradPrev — exposition externe
- 15 sources γ (constantes Γ), 16 configurations de rayons X (médical, dentaire, vétérinaire, industriel).
- Dose β à la peau Hp(0,07), 5 sources de neutrons.
- Écrans : plomb, fer, béton, eau, verre ; couches de demi-atténuation (CDA) fixes pour le γ, interpolées selon le kV pour les X.
- Temps de séjour maximal, zonage réglementaire, niveaux de référence diagnostiques (NRD), rayonnement diffusé.

### 3. DecoPrev — décontamination
- Arbre de triage des radio-victimes (UA / UR / DI).
- Décontamination externe sur 8 zones du corps.
- Traitements décorporants pour 11 radionucléides (DTPA, KI, bleu de Prusse…).
- Prise en charge d'une plaie contaminée, 6 protocoles selon la situation.

### 4. SuiviDosi — suivi dosimétrique
- Registre individuel : Hp(10), Hp(0,07), Hp(3), E(50), neutrons.
- Cumul annuel avec jauges et histogramme, classement en catégorie A ou B.
- Check-list d'aptitude médicale, évaluation des événements significatifs (ESS) sur 4 niveaux.

### 5. AmbiPrev — surveillance d'ambiance
- DAC et LDCA pour 16 radionucléides, besoin d'un appareil de protection respiratoire (APR).
- Contamination surfacique (mesure directe et frottis).
- Radon : dose, niveaux de référence, zone à potentiel radon 3 (Limousin).
- Zonage réglementaire sur 5 niveaux.

---

## Démarrage rapide

**En ligne :** ouvrir la page d'accueil du dépôt sur GitHub Pages.

**Hors ligne :**
1. Télécharger le dépôt (bouton **Code → Download ZIP**).
2. Décompresser le dossier.
3. Double-cliquer sur `index.html`.

Tout fonctionne dans un navigateur récent (Chrome, Edge, Firefox, Safari), sur ordinateur comme sur téléphone.

---

## Structure du dépôt

```
RadioPrev-Pro/
├── index.html          ← page d'accueil (tableau de bord RadioPrev Pro)
├── DosiPrev.html
├── IrradPrev.html
├── DecoPrev.html
├── SuiviDosi.html
├── AmbiPrev.html
├── assets/
│   └── logo.png        ← logo (480 px, fond transparent)
└── README.md
```

> Le logo de la page d'accueil est **intégré directement dans le fichier HTML**. La page s'affiche donc avec son logo même sans le dossier `assets/`. Le fichier `assets/logo.png` sert à réutiliser le logo dans les autres modules.

Pour que les cartes de l'accueil ouvrent les modules sur GitHub Pages, chaque lien doit pointer vers le fichier du dépôt, par exemple `href="DosiPrev.html"`.

---

## Personnaliser la page d'accueil

### Changer le logo
Dans `index.html`, repérer la balise suivante dans `<div class="hero-img">` :
```html
<img src="data:image/webp;base64,..." alt="Logo ...">
```
Remplacer tout le `src` par le chemin de la nouvelle image :
```html
<img src="assets/mon-logo.png" alt="Description du logo">
```
Une image **PNG à fond transparent**, carrée, d'au moins 480 px donne le meilleur résultat.

### Ajouter une image au centre du trèfle
Le trèfle animé est un dessin SVG placé dans `<div class="hero-img">`. Pour superposer une petite image en son centre, ajouter juste après `<img ...>` :
```html
<img class="hero-center" src="assets/centre.png" alt="">
```
puis, dans le `<style>` :
```css
.hero-img .hero-center{
  position:absolute; width:30%; height:auto;
  left:50%; top:50%; transform:translate(-50%,-50%);
}
```
Le `width:30%` règle la taille par rapport au logo.

### Régler le trèfle animé
Dans le CSS, règle `.hero-img .trefoil` :

| Propriété | Effet | Exemple |
|---|---|---|
| `opacity:.12` | visibilité | `.20` le rend plus présent |
| `animation: spin 120s` | vitesse de rotation | `40s` tourne nettement plus vite |
| `width:150%` | taille par rapport au logo | `180%` le rend plus grand |
| `color:var(--sky)` | couleur | `var(--tl)` pour du turquoise |

L'animation s'arrête automatiquement quand l'utilisateur a demandé moins d'animations dans les réglages de son système.

---

## Validation de DosiPrev

Contrôles de la v5.0, données CIPR chargées :

| Cas publié | Référence | DosiPrev v5.0 |
|---|---|---|
| MIODOSE, Cs-137 type F, 3 500 Bq corps entier à J+3 | 0,0523 mSv | 0,0522 mSv |
| SFRP, I-131 vapeur, 30 Bq à la thyroïde à J+3 | 2,2 µSv | 2,2 µSv |
| SFRP, uranium naturel type F, urines à J+90 | 133,8 µSv | 134 µSv |
| SFRP, piqûre Am-241, urines à J+7 et J+10 | 2,3 mSv | 2,2 mSv |
| ASNR, Cs-137 type M, 180 Bq corps entier à J+10 | 6,3 µSv | 6,1 µSv |

Détail des corrections : [AUDIT_DosiPrev_v5.0.md](AUDIT_DosiPrev_v5.0.md).

### Charger les fonctions CIPR
Leur licence interdit de les republier dans ce dépôt. Sur un ordinateur : télécharger « OIR Electronic Annex Distribution Set » depuis la page de la [Publication 151](https://www.icrp.org/publication.asp?id=ICRP%20Publication%20151), puis déposer le .zip dans l'onglet « Données CIPR et contrôle ». Sans elles, DosiPrev calcule la dose d'une activité connue mais refuse d'interpréter une mesure.

### Limites connues
- **Une seule incorporation aiguë par ajustement.** Traiter chaque intervalle séparément.
- **Plaie assimilée à une injection.** Le modèle NCRP 156 n'est pas intégré.
- **Incertitudes de modèle non propagées**, contrairement à MIODOSE pour la DMD.
- **Aucune validation réglementaire.** Une relecture par un expert reste nécessaire.

---

## Références

- CIPR 103 (2007) — Recommandations, facteurs de pondération wT et wR
- CIPR 130, 134, 137, 141, 151 — *Occupational Intakes of Radionuclides* (OIR)
- NCRP 161 — prise en charge des personnes contaminées
- Code du travail, articles R. 4451-1 et suivants
- Arrêté du 16 novembre 2023 — modalités de calcul des doses efficaces et équivalentes
- Directive 2013/59/Euratom

---

## Auteure

**Laure** — infirmière en santé au travail et préventrice, SPSTI 23/87 (Creuse – Haute-Vienne).
Projet de la collection [PréventIA-LaB](https://github.com/laurebonnefond/PreventIA-LaB).

Retours, corrections et cas de validation bienvenus via les *Issues* du dépôt.

## Licence

À définir.
