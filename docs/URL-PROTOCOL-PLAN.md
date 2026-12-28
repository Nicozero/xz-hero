# URL Protocol and Compatibility Plan

## Goal

Rewrite the Bandwidth Hero proxy in Rust while keeping the existing Bandwidth Hero browser extension compatible. Users should be able to override extension settings by adding configuration parameters to the **proxy base URL**. The extension should not need to change just to use these overrides.

The design is **path-based configuration + legacy query compatibility**.

## 1. Canonical request shape

The proxy base URL contains user overrides in its path. The extension continues appending its existing query string:

```text
Configured proxy base:
https://server.hero/q=50&bw=1

Request made by the existing extension:
https://server.hero/q=50&bw=1?url=ENCODED_IMAGE_URL&jpeg=0&bw=0&l=40
```

In this request:

- `/q=50&bw=1` is the path-based user configuration.
- `url`, `jpeg`, `bw`, and `l` are the legacy query parameters emitted by the extension.
- The path options must be parsed from the raw URL path, not from the query string.

The image URL remains in the legacy `url` query parameter for extension compatibility. Do not require the extension to move the image URL into the path.

A direct path-target form such as `/q=50&bw=1/https://image.url/image.jpg` is **not** the canonical extension request format in this plan. It may be considered separately, but should not be mixed into the initial implementation.

## 2. Configuration precedence

Resolve each setting independently using this order:

1. **Path configuration** — explicit user overrides in the configured proxy URL.
2. **Legacy query configuration** — values supplied by the existing extension.
3. **Proxy defaults** — fallback when neither source supplies a value.

Example:

```text
Path:  /q=50&bw=1
Query: ?url=...&jpeg=0&bw=0&l=40
```

Effective settings:

- Quality: `50` (path `q` overrides legacy `l=40`).
- Grayscale: enabled (path `bw=1` overrides legacy `bw=0`).
- Format: determined by legacy `jpeg=0`, unless a path format override is supplied.

This is **source precedence**, not first-occurrence or last-occurrence precedence. Query parameter order must not decide whether a path override wins.

## 3. Initial parameter compatibility

Normalize aliases into canonical internal settings before resolving precedence.

| Canonical setting | Path / modern name | Legacy query name |
|---|---|---|
| Quality | `q` (and optionally `quality`) | `l` |
| Grayscale | `bw` (and optionally `grayscale`) | `bw` |
| Output format | `format` | `jpeg` |

Preserve the legacy extension's parameter meanings:

- `l`: compression quality.
- `bw=1`: grayscale enabled; `bw=0`: disabled.
- `jpeg=1`: request JPEG; `jpeg=0`: do not request JPEG (WebP when supported).

The Rust implementation should parse these values explicitly rather than reproducing accidental JavaScript truthiness behavior. Validate ranges and accepted values. Unknown path options should have a documented, predictable behavior (prefer a clear client error rather than silently changing a different setting).

Additional options (for example width, height, fit, or newer output controls) can be added later using the same path-override mechanism. Each new option must have a defined type, validation rule, default, and legacy mapping if one exists.

## 4. URL parsing requirements

- Split the incoming request into its raw path and query before decoding either.
- Parse path options only from the configuration portion of the path.
- Parse the legacy `url` and extension options from the query string.
- Keep the source image URL as one query value. The extension already URL-encodes it; decode it exactly once.
- Do not parse the embedded image URL's own query parameters as proxy options.
- Reject a missing or duplicated `url` parameter.
- Reject malformed configuration, invalid values, and ambiguous route forms.
- Preserve duplicate query entries while parsing; do not collapse the query into a map before validation.
- Treat URL fragments correctly: fragments are not sent in HTTP requests. Source URLs containing reserved characters must be encoded as a single `url` value.

## 5. Compatibility requirements

- Existing requests such as `/\u003furl=ENCODED_IMAGE_URL&jpeg=0&bw=0&l=40` continue to work with no extension changes.
- A proxy configured with a path prefix such as `/q=50&bw=1` accepts the existing extension's appended legacy query.
- Path overrides win over conflicting legacy values.
- Unspecified path settings inherit from legacy query values.
- Settings absent from both sources use proxy defaults.
- The root legacy endpoint remains supported.

## 6. Implementation phases

1. **Lock the URL contract** — document the configured proxy base URL and the final request URL separately.
2. **Implement raw URL parsing** — separate path configuration from the legacy query without losing encoded source URL data.
3. **Normalize parameters** — map legacy and modern names to canonical settings and parse values strictly.
4. **Resolve configuration** — apply path override > legacy query > default independently per setting.
5. **Add compatibility tests** — cover legacy-only requests, path-only overrides plus legacy requests, conflicts, missing values, malformed values, duplicate `url`, and encoded image URLs.
6. **Integrate the Rust proxy** — feed the resolved configuration into fetching and image transformation.
7. **Harden the proxy** — enforce HTTP/HTTPS-only source URLs, SSRF protections (including redirect and DNS/IP validation), timeouts, response-size limits, and safe redirect handling.

## 7. Acceptance examples

### Legacy request (must remain valid)

```text
/proxy?url=https%3A%2F%2Fimage.url%2Fimage.jpg&jpeg=0&bw=0&l=40
```

### User overrides quality and grayscale

```text
/q=50&bw=1?url=https%3A%2F%2Fimage.url%2Fimage.jpg&jpeg=0&bw=0&l=40
```

Expected: quality `50`, grayscale enabled, format from legacy `jpeg=0`.

### Path format override beats legacy format

```text
/format=jpeg?url=https%3A%2F%2Fimage.url%2Fimage.jpg&jpeg=0
```

Expected: JPEG output.

---

**Decision:** use path-based user overrides and retain the original query-string protocol for the existing extension. The path is the higher-priority configuration layer; the legacy query is the compatibility layer.
