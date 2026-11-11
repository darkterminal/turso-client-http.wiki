# Known Limitations

## HTTP-only

This client speaks Hrana **over HTTP**. It does not:

- link against the native libSQL PHP extension (there is no `.so` here),
- do embedded replicas or native sync,
- work offline in any mode.

For the native extension, see `turso-driver-laravel` / `turso-doctrine-dbal`
(they are separate packages).

## No offline / journaled writes

The "offline writes" flavors of libsql-server / Turso Cloud require native
sync semantics (`.sync()`, local WAL drain). A plain HTTP client cannot
participate, so **these modes are unsupported** and untested — use the native
extension instead.

## Errors are exceptions, not silent

Server-side errors throw
`Darkterminal\TursoHttp\core\LibSQLError`. There is no `die()` / `exit()` in
the library; catch what you need. (Earlier releases in the 2.x line died with
an `echo` — upgrading is recommended.)

## DATETIME handling

Values that are not exactly `Y-m-d H:i:s` are returned as stored. Only exact
matches are converted UTC → `DB_TIMEZONE`
(when `DB_TIMEZONE` resolves to a timezone known to this package).

## Full-fetch results only

`LibSQLResult` is read fully into memory. There is no streaming cursor API.
For very large result sets, paginate in SQL (`LIMIT`/`OFFSET`).

## Hrana v2 and v3

Both are supported and normalized in one code path; the client does not
negotiate protocol version — it accepts what the server sends. If a future
server emits new typed-cell kinds, `LibSQLTypes::decode()` falls back to
passsing the raw cell through unchanged (yours to handle).

## PHP requirement

`^8.3` — older PHP versions are not supported.
