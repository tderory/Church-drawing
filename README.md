# Plan d'Église — Application Web (PWA)

Ce dossier contient l'application prête à être installée sur Android, iOS ou ordinateur (mode plein écran, icône sur l'écran d'accueil, sauvegarde automatique et fonctionnement 100 % hors ligne).

## Déploiement rapide (2 minutes)

### Option 1 : GitHub Pages (recommandé)
1. Crée un dépôt sur GitHub (ex. `plan-eglise`).
2. Envoie les 5 fichiers de ce dossier (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) à la racine du dépôt.
3. Va dans **Settings > Pages**, choisis la branche `main` et le dossier `/ (root)`, puis clique sur **Save**.
4. Ouvre l'adresse générée (`https://ton-pseudo.github.io/plan-eglise/`) sur ton téléphone :
   - **Android (Chrome / Firefox) :** menu `⋮` > **Installer l'application** (ou *Ajouter à l'écran d'accueil*).
   - **iOS (Safari) :** bouton Partager > **Sur l'écran d'accueil**.

### Option 2 : Netlify Drop (sans compte GitHub)
1. Va sur https://app.netlify.com/drop depuis un ordinateur.
2. Glisse-dépose directement le dossier décompressé.
3. Ouvre le lien HTTPS généré sur ton téléphone et installe l'application.

## Obtenir un vrai fichier `.apk` Android (optionnel)
Une fois l'application en ligne (Option 1 ou 2), colle son adresse HTTPS sur **https://www.pwabuilder.com/** : le site génère automatiquement un paquet Android `.apk` installable sans passer par le navigateur.
