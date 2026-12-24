# Laravel on Figala

Laravel 13 with PostgreSQL on FrankenPHP: Vite assets, a generated app key, HTTPS behind the proxy and migrations before every deployment.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=laravel)

## Deploy

- The button above: a new repository in your GitHub account, a Figala project, the first deployment.
- Or with the CLI: `npx figala templates deploy laravel --repo my-app`.
- Or ask your AI agent: "Deploy the Figala Laravel template".

Every push to the repository deploys. `figala.toml` describes the service; the health check is `/up`.

## Start editing

Edit `routes/web.php` and `resources/views/welcome.blade.php` and push. The guide with the limits, the environment variables and the usual errors:
https://figala.dev/docs/frameworks/laravel

The application skeleton is [laravel/laravel](https://github.com/laravel/laravel) (MIT, Taylor Otwell) with four small changes: the
PostgreSQL extension in `composer.json`, the app key in `config/app.php`, the trusted proxy in `bootstrap/app.php`, and `figala.toml`.
