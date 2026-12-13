# HomeLab Cloud

Cette application est destiné à être utilisé comme un Cloud personnel se connectant à un serveur choisis que l'on possède pour pouvoir stocker ses données de manière autonome.

## Technologies

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat&logo=tauri&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat&logo=capacitor&logoColor=white)
![Repo Size](https://img.shields.io/github/repo-size/AmadeusTdev/HomeLab-Cloud?style=flat-square&logo=github&logoColor=white)

## Architecture

```text
.
├── public/                 # Fichier statiques copiés dans le build sans transformation (favicon, images, ...)
├── src-tauri/              # Partie native de Tauri (code Rust)
├── src/                    # Contient le code source React + TypeScript
│   ├── assets/                    # Images importés dans le code (passent par Vite qui les optimisent contrairement à public/)
│   ├── main.tsx                   # Point d'entrée qui monte React dans la page
│   └── App.tsx                    # Composant racine
├── .gitignore
├── .oxlintrc.json          # Outils permettant de détecter les erreurs et mauvaises pratiques de code
├── README.md
├── index.html              # Point d'entrée de l'application avec Vite
├── package-lock.json       # Fige la version de chaque dépendances installée
├── package.json            # Liste les dépendances et scripts du projet
├── tsconfig.json           # Renvoie vers tsconfig.app.json et tsconfig.node.json (sépare le code tournant dans le navigateur et Node)
├── tsconfig.app.json       # Les règles du code dans src/
├── tsconfig.node.json      # Les règles pour les scripts Node (donc vite.config.ts)
└── vite.config.ts
```

## Commandes

Lancer Oxlint: (.oxlintrc.json)
```bash
npm run lint
```

Lancer Tauri:
```bash
npx tauri dev
```