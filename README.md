# users

User authentication built with a home-made PHP MVC pattern (composer package name `langeler/perunio-mvc`): sign-in, registration, profile, and an admin area for accounts, settings and e-mail templates.

- **Period:** March 2021
- **Stack:** PHP ≥ 7.0 without a framework, MySQL (`dump.sql`), SCSS
- **Structure:** `app/{core,models,controllers,views}` (with `views/admin`), `public/assets`, `config/`, `cache/`
- **Running it:** import `dump.sql`, set the database in `config.php`, serve `public/`.
