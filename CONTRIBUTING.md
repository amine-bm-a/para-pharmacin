# Contribuer à Para Ben Moussa

Merci de ton intérêt pour contribuer ! Voici comment démarrer.

## Développement local

1. Fork le dépôt et clone-le :
   ```bash
   git clone https://github.com/amine-bm-a/para-pharmacin.git
   cd para-pharmacin
   ```
2. Installe le backend :
   ```bash
   cd backend
   cp .env.example .env
   composer install
   php artisan key:generate
   php artisan migrate
   php artisan serve
   ```
3. Installe le frontend :
   ```bash
   cd ../frontend
   npm install
   npm run dev
   ```

## Avant d'ouvrir une Pull Request

- Le code respecte les conventions : `./vendor/bin/pint --test` (backend), `npm run lint` (frontend)
- Les tests passent : `composer test` (backend)
- Le frontend build : `npm run build` (frontend)
- Aucun secret n'est committé (`.env`, clés API, tokens)
- La documentation est mise à jour si nécessaire (README, DEPLOYMENT)

## Ouvrir une Pull Request

1. Crée une branche à partir de `main`
2. Fais tes modifications
3. Commets avec un message clair (ex. `feat: ajouter la pagination des produits`)
4. Pousse la branche et ouvre une PR sur `main`
5. Décris tes changements en utilisant le [template de PR](.github/PULL_REQUEST_TEMPLATE.md)

## Signaler un bug ou proposer une feature

Utilise les templates dans `.github/ISSUE_TEMPLATE/` :
- `bug_report.md` pour un bug
- `feature_request.md` pour une nouvelle fonctionnalité

## Licence

En contribuant, tu acceptes que tes contributions soient sous licence CC0 (Domaine public).
