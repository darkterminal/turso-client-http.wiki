# Verification & Proof Harnesses

How we prove what this package claims.

## Test suite (Pest)

```bash
composer install
./vendor/bin/pest
```

- **60 tests, 103 assertions — all green.**
- The suite re-seeds a pristine database at bootstrap (drops all tables,
  recreates schema from `tests/_files/database/01_create_table.sql`, inserts
  the fixture files in sorted order, then creates `artists_backup`).
- Verified repeatedly from a completely empty database (drop-all first).
- `TURSO_HTTP_SKIP_SEED=1 ./vendor/bin/pest` skips the seed (e.g. smoke runs).
- The suite expects `libsql-server` on `127.0.0.1:8081` by default; override
  with `DB_URL`/`DB_TOKEN`. CI provisions a seeded sqld service container
  automatically.

## CI matrix

`.github/workflows/tests.yml` on every push to `main` and on PRs:

| PHP | Result |
|---|---|
| 8.3 | ✅ |
| 8.4 | ✅ |
| 8.5 | ✅ |

`composer.lock` resolves against PHP 8.3 (`config.platform.php = 8.3`), so
all three legs install the same dependency set.

## Laravel 12 end to end (`docker/laravel-proof/`)

Fresh Laravel 12 skeleton → this package installed via a path repository →
one artisan command asserts five things (service provider discovery, facade
resolution, connectivity, facade round trip, transaction commit):

```
PROOF-LARAVEL: {"ok":5,"fail":0,"all_ok":true, ...}
```

Green on **PHP 8.3 / 8.4 / 8.5**:

```bash
docker/laravel-proof/proof.sh          # all three
docker/laravel-proof/proof.sh 8.4      # one version
```

## What is **not** proven

- Offline / journaled-write modes against Turso Cloud or sqld — out of scope,
  not supported (see [Known Limitations](Known-Limitations)).
- Live Turso Cloud behavior — CI runs against a local, empty `sqld`, not a
  cloud database.
- DATETIME conversion across every possible stored format — only the
  exact `Y-m-d H:i:s` + known timezone path is code-verified.
- `DB_STRICT_QUERY=true` explain paths — present in code, not covered by the
  test suite.
