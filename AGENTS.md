# AGENTS.md

This is a **Laravel 6.x** scaffold project with auth scaffolding (Login, Register, Password Reset, Email Verification) and no custom app code yet.

## Commands

```bash
# serve locally
php artisan serve

# compile frontend assets (Laravel Mix v5)
npm run dev        # development build
npm run watch      # watch mode
npm run prod       # production build

# tests use in-memory SQLite — no DB setup needed
php vendor/bin/phpunit                          # run all tests
php vendor/bin/phpunit tests/Unit/ExampleTest.php         # single unit test
php vendor/bin/phpunit tests/Feature/ExampleTest.php      # single feature test
```

## Testing

- Tests bootstrap via `tests/CreatesApplication.php` — no manual `.env` config needed.
- `tests/Unit` extends `PHPUnit\Framework\TestCase` (Laravel-free).
- `tests/Feature` extends `Tests\TestCase` (Laravel app bootstrap).
- Feature tests can use `RefreshDatabase` trait (`phpunit.xml` sets SQLite `:memory:`).
- Test env overrides are in `phpunit.xml` `<php>` block (cache=array, queue=sync, session=array, bcrypt=4 rounds).

## Structure

| Path | Purpose |
|---|---|
| `app/` | PSR-4 `App\` namespace |
| `app/Http/Controllers/Auth/` | Built-in auth controllers |
| `routes/web.php` | Web routes (only `/` welcome route now) |
| `routes/api.php` | API routes |
| `database/migrations/` | Default users, password_resets, failed_jobs tables |
| `resources/views/` | Blade templates |
| `resources/js/` | JS entry (compiled by Laravel Mix) |
| `resources/sass/` | SCSS entry |
| `config/` | Laravel config files |
| `tests/` | PSR-4 `Tests\` namespace |

## Framework quirks (Laravel 6)

- Requires PHP ^7.2.5|^8.0
- `.env` is required at runtime; copy from `.env.example` and set `APP_KEY` via `php artisan key:generate`
- Route model binding uses `RouteServiceProvider`
- Mix v5 uses webpack 4 — no `vite.config.js`
