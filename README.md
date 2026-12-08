# 🏥 Para Ben Moussa - Pharmacie en ligne

[![CI Quality & Safety Pipeline](https://github.com/amine-bm-a/para-pharmacin/actions/workflows/ci.yml/badge.svg)](https://github.com/amine-bm-a/para-pharmacin/actions/workflows/ci.yml)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php)](https://php.net)
[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel)](https://laravel.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite)](https://vitejs.dev)
[![License: CC0](https://img.shields.io/badge/License-CC0-lightgrey)](LICENSE)

Plateforme e-commerce dédiée à la pharmacie et au para-pharmaceutique, construite avec **Laravel 12** (backend) et **React 18 + Vite** (frontend).

## 📋 Stack technique

| Couche | Technologie |
|--------|-------------|
| Backend | Laravel 12, PHP 8.2+ |
| Base de données | MySQL / SQLite |
| Authentification | Laravel Sanctum |
| Frontend | React 18, Vite, React Router |
| Recherche full-text | Laravel Scout (database / Meilisearch) |
| Paiement | CMI (Maroc) — mode test |
| PDF | Dompdf (factures) |
| PWA | Workbox, Web Push notifications |
| Cache | Laravel Cache (file / redis) |
| Lint Backend | Laravel Pint |
| Lint Frontend | ESLint |

## 📁 Structure du dépôt

```
para-pharmacin/
├── backend/                 # API Laravel 12
│   ├── app/
│   ├── config/
│   ├── database/
│   ├── routes/
│   ├── tests/
│   ├── composer.json
│   ├── phpunit.xml
│   └── .env.example
├── frontend/                # React 18 + Vite
│   ├── src/
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── .env.example
├── .github/
│   ├── workflows/ci.yml     # CI : Pint + PHPUnit + ESLint + Vite build
│   └── dependabot.yml       # Mises à jour dépendances
├── docker-compose.yml       # Dev local avec Docker
├── Dockerfile.backend
├── Dockerfile.frontend
├── render.yaml
├── vercel.json
├── DEPLOYMENT.md            # Guide déploiement (Railway + Docker)
└── README.md
```

## 🚀 Installation locale (développement)

### Prérequis
- PHP 8.2+ avec extensions : `mbstring`, `xml`, `ctype`, `iconv`, `sqlite3`
- Composer
- Node.js 20+ et npm
- MySQL ou SQLite

### 1. Backend (Laravel)

```bash
cd backend
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan serve
```

### 2. Frontend (React)

```bash
cd frontend
cp .env.example .env   # si présent
npm install
npm run dev
```

Le frontend pointe par défaut vers `http://127.0.0.1:8000/api` (variable `VITE_API_URL`).

### Avec Docker Compose

```bash
# Copier les .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Générer la APP_KEY
docker compose exec backend php artisan key:generate

# Lancer tous les services
docker compose up -d

# Migrations + seed
docker compose exec backend php artisan migrate --seed
docker compose exec backend php artisan storage:link --force

# Accès
# Frontend: http://localhost:3000
# Backend:  http://localhost:8000
# DB:       localhost:3306
```

## 🧪 Scripts disponibles

| Contexte | Commande | Rôle |
|----------|----------|------|
| Backend | `composer test` | Lancer PHPUnit |
| Backend | `./vendor/bin/pint --test` | Vérifier le style (Pint) |
| Frontend | `npm run lint` | Vérifier ESLint |
| Frontend | `npm run build` | Build production Vite |

La CI GitHub Actions lance automatiquement ces vérifications sur chaque push et PR.

## ☁️ Déploiement

Voir le guide complet : **[DEPLOYMENT.md](./DEPLOYMENT.md)**

- **Backend** : Railway (PHP 8.2 + Apache, Docker) ou tout hébergement compatible PHP
- **Frontend** : Railway ou Vercel (SPA statique)
- **Base de données** : MySQL managée (Railway)

> ⚠️ Le backend Laravel (PHP) ne peut pas être hébergé nativement sur Vercel. Héberge le backend sur un service compatible PHP et configure `VITE_API_URL` pour pointer vers cette URL.

## 🔐 Sécurité — avant la mise en production

1. Générer `APP_KEY` : `php artisan key:generate`
2. `APP_DEBUG=false` dans `.env` (jamais `true` en production)
3. Ne jamais committer `.env`
4. CMI : remplacer `CMI_CLIENT_ID` et `CMI_STORE_KEY` par les clés de production
5. Twilio : configurer les vrais credentials SMS/WhatsApp
6. Mail : configurer `MAIL_MAILER=smtp` avec un vrai serveur SMTP

## 🐛 Corrections déjà appliquées

- ✅ `config/database.php` : suppression de l'import invalide `use Pdo\Mysql;`
- ✅ `AuthController.php` : suppression de la fuite du code 2FA en mode debug
- ✅ `OrderController.php` : fidélité et parrainage déplacés dans la transaction DB (cohérence atomique)
- ✅ `.env.example` : `APP_DEBUG=false`, identifiants sensibles masqués
- ✅ `axiosWithCancel.js` : `CancelToken` déprécié remplacé par `AbortController`

## 🤝 Contribuer

Les contributions sont les bienvenues ! Merci de lire **[CONTRIBUTING.md](./CONTRIBUTING.md)** et de respecter le **[Code de conduite](./CODE_OF_CONDUCT.md)**.

1. Fork le dépôt
2. Crée une branche (`git checkout -b feature/ma-feature`)
3. Commit tes changements (`git commit -m "feat: ..."`)
4. Push la branche (`git push origin feature/ma-feature`)
5. Ouvre une Pull Request

## 📄 Licence

CC0 — Domaine public

## 📞 Contact

Pour toute question sur ce projet, ouvre une issue sur ce repository.
