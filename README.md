# Pantheon Advanced Edge schema

This repository holds the JSON Schema for `pantheon-edge.yml`, the Advanced Edge configuration
file for one Pantheon site environment. The schema defines which keys the file may contain, their
types and allowed values, and the rules between them, so the file can be checked before it is
pushed.

| Version | Schema | URL |
| ------- | ------ | --- |
| v1 | [`v1.json`](v1.json) | `https://raw.githubusercontent.com/pantheon-systems/advanced-edge-schema/main/v1.json` |

v1 covers [geolocation and device detection](#geolocation-and-device-detection),
[rate limiting](#rate-limiting), [response headers](#response-headers),
[canonical hosts](#canonical-hosts), [redirects](#redirects) and [masking](#masking). Any other
top-level key is reported as an error.

## Using the schema

Point your editor or validator at the schema URL. Editors with YAML schema support read this
comment on the first line of `pantheon-edge.yml`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/pantheon-systems/advanced-edge-schema/main/v1.json
```

Any JSON Schema draft 2020-12 validator can also check the file against `v1.json`.

## Geolocation and device detection

| Key | Type | Description |
| --- | ---- | ----------- |
| `geolocation_header` | boolean | Inject the `Pantheon-Geo` request header into origin requests. |
| `device_detection` | boolean | Inject the `Pantheon-Device-Type` request header (`mobile`, `tablet` or `desktop`) into origin requests. |

```yaml
geolocation_header: true
device_detection: true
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

## Response headers

`headers.response` sets static response headers at the edge. Each header is a key holding a
`value` and an optional `override_origin`. A header not listed below is reported as an error.

| Key | Required | Values | Description |
| --- | -------- | ------ | ----------- |
| `value` | yes | depends on the header | The header's value. |
| `override_origin` | no | boolean | `true` replaces a value the origin sent. If omitted or `false`, the origin wins: the edge sets the header only when the origin response lacks it. |

| Key | Header | `value` |
| --- | ------ | ------- |
| `x_frame_options` | `X-Frame-Options` | `DENY` or `SAMEORIGIN`. |
| `x_content_type_options` | `X-Content-Type-Options` | `nosniff`. |
| `referrer_policy` | `Referrer-Policy` | One of `no-referrer`, `no-referrer-when-downgrade`, `origin`, `origin-when-cross-origin`, `same-origin`, `strict-origin`, `strict-origin-when-cross-origin`, `unsafe-url`. A single policy, not a fallback list. |
| `x_xss_protection` | `X-XSS-Protection` | `0`, `1`, `"1; mode=block"` or `"1; report=<uri>"`, where `<uri>` is an absolute `https://` URL or an absolute path. |
| `content_security_policy` | `Content-Security-Policy` | Directives and their sources, see [below](#content-security-policy). |
| `content_security_policy_report_only` | `Content-Security-Policy-Report-Only` | Same as `content_security_policy`. |
| `permissions_policy` | `Permissions-Policy` | Features and their allowlists, see [below](#permissions-policy). |
| `x_robots_tag` | `X-Robots-Tag` | Crawler directives, see [below](#x-robots-tag). |
| `access_control_allow_origin` | `Access-Control-Allow-Origin` | `"*"`, `"null"` or one https origin. |
| `access_control_allow_methods` | `Access-Control-Allow-Methods` | A list of `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`. |
| `access_control_allow_headers` | `Access-Control-Allow-Headers` | A list of 1 to 64 header names: letters, digits, `-`, `_` and `.`. |
| `access_control_allow_credentials` | `Access-Control-Allow-Credentials` | `true`. To leave the header out, omit the key. |

An https origin is written as a browser serializes it: lowercase, at least two DNS labels, an
optional port, no path and no trailing slash, e.g. `https://app.example.com`.

Rules between headers:

- `access_control_allow_credentials` is not allowed with `access_control_allow_origin: "*"`.
  Browsers refuse a credentialed response that allows every origin.

### Content-Security-Policy

`value` maps each directive to a list of sources: 1 to 64 directives, up to 256 sources each. A
directive name is lowercase letters, digits and hyphens. A source is written exactly as in the
header, with no spaces, commas or semicolons, and keywords in single quotes: `"'self'"`. A
directive without sources takes an empty list.

A keyword without its single quotes, such as `self` or `unsafe-inline`, is reported as an error:
browsers would read it as a host name.

### Permissions-Policy

`value` maps each feature to its allowlist: 1 to 128 features, up to 64 entries each. A feature
name is lowercase letters, digits and hyphens, starting with a letter. An entry is `self`, `"*"`
(quoted, as YAML reads a bare `*` as an alias) or an https origin. An empty list disables the
feature.

### X-Robots-Tag

`value` holds at least one of these keys:

| Key | Values | Description |
| --- | ------ | ----------- |
| `user_agent` | letters, digits and hyphens | Limits the directives to one crawler, e.g. `googlebot`. If omitted, they apply to every crawler. Needs at least one other key. |
| `directives` | list of `all`, `noindex`, `nofollow`, `none`, `noarchive`, `nosnippet`, `notranslate`, `noimageindex`, `indexifembedded` | The directives. |
| `max_snippet` | integer, `-1` or more | Snippet length in characters. `-1` means no limit. |
| `max_video_preview` | integer, `-1` or more | Video preview length in seconds. `-1` means no limit. |
| `max_image_preview` | `none`, `standard`, `large` | Largest image preview. |
| `unavailable_after` | date or timestamp | When the page drops out of search results: an ISO 8601 date (`2027-04-25`) or an RFC 3339 timestamp. |

```yaml
headers:
  response:
    x_frame_options:
      value: SAMEORIGIN
    x_content_type_options:
      value: nosniff
      override_origin: true
    content_security_policy:
      value:
        default-src: ["'self'"]
        img-src: ["'self'", "data:"]
        upgrade-insecure-requests: []
    permissions_policy:
      value:
        geolocation: []
        camera: [self, "https://app.example.com"]
    x_robots_tag:
      value:
        user_agent: googlebot
        directives: [noindex, nofollow]
    access_control_allow_origin:
      value: https://app.example.com
    access_control_allow_credentials:
      value: true
```

## Canonical hosts

`canonical_hosts` lists the site environment's canonical hosts, 1 to 100 of them. Each one names
the alias hosts that are folded to it before [redirect](#redirects) and [masking](#masking) rules
are matched.

| Key | Required | Values | Description |
| --- | -------- | ------ | ----------- |
| `host` | yes | hostname | The canonical host. |
| `aliases` | no | list of 1 to 100 hostnames | Hosts treated as `host` when rules are matched. |

A hostname is lowercase letters, digits and hyphens, with at least two labels and no port, e.g.
`www.example.com`.

How hosts apply to rules:

- A rule on an alias host counts as a rule on its canonical host.
- A rule without `match.host` applies to every canonical host.
- Without `canonical_hosts`, a redirect rule needs its own `match.host` or `match.path`, and a
  masking rule its own `match.host`. A redirect rule with a path and no host then applies to any
  host.

```yaml
canonical_hosts:
  - host: www.example.com
    aliases: [example.com, old.example.com]
```

## Paths and tokens

`match.path` in a redirect or masking rule is a literal path (`/about`, `/docs/`) or a prefix
ending in `/*` (`/blog/*`, `/*`). A prefix has at most four segments before the `*`, the deepest
the edge matches. A path is at most 512 characters, written as the edge sees it:

- visible ASCII only;
- no `?`, `#`, `|`, `\`, and no `*` other than the final one;
- `"`, `<`, `>`, `^`, `` ` ``, `{` and `}` percent-encoded;
- percent escapes in uppercase hex (`%2F`, not `%2f`), never of a letter, digit, `-`, `.`, `_` or
  `~`;
- no empty, `.` or `..` segments.

A redirect `target` and a masking `rewrite` may contain these tokens:

| Token | Value | Example for `/blog/*` and the request `/blog/2024/post` |
| ----- | ----- | ------------------------------------------------------- |
| `$path` | The full request path. | `/blog/2024/post` |
| `$prefix` | The fixed part of a `/*` path. | `/blog` |
| `$wildcard` | The rest of the path after `$prefix`. | `/2024/post` |

A token cannot be followed directly by a letter, digit or `_`, and `$` is not allowed anywhere
else.

## Redirects

`redirects` sets edge redirects for the site environment. If it is absent, nothing is redirected.

| Key | Required | Values | Description |
| --- | -------- | ------ | ----------- |
| `case_insensitive` | no | boolean | Match paths case-insensitively. If omitted, matching is case-sensitive. |
| `rules` | yes | list of 1 to 10000 rules | The redirect rules. |

Each rule:

| Key | Required | Values | Description |
| --- | -------- | ------ | ----------- |
| `match` | yes | object | When the rule applies: at least one of `host`, `path` and `geo`. |
| `match.host` | no | hostname or `"*"` | The request host. `"*"` matches any host. |
| `match.path` | no | [path](#paths-and-tokens) | The request path. If omitted, the rule matches every path on the host. |
| `match.geo` | no | object | The visitor's location: at least one of `country` (two uppercase letters or digits, e.g. `DE`), `region` (one to three uppercase letters or digits) and `lang` (two or three lowercase letters, e.g. `de`). |
| `status` | yes | `301`, `302`, `307`, `308` | The redirect status code. |
| `target` | yes | string, up to 2048 characters | Where to redirect: a path starting with `/` or an absolute `http://` or `https://` URL. Visible ASCII only, and may contain [tokens](#paths-and-tokens). |
| `set_cookie` | no | list of 1 to 10 strings | `Set-Cookie` values, one header each, written as `name=value[; attributes]`. |

Rules between fields:

- `match.host: "*"` needs a `match.path`. Without one, the rule would match every request.
- `match.geo.region` needs `match.geo.country`.
- `$wildcard` and `$prefix` are only allowed when `match.path` ends in `/*`. In any other rule
  they have no value.
- A relative `target` cannot start with `//`, `/\` or `/$`. A browser could read each as a link
  to another host.

Which rule wins:

- Among rules for different hosts and paths, the most specific match wins, whatever the order.
- Rules that come down to the same geo, host and path collide, and the first one listed wins. A
  rule without a host counts for every canonical host, a rule on an alias host counts for its
  canonical host, and with `case_insensitive` paths that differ only in case are the same path.

```yaml
redirects:
  case_insensitive: true
  rules:
    - match:
        path: /old-page
      status: 301
      target: /new-page
    - match:
        path: /blog/*
      status: 301
      target: /articles$wildcard
    - match:
        host: www.example.com
        path: /
        geo:
          country: DE
      status: 302
      target: https://www.example.de/
      set_cookie:
        - "geo_redirect=1; Path=/; Max-Age=3600"
```

## Masking

`masking` proxies matched requests to another origin while the visitor's URL stays unchanged. If
it is absent, nothing is masked.

| Key | Required | Values | Description |
| --- | -------- | ------ | ----------- |
| `case_insensitive` | no | boolean | Match paths case-insensitively. If omitted, matching is case-sensitive. |
| `rules` | yes | list of 1 to 10000 rules | The masking rules. |

Each rule:

| Key | Required | Values | Description |
| --- | -------- | ------ | ----------- |
| `match` | yes | object | When the rule applies: at least one of `host` and `path`. There is no `"*"` host and no `geo`. |
| `match.host` | no | hostname | The request host. |
| `match.path` | no | [path](#paths-and-tokens) | The request path. If omitted, the rule masks the whole host. |
| `origin_host` | yes | hostname | The origin the request is proxied to. |
| `origin` | no | `pantheon`, `external`, `decoupled-fastly`, `decoupled-cloudflare` | What kind of origin `origin_host` is. If omitted, `pantheon`. |
| `mode` | no | `passthrough`, `prefix-strip`, `conditional-prefix-strip` | How the matched prefix is treated in the upstream path. If omitted, `passthrough`. |
| `rewrite` | no | string, up to 2048 characters | The upstream path, starting with `/` or with a [token](#paths-and-tokens). When set, it alone builds the upstream path: `mode`, `wp_admin` and `trailing_slash` are ignored. |
| `backchannel` | no | boolean | Send the Pantheon backchannel headers to the origin. If omitted, `false`. |
| `wp_admin` | no | boolean | Treat the origin as WordPress and keep `wp-admin` requests on it. If omitted, `false`. |
| `trailing_slash` | no | boolean | Add a trailing slash to the upstream path. If omitted, `false`. |
| `drop_query` | no | boolean | Drop the visitor's query string before the request reaches the origin. If omitted, `false`. |

Rules between fields:

- Without `canonical_hosts`, every rule needs a `match.host`. A path alone would have no host to
  apply to.
- `backchannel: true` needs `origin` to be `pantheon` or omitted. Backchannel headers are only
  sent to a Pantheon origin.
- `drop_query: true` needs a `rewrite`. The query string is only dropped when a rewrite builds the
  upstream path.
- A `rewrite` cannot start with `//`, `/\` or `/$`.
- Which tokens a `rewrite` may use depends on `match.path`:

  | `match.path` | `$path` | `$prefix` | `$wildcard` |
  | ------------ | ------- | --------- | ----------- |
  | literal, e.g. `/about` | yes | no | no |
  | prefix, e.g. `/blog/*` | yes | yes | yes |
  | `/*` | yes | no | yes, the full path |
  | omitted | yes | no | yes, the full path |

Which rule wins: among rules for different hosts and paths, the most specific match wins, whatever
the order. Rules that come down to the same host and path collide, and the first one listed wins,
counted as for [redirects](#redirects).

```yaml
masking:
  rules:
    - match:
        host: www.example.com
        path: /shop/*
      origin_host: shop.example.net
      mode: prefix-strip
    - match:
        host: www.example.com
        path: /docs/*
      origin_host: docs.example.org
      origin: external
      rewrite: /v2$wildcard
      drop_query: true
```

## Versioning

A published version does not change incompatibly: a new key or value may be added to `v1.json`,
but a change that rejects a file v1 accepts goes into a new `v2.json`.

## Contributing

A change to the schema must keep it valid JSON Schema draft 2020-12 and must follow the
versioning rule above.

## License

[MIT](LICENSE)
