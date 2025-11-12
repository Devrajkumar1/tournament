# GTW – Gaming Tournament Website (PHP, MySQL)

Minimal, self-contained PHP (no framework) starter to host tournaments for **Free Fire, BGMI, Mini Militia**.
Features: auth (register/login), list/create tournaments (admin), register to tournament, submit result with screenshot, simple leaderboard, dashboard.

## Requirements
- PHP 8.1+ with PDO MySQL, mbstring, fileinfo
- MySQL 8+ (or MariaDB 10.5+)
- Web server (Apache with .htaccess or Nginx + PHP-FPM)

## Setup
1. **Create DB** and import schema + seed:
   ```sql
   CREATE DATABASE gaming_tournament CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   USE gaming_tournament;
   SOURCE migrations/schema.sql;
   SOURCE migrations/seed.sql;
   ```
2. **Configure DB credentials** in `config/config.php` or via env vars `DB_DSN`, `DB_USER`, `DB_PASS`.
   - Example DSN: `mysql:host=127.0.0.1;dbname=gaming_tournament;charset=utf8mb4`
3. **Serve** the `/public` directory (document root) via Apache/Nginx or run:
   ```bash
   php -S localhost:8000 -t public
   ```
4. **Login as admin**: email `admin@example.com` / password `Admin@123`.
   - Create tournaments at `/admin/tournaments/create`.
5. **Register a new player account**, join a tournament, and submit a result with a screenshot.
   Uploaded images are stored under `storage/uploads/` and served via `/storage/uploads/...`

## Notes & Next Steps
