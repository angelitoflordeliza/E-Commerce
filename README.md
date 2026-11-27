# E-Commerce — Igit in my Oven (IgitIMO)

A full-stack cake e-commerce web app. Customers browse products, manage a cart, register/log in, check out, and view order history. Admins manage products, review dashboard stats, and update order status.

This repository is the `IgitIMO` project folder. The app name is **Igit in my Oven**; the GitHub repository name is **E-Commerce**.

## Tech stack

| Layer | Tech |
| --- | --- |
| Frontend | React 19 (Create React App), React Router 7, Bootstrap 5, Axios, lucide-react, react-icons |
| Backend | Laravel (PHP 8.3) served by Apache inside Docker |
| Database | MySQL 8.0 |
| DB admin | phpMyAdmin |
| API | `/api/*` on port `8082`, reached from React via the CRA dev proxy |

## Project layout

```text
E-Commerce/                     # repo root (local folder: IgitIMO)
├── FrontEnd/                   # React app (CRA)
│   ├── public/
│   └── src/
│       ├── components/
│       ├── config/api.js       # API base: "/api"
│       ├── context/            # Auth, Cart, Theme
│       ├── data/
│       ├── pages/
│       ├── services/
│       └── styles/
└── BackEnd/
    └── docker-php83/           # canonical Docker + Laravel backend
        ├── Dockerfile
        ├── docker-compose.yml  # app :8082, phpMyAdmin :8081, MySQL :3307
        ├── dump.sql            # optional database dump
        ├── SETUP.md            # original backend setup notes
        └── src/                # Laravel app
```

> Note: `BackEnd/docker-php83/docker-php83/` is an older duplicate copy kept for reference. Use the outer `BackEnd/docker-php83/` for setup and development.

## Features

- Customer: product listing, product detail, cart, registration/login, checkout, order history
- Admin: product create/edit/delete, dashboard stats, order status updates
- Role-based login (customer vs admin)
- Seeders for admin user and starter products

## Requirements

- Git
- Docker Desktop with Docker Compose v2 (or Docker Engine + Compose on Linux)
- Node.js 18+ (Node 20 recommended) and npm
- Free local ports: `3000` (UI), `8082` (API), `8081` (phpMyAdmin), `3307` (MySQL)

## Run it on a new device

### 1. Clone

```bash
git clone https://github.com/angelitoflordeliza/E-Commerce.git
cd E-Commerce
```

### 2. Configure and start the backend

From the repo root:

```bash
cd BackEnd/docker-php83/src
cp .env.example .env          # Windows PowerShell: copy .env.example .env
cd ..
```

Keep these values in `.env` so Laravel can reach MySQL inside Docker:

```ini
DB_CONNECTION=mysql
DB_HOST=mysql-db
DB_PORT=3306
DB_DATABASE=pastry_ecommerce
DB_USERNAME=user
DB_PASSWORD=pass
```

Then build and prepare the app:

```bash
docker compose up -d --build
docker compose exec app composer install
docker compose exec app npm install
docker compose exec app npm run build
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
```

If the database already exists and you want a clean reset:

```bash
docker compose exec app php artisan migrate:fresh --seed
```

### 3. Start the React frontend

From `BackEnd/docker-php83`:

```bash
cd ../../FrontEnd
npm install
npm start
```

Or from the repo root in a new terminal:

```bash
cd FrontEnd
npm install
npm start
```

### 4. Open the app

| Service | URL |
| --- | --- |
| Web app | http://localhost:3000 |
| API | http://localhost:8082/api/products |
| phpMyAdmin | http://localhost:8081 |
| MySQL | `localhost:3307` |

### Default login

The seeder creates an admin account:

- Username: `admin`
- Password: `adminpassword`
- Email: `admin@example.com`

Create customer accounts through the app's Register flow.

Change these seeded credentials before using the app outside a local development environment.

## Useful commands

Run from `BackEnd/docker-php83`:

```bash
docker compose ps                              # container status
docker compose logs -f app                     # follow Laravel/Apache logs
docker compose logs -f db                      # follow MySQL logs
docker compose exec app bash                   # shell inside the app container
docker compose down                            # stop containers (data volume kept)
docker compose down -v                         # stop containers and delete DB volume
```

Run from `FrontEnd`:

```bash
npm start                                      # dev server on :3000
npm run build                                  # production build
npm test                                       # CRA test runner
```

## Configuration notes

- React calls relative `/api` URLs (`FrontEnd/src/config/api.js`). `FrontEnd/package.json` has `"proxy": "http://localhost:8082"`, so the CRA dev server forwards API calls to Laravel. If you change the backend port, update that proxy.
- `BackEnd/docker-php83/src/.env` is not committed. Only `.env.example` is tracked, so every device must copy it and generate its own `APP_KEY`.
- `DB_HOST=mysql-db` matches the MySQL container name in `docker-compose.yml`. Using the Compose service name `db` also works.
- `node_modules/`, `vendor/`, `build/`, generated caches, logs, and real `.env` files are ignored by Git.

## Troubleshooting

- **Port already in use:** change the host ports in `BackEnd/docker-php83/docker-compose.yml`, then update the React proxy and `APP_URL` to match.
- **API returns 500 or database errors:** confirm `.env` exists in `BackEnd/docker-php83/src`, then check `docker compose logs db` and rerun `php artisan migrate --seed` inside the app container.
- **Frontend shows a blank page:** run `npm install` in `FrontEnd/` and check the browser console/dev-server output. Clear stale build output with `npm run build` if needed.
- **API route returns 404:** clear Laravel caches with `docker compose exec app php artisan route:clear` and `docker compose exec app php artisan config:clear`.
- **Permission errors on Linux/macOS:** run `docker compose exec app chown -R www-data:www-data storage bootstrap/cache` from `BackEnd/docker-php83`.
- **After pulling new dependencies:** rerun `composer install` inside the app container and `npm install` in `FrontEnd/`.

## Git notes

- Default branch: `main`.
- Existing project history is preserved.
- Generated dependencies and local secrets stay out of the repo via `.gitignore`.
