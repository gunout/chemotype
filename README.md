# 🌿 Aroma-Analyser — Huiles Essentielles Chémotypées

[![GitHub](https://img.shields.io/badge/GitHub-gunout%2Fchemotype-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gunout/chemotype)
[![Déployé](https://img.shields.io/badge/Déployé-En_ligne-00d4ff?style=for-the-badge&logo=githubpages&logoColor=white)](https://gunout.github.io/chemotype/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SVG](https://img.shields.io/badge/SVG-Radar_Charts-FFB13B?style=for-the-badge&logo=svg&logoColor=white)
![License MIT](https://img.shields.io/badge/License-MIT-8b5cf6?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/JS_Dependencies-0-ff00d4?style=for-the-badge)
![Responsive](https://img.shields.io/badge/Responsive-Yes-00d4ff?style=for-the-badge)

![Huiles](https://img.shields.io/badge/Huiles-45-00d4ff?style=flat-square)
![Familles](https://img.shields.io/badge/Familles_chimiques-8-8b5cf6?style=flat-square)
![Propriétés](https://img.shields.io/badge/Propriétés-6-ff9a3c?style=flat-square)
![Symptômes](https://img.shields.io/badge/Symptômes-20-ff00d4?style=flat-square)
![Vues](https://img.shields.io/badge/Vues-7-a3c293?style=flat-square)
![Langue](https://img.shields.io/badge/Langue-Français-00d4ff?style=flat-square)
![Statut](https://img.shields.io/badge/Statut-Stable-a3c293?style=flat-square)

![Made with ❤️](https://img.shields.io/badge/Made_with-❤️-ff00d4?style=flat-square)
![Mobile First](https://img.shields.io/badge/Mobile_First-Yes-00d4ff?style=flat-square)
![Voice Input](https://img.shields.io/badge/Voice_Input-🎤-ff9a3c?style=flat-square)

---

Application web **autonome** (fichier HTML unique) dédiée aux **huiles essentielles chémotypées** : catalogue interactif avec radars de propriétés, comparaison, recherche par symptôme, calculateur de dilution, garde-manger personnel et historique de recherche.

Thème visuel : **sombre, cyan & magenta** ✨

> 🔗 **Dépôt GitHub** : [github.com/gunout/chemotype](https://github.com/gunout/chemotype)
>
> 🚀 **Démo en ligne** : [gunout.github.io/chemotype](https://gunout.github.io/chemotype/)

---

## 📖 Description

Ce projet est une application web **sans framework** (pas de React, Vue, Angular…). Tout le code tient dans un seul fichier `index.html`. Il permet d'explorer :

- Les **45 huiles essentielles chémotypées** référencées
- Les **8 familles chimiques** : Phénols, Aldéhydes, Alcools, Cétones, Oxydes, Esters, Terpènes, Phénols méthyl éthers
- Les **6 propriétés** notées de 1 à 5 : anti-infectieux, anti-inflammatoire, calmant, digestif, tonique, respiratoire
- Les **20 symptômes** mappés vers les huiles recommandées
- Les **contre-indications**, posologies, usages (cutané, orale, inhalation, diffusion) et composés chimiques
- Le **niveau de preuve** : scientifique avéré ou usage traditionnel

L'application propose **7 vues** : Galerie, Comparaison, Mon Labo, Symptômes, Dilution, Garde-manger, Historique.

---

## ✨ Fonctionnalités

![Galerie](https://img.shields.io/badge/📚_Galerie-Cartes_%2B_Radars-00d4ff?style=flat-square)
![Comparaison](https://img.shields.io/badge/⇄_Comparaison-Jusqu'à_4_huiles-8b5cf6?style=flat-square)
![Labo](https://img.shields.io/badge/★_Mon_Labo-Favoris-ff00d4?style=flat-square)
![Symptômes](https://img.shields.io/badge/🔎_Symptômes-20_indications-ff9a3c?style=flat-square)
![Dilution](https://img.shields.io/badge/💧_Dilution-Calcul_%2B_Impression-00d4ff?style=flat-square)
![Garde-manger](https://img.shields.io/badge/🍎_Garde--manger-Mon_stock-a3c293?style=flat-square)
![Historique](https://img.shields.io/badge/📜_Historique-Recherches-8b5cf6?style=flat-square)

- 📚 **Galerie interactive** — Cartes d'huiles avec **radar charts SVG** générés en JavaScript pur, badges de chémotype et tags
- 🔍 **Filtres avancés** — Par huile, famille chimique, propriétés (≥ 4/5), indications, contre-indications et niveau de preuve
- ⇄ **Comparaison** — Jusqu'à **4 huiles** côte à côte (barres de propriétés, contre-indications, usages)
- ★ **Mon Labo** — Marquez vos huiles favorites pour un accès rapide et une fiche détaillée
- 🔎 **Recherche par symptôme** — 20 symptômes indexés (mal de gorge, insomnie, fatigue…) avec huiles recommandées, recettes et statut de disponibilité selon votre garde-manger
- 🎤 **Dictée vocale** — Saisie des symptômes par **Web Speech API** (bouton micro 🎤)
- 💧 **Calculateur de dilution** — Volume + pourcentage → nombre de gouttes, avec **visualisation en gouttes** et **export PDF** (`window.print()`)
- 🍎 **Garde-manger** — Cochez les huiles que vous possédez pour obtenir un statut *prêt / partiel / manquant* sur les recettes de symptômes
- 📜 **Historique** — Retrouvez vos recherches récentes (stockées localement)
- 📱 **Responsive** — S'adapte mobile, tablette et desktop (breakpoint 900 px)
- 🌙 **Thème sombre** — Dégradés radiaux cyan / magenta / violet, effets de glow au focus

---

## 🚀 Utilisation

Aucune installation, aucun build, aucune dépendance JavaScript externe (seules les polices Google Fonts sont chargées via CDN).

![No Install](https://img.shields.io/badge/Installation-Aucune-a3c293?style=for-the-badge)
![No Build](https://img.shields.io/badge/Build-Aucun-a3c293?style=for-the-badge)
![Single File](https://img.shields.io/badge/Fichier-Unique-00d4ff?style=for-the-badge)

### Option 1 — En ligne (recommandé)

Accédez directement à la démo déployée :

👉 **[AROMA-ANALYSER — HUILES ESSENTIELLES CHÉMOTYPÉES](https://gunout.github.io/chemotype/)**

### Option 2 — En local

1. Clonez le dépôt :

   ```bash
   git clone https://github.com/gunout/chemotype.git
   cd chemotype
   ```

2. Ouvrez le fichier `index.html` dans votre navigateur :

   ```bash
   open index.html        # macOS
   start index.html       # Windows
   xdg-open index.html    # Linux
   ```

---

## 🌐 Déploiement

Le projet est déployé publiquement via **GitHub Pages**.

[![Statut](https://img.shields.io/badge/Statut-En_ligne-a3c293?style=for-the-badge)](https://gunout.github.io/chemotype/)
[![URL](https://img.shields.io/badge/URL-gunout.github.io%2Fchemotype-00d4ff?style=for-the-badge)](https://gunout.github.io/chemotype/)

| Plateforme | Statut | URL |
|------------|--------|-----|
| GitHub Pages | ✅ En ligne | [gunout.github.io/chemotype](https://gunout.github.io/chemotype/) |
| Netlify / Vercel | ⚙️ Optionnel | Glisser-déposer le dossier |

> 💡 Pour redéployer : le projet étant un simple fichier statique, il suffit de glisser-déposer le dossier sur [Netlify Drop](https://app.netlify.com/drop) ou de connecter le dépôt GitHub à Netlify / Vercel.

---

## 🗂️ Structure du projet

```
.
├── index.html       # Application complète (HTML + CSS + JS + données)
├── README.md        # Ce fichier
└── LICENSE          # Licence MIT
```

Le fichier `index.html` contient :

![HTML](https://img.shields.io/badge/HTML-Structure-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-Thème_sombre-1572B6?style=flat-square&logo=css3&logoColor=white)
![JS](https://img.shields.io/badge/JS-Données_%2B_Rendu-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SVG](https://img.shields.io/badge/SVG-Radars-FFB13B?style=flat-square&logo=svg&logoColor=white)

- **HTML** : structure de la page (header, sidebar de filtres, 7 sections de vues, modale de détail)
- **CSS** : variables `:root`, thème sombre, animations (`fadeIn`, `slideIn`, `dropPop`, `pulseMic`), responsive
- **JavaScript** : constantes `oilsData`, `symptomsDB`, `PROPS`, filtres, rendu dynamique, état (`compareIds`, `labIds`, `currentFilters`)
- **SVG** : radar charts dessinés à la main dans `createRadarChart()` — **pas de Chart.js**

---

## 🧪 Données intégrées

Les données sont **codées en dur** dans `index.html`, dans deux constantes :

| Constante | Contenu | Volume |
|-----------|---------|--------|
| `oilsData` | Les 45 huiles (nom, latin, chémotype, famille, propriétés, contre-indications, usages, composés…) | 45 entrées |
| `symptomsDB` | Les 20 symptômes (mots-clés, huiles recommandées, recette) | 20 entrées |
| `PROPS` | Les 6 propriétés affichées sur les radars | 6 entrées |

Les informations proviennent de sources publiques de vulgarisation en aromathérapie et sont **compilées à titre pédagogique**. Elles ne remplacent **en aucun cas** un avis médical.

---

## 🎨 Personnalisation

Tout est centralisé en haut du `<script>` dans `index.html`.

### 1. Ajouter ou modifier une huile

```js
{
  id: 46,
  name: "Nom de l'huile",
  latinName: "Nom latin",
  chemotype: "CT …",
  family: "Alcools",
  description: "…",
  properties: { antiInfectieux: 3, antiInflammatoire: 2, calmant: 4, digestif: 1, tonique: 2, respiratoire: 1 },
  tags: ["calmant", "sommeil"],
  evidenceLevel: 4,
  evidenceType: "scientifique",
  contraindications: ["grossesse"],
  usages: { "Cutanné": "…", "Orale": "…", "Inhalation": "…", "Diffusion": "…" },
  indications: ["Stress", "Insomnie"],
  chemicalCompounds: ["Linalol", "…"],
  posologie: "…",
  history: "…"
}
```

| Champ | Description |
|-------|-------------|
| `id` | Identifiant unique (entier) |
| `name` / `latinName` | Nom commun / nom latin |
| `chemotype` | Chémotype (ex. `CT Linalol`) |
| `family` | Famille chimique (voir liste ci-dessous) |
| `properties` | 6 notes de 1 à 5 (voir `PROPS`) |
| `tags` | Mots-clés affichés sur la carte |
| `evidenceLevel` | 1 à 5 |
| `evidenceType` | `scientifique` ou `traditionnel` |
| `contraindications` | Tableau de chaînes (kebab-case) |
| `usages` | Objet `{ Cutanné, Orale, Inhalation, Diffusion }` |
| `indications` | Tableau de chaînes |
| `chemicalCompounds` | Composés chimiques principaux |
| `posologie` | Texte libre |
| `history` | Anecdote / origine |

### 2. Ajouter un symptôme

```js
{
  id: 'nouveau-symptome',
  name: 'Nom du symptôme',
  keywords: ['mot1', 'mot2', 'mot3'],
  description: "Description courte.",
  oilIds: [10, 28],
  recipe: "Recette conseillée."
}
```

### 3. Modifier le thème

Les variables CSS sont dans `:root` :

```css
:root{
  --bg-primary: #0a0e1a;
  --bg-secondary: #141929;
  --accent-cyan: #00d4ff;
  --accent-magenta: #ff00d4;
  --accent-purple: #8b5cf6;
  --accent-green: #a3c293;
  --accent-orange: #ff9a3c;
  /* ... */
}
```

### 4. Modifier le radar chart

La fonction `createRadarChart(props, size)` génère un SVG à 6 branches (une par propriété). Pour changer les axes, modifiez le tableau `keys` et `labels` en tête de fonction.

---

## 🌐 Compatibilité

| Navigateur | Version minimale | Statut |
|------------|------------------|--------|
| ![Chrome](https://img.shields.io/badge/Chrome-80+-4285F4?style=flat-square&logo=googlechrome&logoColor=white) | 80+ | ![OK](https://img.shields.io/badge/-OK-a3c293?style=flat-square) |
| ![Firefox](https://img.shields.io/badge/Firefox-78+-FF7139?style=flat-square&logo=firefoxbrowser&logoColor=white) | 78+ | ![OK](https://img.shields.io/badge/-OK-a3c293?style=flat-square) |
| ![Edge](https://img.shields.io/badge/Edge-80+-0078D7?style=flat-square&logo=microsoftedge&logoColor=white) | 80+ | ![OK](https://img.shields.io/badge/-OK-a3c293?style=flat-square) |
| ![Safari](https://img.shields.io/badge/Safari-14+-000000?style=flat-square&logo=safari&logoColor=white) | 14+ | ![OK](https://img.shields.io/badge/-OK-a3c293?style=flat-square) |

> 🎤 **Dictée vocale** : nécessite la **Web Speech API** (Chrome, Edge, Safari récents). Un fallback silencieux est prévu sur Firefox.
>
> 🖨️ **Export PDF** : utilise `window.print()` — compatible tous navigateurs.

Aucune librairie externe n'est requise. Les polices **Poppins** et **Roboto Mono** sont chargées via Google Fonts (fallback système si hors ligne).

---

## ⚠️ Avertissement

Les informations présentées dans cette application sont **pédagogiques** et issues de sources publiques de vulgarisation. Elles **ne constituent pas un avis médical**. L'usage des huiles essentielles doit respecter les contre-indications (grossesse, allaitement, enfants, pathologies) et être **validé par un professionnel de santé** pour toute utilisation thérapeutique.

---

## 📄 Licence

![License MIT](https://img.shields.io/badge/License-MIT-8b5cf6?style=for-the-badge)

Ce projet est distribué sous licence **MIT**.

Vous êtes libre de l'utiliser, le modifier et le redistribuer, y compris à des fins commerciales, à condition de conserver la mention de copyright.

```text
MIT License

Copyright (c) 2026 Gunout

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Crédits

![Source](https://img.shields.io/badge/Source-Open_Data-00d4ff?style=flat-square)
![Aroma](https://img.shields.io/badge/Aromathérapie-Vulgarisation-8b5cf6?style=flat-square)
![Thème](https://img.shields.io/badge/Thème-🌿_Cyan_%26_Magenta-ff00d4?style=flat-square)

- Données compilées à partir de sources publiques de vulgarisation en aromathérapie.
- Inspiration : fiches chémotypées, ouvrages de référence et bases publiques.
- Thème visuel : cyan, magenta, violet — pour une expérience sombre et lisible. 🌿✨

---

## 🌟 Aperçu

> 📸 Ajoutez ici vos captures d'écran (galerie, comparateur, calculateur de dilution, recherche par symptôme).

*Vous pouvez obtenir la démo en ligne ici :* 👉 [gunout.github.io/chemotype](https://gunout.github.io/chemotype/)

---

**Bonne exploration !** 🌿💧✨

[![Voir sur GitHub](https://img.shields.io/badge/Voir_sur-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gunout/chemotype)
[![Voir la Démo](https://img.shields.io/badge/Voir_la-Démo-00d4ff?style=for-the-badge&logo=githubpages&logoColor=white)](https://gunout.github.io/chemotype/)

---

<div align="center">

### 🇫🇷 Gunout · 2026

![Made in France](https://img.shields.io/badge/Made_in-France-00d4ff?style=flat-square&labelColor=FFFFFF&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA5MDAgNjAwIj48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjYwMCIgZmlsbD0iIzAwMjM5NSIvPjxyZWN0IHdpZHRoPSI5MDAiIGhlaWdodD0iNDAwIiB5PSIxMDAiIGZpbGw9IiNmZmYiLz48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjIwMCIgeT0iNDAwIiBmaWxsPSIjZWQyOTM5Ii8+PC9zdmc+)
![GitHub](https://img.shields.io/badge/GitHub-gunout-181717?style=flat-square&logo=github&logoColor=white)
![Year](https://img.shields.io/badge/2026-ff00d4?style=flat-square&labelColor=FFFFFF)

<sub>© 2026 <strong>Gunout</strong> — Tous droits réservés.</sub>

</div>
