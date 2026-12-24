# Agent notes

- Laravel 13, PHP 8.3 (from `composer.json`), FrankenPHP; the web root is `public`, Vite builds the assets.
- The app key comes from the generated APP_SECRET (`config/app.php`); an APP_KEY of your own wins.
- `trustProxies` in `bootstrap/app.php` makes the links https behind the proxy.
- Migrations run before the switch (predeploy); sessions, cache and queue use the database.
- A queue worker or the scheduler is a second service in `figala.toml`: https://figala.dev/docs/frameworks/laravel.md
- Deployed on Figala; `figala.toml` is the configuration. Health: `GET /up` answers 200.
- Never commit secrets or `.env` files; set variables with `figala env set` (secrets are encrypted).
- Deploy: push to the default branch. Logs: `figala logs`; status: `figala status`.
