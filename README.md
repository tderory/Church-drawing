# Plan d'Église — Croquis & Relevé Architectural

**Plan d'Église** est une application web progressive (**PWA**) conçue pour le dessin tactile de plans d'églises, aussi bien sur le terrain (téléphone, tablette) qu'en atelier. Elle fonctionne **100 % hors ligne**, sauvegarde automatiquement le relevé en cours et exporte des plans vectoriels **SVG** organisés par calques.

🔗 **Accès direct :** [https://tderory.github.io/Church-drawing/](https://tderory.github.io/Church-drawing/)

---

## Fonctionnalités principales

### Un flux de travail en 3 étapes

1. **Esquisse (tracé libre au doigt)**
   * Reconnaissance automatique des formes dessinées à main levée : rectangles (nef, transept), arcs (chevet/abside) et murs droits.
   * Attribution automatique ou manuelle des zones architecturales (**Nef**, **Transept**, **Chevet**) avec code couleur.

2. **Précision (relevé et mise au net)**
   * **Mode Schéma / Terrain :** grille aimantée et redressement d'angles (0°, 45°, 90°) ou tracé libre.
   * **Symétrie axiale :** duplication en temps réel par rapport à l'axe longitudinal de l'édifice.
   * **Outils d'architecture dédiés :**
     * **Mur :** plein ou restitué en pointillés (`---`), avec guidage radial automatique depuis une abside et parallélisme automatique des travées.
     * **Abside :** tracé d'abside simple ou de **chapelles rayonnantes** (murs strictement parallèles raccordés à la courbe).
     * **Découpe :** évidement direct d'une portion de mur ou d'arc.
     * **Arc / Voûte :** arc simple en pointillés (`---`), voûte sur travée droite et **voûte tournante** (trapézoïdale courbe pour déambulatoire).
     * **Piles :** colonne, pilier cruciforme, carré ou **forme personnalisée** (avec éditeur géométrique intégré : trait, cercle, demi-cercle, libre et zoom), diamètre réglable en mètres.
     * **Baies :** double ébrasement, ébrasement simple ou **forme personnalisée**, épousant automatiquement la courbure des absides. Inversion du sens (intérieur ↔ extérieur) d'un simple toucher ou via le bouton `⇄ Sens`.
     * **Ornement :** pilastres et colonnes engagées s'aimantant sur la face intérieure ou extérieure des murs.
     * **Échelle en mètres :** étalonnage de la grille (`1 carreau = X m`) et redimensionnement paramétrique global ou par zone (Nef, Transept, Chevet) avec maintien des jonctions et des courbes.
     * **Note & Gomme :** annotations numérotées de terrain et suppression rapide.

3. **Fusion & Export SVG**
   * Sélection et soudure des segments de murs et d'arcs contigus en tracés vectoriels continus (avec option de dissociation).
   * **Export SVG** propre, prêt pour Inkscape ou Illustrator, structuré en calques (`voutes`, `murs_fusionnes`, `murs_individuels`, `baies`, `ornements`, `piliers`, `annotations`, `echelle`).

---

## Navigation tactile

* **1 doigt :** dessiner, poser ou sélectionner un élément.
* **2 doigts (pincement) :** zoomer / dézoomer et déplacer le plan.
* **Boutons `+`, `−`, `⌖` :** contrôle rapide du zoom et recentrage.
* **Sauvegarde automatique :** le plan en cours, l'étalonnage et les formes personnalisées sont conservés localement dans le navigateur (`localStorage`).

---

## Installation sur mobile (PWA)

L'application s'installe comme une application native (icône sur l'écran d'accueil, affichage plein écran, utilisation sans réseau) :

* **Android (Chrome / Firefox) :** ouvrir l'URL de l'application, puis menu **`⋮`** > **Installer l'application** (ou *Ajouter à l'écran d'accueil*).
* **iOS / iPadOS (Safari) :** ouvrir l'URL, toucher le bouton **Partager** > **Sur l'écran d'accueil**.

---

## Structure du projet

```text
.
├── index.html      # Application complète (HTML, CSS, moteur Canvas/SVG)
├── manifest.json   # Métadonnées PWA (nom, couleurs, icônes)
├── sw.js           # Service Worker (mise en cache hors ligne)
├── icon-192.png    # Icône d'application 192×192
├── icon-512.png    # Icône d'application 512×512
└── README.md       # Documentation du projet
```

### Mise à jour du cache hors ligne
Lors d'une modification du code sur GitHub Pages, incrémenter le nom du cache dans `sw.js` (ex. `plan-eglise-v9` → `plan-eglise-v10`) afin que les appareils mobiles téléchargent automatiquement la nouvelle version.