# G4BI Vibe Studio — Portfolio

Portfolio personnel one-page : développement front-end créatif, React, interfaces dark mode et expériences digitales.

![React](https://img.shields.io/badge/React-19-61dafb?logo=react)
![Vite](https://img.shields.io/badge/Vite-7-646cff?logo=vite)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Fonctionnalités

- **Hero** avec titre, sous-titre et boutons (projets, contact, téléchargement CV)
- **Projets** : grille de cartes avec captures d’écran, aperçu plein écran au survol prolongé
- **Espace photo / vidéo** : lecteur vidéo + carousel d’images
- **À propos** : présentation et photo
- **Compétences** : barres de progression animées et focus technique
- **Parcours** : timeline études et expériences
- **Services** : cartes (développement, UI/UX, etc.)
- **Contact** : formulaire (mailto) + liens sociaux (GitHub, LinkedIn, Facebook, Instagram, WhatsApp, email)
- **CV** : bouton « Télécharger mon CV » (hero + contact)
- **Retour en haut** : bouton flottant au scroll, remontée fluide
- **SEO** : meta description, titre, `lang="fr"`, theme-color
- **Accessibilité** : lien d’évitement, focus visible, respect de « Réduire les mouvements »
- **Navigation** : lien actif selon la section visible, menu mobile hamburger
- **Animations** : révélations au scroll, parallax léger, effets glassmorphism

---

## 🛠 Stack technique

- **React 19** + **Vite 7**
- **CSS** : variables, Flexbox/Grid, animations, `prefers-reduced-motion`
- **Assets** : images dans `src/assets/`, captures de projets dans `public/screenshots/`

---

## 📦 Installation

```bash
# Cloner le dépôt
git clone https://github.com/TON_USERNAME/g4bi-vibe-portfolio.git
cd g4bi-vibe-portfolio

# Installer les dépendances
npm install

# Lancer en développement
npm run dev
```

Ouvre [http://localhost:5173](http://localhost:5173).

---

## 📜 Scripts

| Commande        | Description                    |
|-----------------|--------------------------------|
| `npm run dev`   | Serveur de développement      |
| `npm run build` | Build de production (`dist/`)  |
| `npm run preview` | Prévisualiser le build local |
| `npm run lint`  | Linter ESLint                  |

---

## 🚀 Déploiement

### Option 1 : Vercel (recommandé)

1. Crée un compte sur [vercel.com](https://vercel.com).
2. **Import Git Repository** : connecte ton compte GitHub et choisis le repo `g4bi-vibe-portfolio`.
3. Vercel détecte Vite : **Framework Preset** = Vite, **Build Command** = `npm run build`, **Output Directory** = `dist`.
4. Clique sur **Deploy**. Ton site sera en ligne à `https://ton-projet.vercel.app`.
5. (Optionnel) Ajoute un domaine personnalisé dans **Settings → Domains**.

### Option 2 : Netlify

1. Crée un compte sur [netlify.com](https://www.netlify.com).
2. **Add new site → Import an existing project** → GitHub → choisis le repo.
3. Paramètres :
   - **Build command** : `npm run build`
   - **Publish directory** : `dist`
4. **Deploy**. URL du type `https://nom-aléatoire.netlify.app`.
5. (Optionnel) **Domain settings** pour un sous-domaine ou un nom personnalisé.

### Option 3 : GitHub Pages

1. Dans le repo GitHub : **Settings → Pages**.
2. **Source** : **GitHub Actions** (ou « Deploy from a branch » avec la branche `gh-pages`).

**Avec GitHub Actions (recommandé)** : crée le fichier `.github/workflows/deploy.yml` :

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Install and build
        run: |
          npm ci
          npm run build

      - name: Setup Pages
        uses: actions/configure-pages@v4

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

3. **Important** : si ton site est hébergé à `https://ton-username.github.io/g4bi-vibe-portfolio/`, ajoute dans `vite.config.js` :

```js
export default defineConfig({
  plugins: [react()],
  base: '/g4bi-vibe-portfolio/',  // nom du repo
})
```

4. Après un push sur `main`, l’action déploie le site. L’URL sera du type :  
   `https://ton-username.github.io/g4bi-vibe-portfolio/`.

---

## 📁 Structure du projet

```
g4bi-vibe-portfolio/
├── public/
│   └── screenshots/     # Captures des projets (screenshot-*.png)
├── src/
│   ├── assets/          # Logo, photos, CV PDF, etc.
│   ├── App.jsx           # Composants principaux
│   ├── App.css
│   ├── main.jsx
│   ├── index.css         # Styles globaux
│   └── projectsData.js   # Données des projets
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## 🔧 Personnalisation

- **Email de contact** : dans `App.jsx`, modifie la constante `CONTACT_EMAIL`.
- **Projets** : édite `src/projectsData.js` et ajoute les images dans `public/screenshots/`.
- **CV** : remplace `src/assets/CV-2025.pdf` par ton PDF (le nom du fichier téléchargé est défini dans le `download` du lien).

---

## 📄 Licence

MIT — libre d’utilisation et de modification.
