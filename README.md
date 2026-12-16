# Rencontre Pongistes : interface

Un site pour trouver des partenaires de ping-pong près de chez soi.
On publie une annonce (lieu, date, nombre de places), elle apparaît sur une carte, et les autres joueurs s'y inscrivent.

Projet réalisé en équipe pendant ma formation de développeuse web.
Ce dépôt contient l'**interface** (React). L'API est dans [Pong-back](https://github.com/Suzonz/Pong-back).

Le site est en français.

## Fonctionnalités

- Inscription et connexion (jeton JWT fourni par l'API)
- Liste des annonces et **carte** des parties près de chez soi
- Création d'une annonce, avec des **adresses proposées pendant la saisie**
- Inscription à une annonce
- « Mes annonces » : voir et supprimer ses propres annonces

## Technologies

| | |
|---|---|
| Interface | React 19, React Router 7, Tailwind CSS 4 |
| Données | TanStack React Query, Axios |
| État | Zustand (session de l'utilisateur) |
| Carte | MapLibre GL, adresses avec Nominatim (OpenStreetMap) |
| Outils | Vite, ESLint, Vitest |
| Déploiement | Docker, GitHub Actions |

## Pages

| Adresse | Page |
|---|---|
| `/` | Accueil |
| `/register`, `/login` | Inscription, connexion |
| `/dashboard` | Les annonces et la carte |
| `/create-ad` | Créer une annonce |
| `/my-ads` | Mes annonces |

## Organisation du code

```
src/
├── pages/        une page par écran
├── components/   la carte MapLibre
├── services/     appels à l'API (un hook React Query par action) et autocomplétion des adresses
├── features/     authStore.js : la session (Zustand)
└── utils/        formatage des dates
```

## Lancer le projet

Il faut [Node.js](https://nodejs.org/) et l'API [Pong-back](https://github.com/Suzonz/Pong-back) qui tourne.

```bash
npm install
```

Créer un fichier `.env` avec l'adresse de l'API :

```
VITE_API_URL=http://localhost:4000/api
```

Puis :

```bash
npm run dev
```

Autres commandes : `npm run build`, `npm run lint`, `npm test`.

Avec Docker : `Dockerfile.dev` lance le serveur de développement, `Dockerfile` sert la version construite (port 3000).
