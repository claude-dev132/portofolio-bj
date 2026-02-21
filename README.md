# 🌐 Portfolio de Malick Hounsatin

Portfolio personnel développé avec **React.js**, **TypeScript**, **Tailwind CSS** et **Lucide React** pour présenter mes projets, compétences et informations de contact de façon moderne et responsive. [cite:2][cite:9]

Déployé sur Netlify, ce site sert de vitrine professionnelle et de démonstration concrète de mon stack JavaScript/TypeScript  (frontend React  ). [cite:7][cite:8][cite:9]

---

## 🚀 Fonctionnalités principales

- Interface moderne et responsive (mobile, tablette, desktop) avec Tailwind CSS. [cite:2]
- Navigation claire via une **Navbar** (Accueil, À propos, Projets, Compétences, Contact). [cite:1][cite:2]
- Section **Hero** pour la présentation rapide (nom, rôle, CTA vers projets et contact). [cite:2]
- Section **À propos** pour mon profil, mon parcours et mes objectifs. [cite:2]
- Section **Compétences (Skills)** avec stack front‑end, back‑end, outils et technologies. [cite:2]
- Section **Projets** listant mes projets clés (SaaS, apps web, intégrations IA…). [cite:2][cite:10]
- Section **Contact** avec liens (email, GitHub, LinkedIn, WhatsApp). [cite:2]
- Thème clair/sombre (dark mode toggle) avec icônes Lucide (Sun/Moon). [cite:2]
- 

---

## 🧱 Stack technologique

### Frontend

- **React.js** (avec TypeScript) pour la construction de l’interface. [cite:2]
- **Vite** comme bundler pour un développement rapide. [cite:2]
- **Tailwind CSS** pour le style (sans fichiers CSS lourds, tout en classes utilitaires). [cite:2]
- **Lucide React** pour les icônes (Moon, Sun, MessageCircle, réseaux sociaux, etc.). [cite:2]
- Déploiement sur **Netlify** (projet `portofolio-bj`). [cite:8][cite:9]

## 📁 Structure du projet

Structure typique du frontend portfolio (React + Vite + Tailwind + TypeScript) : [cite:2]

```bash
portofolio/
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── Hero.tsx
│   │   ├── About.tsx
│   │   ├── Skills.tsx
│   │   ├── Projects.tsx
│   │   ├── Contact.tsx
│   │   └── Footer.tsx
│   ├── data/
│   │   └── projects.ts        # Liste typée des projets
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
├── public/
│   └── index.html
├── tailwind.config.cjs
├── postcss.config.cjs
├── tsconfig.json
├── package.json
└── README.md
