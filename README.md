# partielinsaf-compose

Docker Compose stack for the Partiel Insaf WordPress site.

- `db`: MySQL 8.4, named volume `partielinsaf_db`.
- `wordpress`: WordPress 7.1.4 on PHP 8.3 Apache, bound to `127.0.0.1:8100`.
- Site files: `/data/partielinsaf/wp-content`.
- Config: `/data/partielinsaf/wp-config.php`.
- PHP limits: `/data/partielinsaf/uploads.ini`.

Secrets are provided as `DB_PASSWORD` and `DB_ROOT_PASSWORD` environment variables at deploy time; none are stored in this repository.
