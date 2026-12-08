# 🖥️ Backend — Para Ben Moussa (Laravel 12)

API Laravel 12 pour la plateforme e-commerce Parapharmacie Ben Moussa.

## 📦 Stack

- **Framework** : Laravel 12
- **PHP** : 8.2+
- **Base de données** : MySQL / SQLite
- **Authentification** : Laravel Sanctum
- **Recherche** : Laravel Scout (database / Meilisearch)
- **Paiement** : CMI (Maroc) — mode test
- **PDF** : Dompdf (factures)
- **Cache** : Laravel Cache (file / redis)
- **Tests** : PHPUnit
- **Lint** : Laravel Pint

## 🚀 Installation

```bash
cd backend
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan serve
```

L'API écoute sur `http://127.0.0.1:8000`.

## 🧪 Tests

```bash
composer test
```

## 🎨 Lint (Pint)

```bash
./vendor/bin/pint --test      # vérifie le style
./vendor/bin/pint             # corrige automatiquement
```

## 🔐 Variables d'environnement importantes

| Variable | Rôle |
|----------|------|
| `APP_KEY` | Clé de chiffrement Laravel (`php artisan key:generate`) |
| `APP_DEBUG` | `false` en production |
| `DB_CONNECTION` | `mysql` ou `sqlite` |
| `SANCTUM_STATEFUL_DOMAINS` | Domains autorisés pour l'auth Sanctum |
| `CMI_CLIENT_ID` / `CMI_STORE_KEY` | Clés de paiement CMI (Maroc) |
| `MAIL_MAILER` | `log` en dev, `smtp` en prod |

Voir **[DEPLOYMENT.md](../DEPLOYMENT.md)** pour le déploiement (Railway, Docker).
