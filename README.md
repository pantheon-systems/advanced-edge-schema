# Pantheon Advanced Edge schema

JSON Schema for `pantheon-edge.yml`, the Advanced Edge configuration file for one Pantheon site
environment.

| Version | Schema | URL |
| ------- | ------ | --- |
| v1 | [`v1.json`](v1.json) | `https://raw.githubusercontent.com/pantheon-systems/advanced-edge-schema/main/v1.json` |

## Using the schema

Editors with YAML schema support validate the file when its first line is:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/pantheon-systems/advanced-edge-schema/main/v1.json
```

## Sections

| Key | Description |
| --- | ----------- |
| `geolocation_header` | Inject the `Pantheon-Geo` request header into origin requests. |
| `device_detection` | Inject the `Pantheon-Device-Type` request header into origin requests. |
| `rate_limit` | Rate limiting by client IP or JA4 fingerprint. |
| `headers` | Static response headers set at the edge. |
| `canonical_hosts` | Canonical hosts and the aliases folded to them before redirects and masking are matched. |
| `redirects` | Edge redirects. |
| `masking` | Domain masking: proxy matched requests to another origin, the visitor's URL unchanged. |

Any other top-level key is reported as an error.

## Versioning

A published version does not change incompatibly: a new key or value may be added to `v1.json`,
but a change that rejects a file v1 accepts goes into a new `v2.json`.

## License

[MIT](LICENSE)
