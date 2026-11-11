# Installation

## Requirements

- **PHP 8.3, 8.4 or 8.5** (CI-verified on all three)
- **ext-curl**, **ext-json**, **ext-mbstring** (all standard — no native
  libSQL extension)
- Composer (recommended)
- A libSQL endpoint: [Turso Cloud](https://turso.tech) (`libsql://…turso.io`)
  or a self-hosted `libsql-server` (`sqld`)

## Install

```bash
composer require darkterminal/turso-client-http
```

No post-install steps, no Artisan command, no `php.ini` changes.

## Verify

```bash
php -v            # 8.3+
php -m | grep -E 'curl|json|mbstring'
```

```php
<?php
// quick smoke test against http://127.0.0.1:8081 (default local sqld)
require 'vendor/autoload.php';

$db = new Darkterminal\TursoHttp\LibSQL(
    'dbname=http://127.0.0.1:8081&authToken=<token>'
);
echo $db->version(), PHP_EOL;
```

Expected output example (from a local `sqld` container):

```
sqld 0.24.33 (d6c75af6 2026-08-23)
```

## A note on Packagist

The package is published on Packagist from GitHub tags. After a new release,
if `composer show -a darkterminal/turso-client-http` doesn't list it yet,
bump the crawl from the package page on packagist.org ("Update" button) or
wait for the webhook.
