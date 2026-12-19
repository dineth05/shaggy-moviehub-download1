# SHAGGY Download Hub (separate project)

A standalone PHP + MySQL link directory. It does not modify or depend on the existing SHAGGY Movie HUB project.

## What it does
- Separate admin login and movie database.
- Admin enters only a movie title and an authorized external source-page URL.
- Generates a stable page URL using a slug, e.g. `https://your-domain.example/download/movie-title`.
- Copy button for generated URLs.
- Website base domain can be saved once in **Admin → Settings** and is reused for every later movie. If left blank, the app detects its current hosted domain.
- Duplicate movie names get a numeric suffix (`movie-title-2`).

## Important integration boundary
The saved external URL is opened as the provider's own page. This project does not scrape third-party sites, extract hidden/temporary server URLs, hide the provider's interface, or bypass provider restrictions. Use only links and media you are authorized to share. To show server choices inside this site, obtain the provider's documented API/embedding permission first.

## Deploy on EthioDeploy
1. Create a **new, separate GitHub repository** for this folder. Do not replace or edit the old repository.
2. Create a new PHP service in EthioDeploy from this new repository.
3. Add a MySQL database and set/inject `DATABASE_URL`.
4. Import `schema.sql` into that database.
5. Open `/install` once and create an admin account (password must be 12+ characters).
6. After the admin is created, `/install` is locked automatically.
7. Sign in at `/admin/login`.
8. Open **Settings**, enter your final domain such as `https://shaggy.example`, and save it once. Future generated links will use that saved domain. If you later change domains, update this setting once.

## Requirements
- PHP 8.1+
- PDO MySQL extension
- MySQL 5.7+ / MariaDB 10.4+
- Web server configured to route unknown paths to `public/index.php` (front-controller fallback).

Set the service document root to `public/` if the host requires it. Never commit database credentials.
