# Pantheon Advanced Edge schema

This repository holds the JSON Schema for `pantheon-edge.yml`, the Advanced Edge configuration
file for one Pantheon site environment. The schema defines which keys the file may contain, their
types and allowed values, and the rules between them, so the file can be checked before it is
pushed.

| Version | Schema | URL |
| ------- | ------ | --- |
| v1 | [`v1.json`](v1.json) | `https://raw.githubusercontent.com/pantheon-systems/advanced-edge-schema/main/v1.json` |

v1 covers [geolocation](#geolocation) and [rate limiting](#rate-limiting). Any other top-level
key is reported as an error.

## Using the schema

Point your editor or validator at the schema URL. Editors with YAML schema support read this
comment on the first line of `pantheon-edge.yml`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/pantheon-systems/advanced-edge-schema/main/v1.json
```

Any JSON Schema draft 2020-12 validator can also check the file against `v1.json`.

## Geolocation

| Key | Type | Description |
| --- | ---- | ----------- |
| `geolocation_header` | boolean | Inject the `Pantheon-Geo` request header into origin requests. |

```yaml
geolocation_header: true
```

## Rate limiting

`rate_limit` sets rate limiting for the site environment. If it is absent, the environment is not
rate limited.

| Key | Required | Values | Description |
| --- | -------- | ------ | ----------- |
| `criteria` | yes | `ip`, `ja4` | What the limiter keys on: the client IP or its JA4 TLS fingerprint. |
| `tier` | yes | `relaxed`, `standard`, `strict`, `extreme`, `noop` | Which rate limiting tier applies. `noop` is deliberately unlimited. |
| `penalty_seconds` | no | integer, 0 – 4294967295 | How long a caught client stays penalised. If omitted, the platform default applies: 120s, or 60s for `extreme`. Omitting it and setting `0` are different. |
| `fingerprint_missing_policy` | no | `skip`, `fallback_ip`, `block` | What to do when the request has no JA4 fingerprint. If omitted, it behaves as `skip`. |

Rules between fields:

- `fingerprint_missing_policy` is only allowed with `criteria: ja4`. Only `ja4` reads a fingerprint.
- `penalty_seconds` is not allowed with `tier: noop`. `noop` applies no limit, so there is nothing
  to penalise.
- A non-zero `penalty_seconds` must be longer than the tier's period:

  | Tier | Period | `penalty_seconds` |
  | ---- | ------ | ----------------- |
  | `relaxed` | 60s | `0` or more than `60` |
  | `standard`, `strict`, `extreme` | 10s | `0` or more than `10` |

```yaml
rate_limit:
  criteria: ja4
  tier: standard
  penalty_seconds: 30
  fingerprint_missing_policy: fallback_ip
```

## Versioning

A published version does not change incompatibly: a new key or value may be added to `v1.json`,
but a change that rejects a file v1 accepts goes into a new `v2.json`.

## Contributing

A change to the schema must keep it valid JSON Schema draft 2020-12 and must follow the
versioning rule above.

## License

[MIT](LICENSE)
