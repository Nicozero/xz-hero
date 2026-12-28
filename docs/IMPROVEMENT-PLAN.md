# Improvement Plan: Rust Rewrite and Proxy Modernization

## Goal

Replace the legacy Node.js/Express image proxy with a maintainable Rust service while preserving compatibility with the existing Bandwidth Hero browser extension.

The first release must make the new URL protocol work without requiring an extension update. Improvements to security, reliability, testing, and operational behavior should be part of the rewrite rather than postponed until after it.

## Current repository baseline

The current default branch is a Node.js/Express application:

- `server.js` registers the proxy only at `/`.
- `src/params.js` reads the source image from the legacy `url` query parameter.
- Legacy settings are `jpeg`, `bw`, and `l` (quality).
- `src/proxy.js` fetches the source image, then chooses compression or bypass.
- `src/compress.js` uses Sharp to produce WebP or JPEG.
- `src/redirect.js` redirects to the source URL when fetching or transformation fails.
- The current fetch configuration disables TLS certificate verification (`strictSSL: false`) and forwards selected request headers.

There is no Rust implementation in the current source tree yet. The existing `docs/URL-PROTOCOL-PLAN.md` records the path-override and legacy-query compatibility decision; this plan turns that decision into an implementation roadmap.

## 1. Lock the URL contract

Use **path-based configuration + legacy query compatibility**.

### Canonical request

Configured proxy base:

```text
https://server.hero/q=50&bw=1
```

Request made by the existing extension:

```text
https://server.hero/q=50&bw=1?url=https%3A%2F%2Fimage.url%2Fimage.jpg&jpeg=0&bw=0&l=40
```

Interpretation:

- The raw path contains user overrides: `q=50` and `bw=1`.
- The query contains the source URL and legacy extension settings.
- The source image URL remains in the legacy `url` query parameter.
- Do not require the extension to move the image URL into the path.
- Do not treat the embedded image URL's own query parameters as proxy settings.

A direct target-in-path form such as `/q=50&bw=1/https://image.url/image.jpg` is out of scope for the first release. Keep the protocol unambiguous.

### Per-setting precedence

Resolve each setting independently:

1. Explicit path override.
2. Legacy query value.
3. Service default.

This is source precedence, not query ordering. A path value always wins over a conflicting query value, regardless of parameter order.

| Setting | Path name | Legacy query name | Meaning |
|---|---|---|---|
| Quality | `q` (optionally `quality`) | `l` | Compression quality |
| Grayscale | `bw` (optionally `grayscale`) | `bw` | `1` enabled, `0` disabled |
| Output format | `format` | `jpeg` | `jpeg=1` requests JPEG; `jpeg=0` requests WebP where supported |

Normalize aliases to canonical internal settings before applying precedence. Do not let the shared legacy/path name `bw` cause the query value to overwrite a path override.

Preserve current defaults where they are intentional (currently quality 40, grayscale enabled, WebP unless JPEG is requested). Document any deliberate behavior change.

## 2. Implement a strict URL and configuration parser

Build this as a separate, well-tested Rust module, independent of the HTTP framework.

Requirements:

- Split the raw request target into path and query before decoding either component.
- Parse path configuration only from the designated configuration path.
- Parse the legacy query separately.
- Decode the `url` value exactly once.
- Require exactly one non-empty `url` parameter.
- Preserve duplicate query entries until validation; do not silently collapse them into a map.
- Reject malformed percent encoding, duplicate configuration keys, invalid values, and ambiguous route forms with a clear client error.
- Define behavior for unknown path options; prefer a clear error over silently ignoring a likely typo.
- Validate quality against the selected encoder's supported range.
- Accept only documented boolean and format values.
- Keep the root legacy endpoint working.

The parser should return a typed configuration object, not pass raw strings throughout the application.

## 3. Build the Rust service in layers

Keep protocol parsing, fetching, transformation, and HTTP response handling separate.

Suggested boundaries:

- **HTTP layer:** routing, request limits, authentication, status codes, and response headers.
- **Protocol layer:** raw path/query parsing, aliases, validation, and precedence.
- **Fetcher:** outbound HTTP requests, redirect policy, timeout, and response-size enforcement.
- **Image pipeline:** input inspection, format selection, grayscale, quality, and encoding.
- **Response layer:** content type, content length, cache policy, and compression metadata.

Choose maintained Rust crates for the HTTP server, outbound HTTP client, and image processing after checking current compatibility and platform support. Keep those choices behind small interfaces so they can be replaced without changing the URL contract.

## 4. Preserve observable extension behavior

Before replacing the old service, record its externally visible behavior and cover it with compatibility tests.

Must preserve unless explicitly documented otherwise:

- Existing root requests using `?url=...`.
- Legacy `jpeg`, `bw`, and `l` meanings.
- Existing authentication environment variables (`LOGIN` and `PASSWORD`) or a documented migration path.
- Successful image responses and their content types.
- Bypass behavior for unsupported or unsuitable images.
- Existing response metadata headers where applicable: `x-proxy-bypass`, `x-original-size`, and `x-bytes-saved`.
- A safe fallback when the origin cannot be fetched or the image cannot be transformed.

Do not blindly preserve unsafe implementation details. In particular, do not carry forward disabled TLS verification or unrestricted redirect behavior just for compatibility.

## 5. Security and network-safety improvements

The proxy downloads URLs supplied by clients, so SSRF protection is a release requirement.

- Permit only `http` and `https` source URLs.
- Reject loopback, private, link-local, multicast, unspecified, and other non-public destination IP ranges, including IPv4-mapped IPv6 addresses.
- Resolve and validate DNS results, and ensure the actual connection cannot bypass the validation (including DNS rebinding).
- Revalidate every redirect destination and enforce a small redirect limit.
- Reject URL credentials and unsupported ports unless explicitly required.
- Keep TLS certificate verification enabled.
- Set connection and total request timeouts.
- Enforce maximum downloaded bytes and reasonable image dimensions/pixel limits before expensive processing.
- Validate the response content type and inspect image data rather than trusting headers alone.
- Avoid forwarding arbitrary inbound headers. Define a minimal, documented allowlist and review whether forwarding cookies, referer, or client IP is necessary.
- Avoid logging full source URLs, credentials, cookies, or other sensitive request data.
- Return controlled errors; never expose internal stack traces or upstream secrets.

## 6. Image-processing behavior

- Support WebP and JPEG output as the initial compatibility formats.
- Preserve grayscale behavior and quality semantics.
- Preserve bypass behavior for non-images, empty responses, and cases where recompression is not appropriate.
- Define explicit behavior for animated images and transparency. Do not silently discard animation or transparency without documenting the trade-off.
- Enforce input pixel and memory limits before decoding.
- Add tests for malformed images, truncated data, large images, transparent PNGs, GIFs, and already-small images.
- Verify output MIME type and actual encoded format agree.

Additional controls such as width, height, fit, and newer formats should be added only after the compatibility release, using the same typed configuration and path-override rules.

## 7. Testing and acceptance criteria

### URL protocol tests

- Legacy root request with `url`, `jpeg`, `bw`, and `l`.
- Path-only overrides combined with the extension's legacy query.
- Conflicting path and query values: path wins independently for each setting.
- Unspecified path values inherit from the legacy query.
- Missing values fall back to documented defaults.
- Encoded source URLs containing their own query string and reserved characters.
- Exactly-once decoding.
- Missing, empty, or duplicate `url`.
- Duplicate options, malformed encoding, unknown path keys, and invalid values.
- Query parameter order does not change precedence.

### Service and image tests

- Successful WebP and JPEG transformations.
- Grayscale enabled and disabled.
- Non-image and unsuitable-image bypass.
- Upstream errors, timeouts, redirect loops, oversized responses, and invalid image data.
- Authentication success and failure.
- SSRF attempts against private and local destinations, including redirect and DNS edge cases.
- Response headers and status codes.

### Release acceptance

The first Rust release is acceptable when:

1. Existing extension requests work without modification.
2. Path overrides work with the exact configured-base/request shape documented above.
3. Path settings beat conflicting legacy query settings.
4. Legacy-only behavior remains covered by automated tests.
5. Unsafe outbound destinations and redirects are blocked.
6. TLS verification, timeouts, and response-size limits are enabled.
7. Deployment and rollback instructions are documented.

## 8. Phased implementation roadmap

### Phase 0 — Contract and baseline

- Treat `docs/URL-PROTOCOL-PLAN.md` as the protocol decision record.
- Capture representative requests and responses from the current implementation.
- Confirm intentional defaults and compatibility headers.
- Add protocol examples to the README.

**Exit:** the URL contract and legacy behavior are testable and unambiguous.

### Phase 1 — Rust foundation

- Add the Rust project, build configuration, and reproducible dependency lockfile.
- Add configuration loading for port, authentication, and resource limits.
- Implement health/readiness behavior and structured error handling.
- Establish formatting, linting, and automated test commands.

**Exit:** the Rust service builds and runs with a minimal HTTP endpoint.

### Phase 2 — Protocol implementation

- Implement raw request-target parsing.
- Normalize path and legacy query parameters.
- Apply path > legacy query > default precedence.
- Add the complete protocol test matrix.

**Exit:** every URL acceptance case passes without making outbound requests.

### Phase 3 — Fetch and transform pipeline

- Implement safe outbound fetching and redirect validation.
- Implement image inspection, WebP/JPEG conversion, grayscale, and bypass behavior.
- Add response metadata and compatibility headers.
- Add image and network failure tests.

**Exit:** the Rust service produces compatible results for supported inputs.

### Phase 4 — Security and operational hardening

- Complete SSRF, DNS, TLS, timeout, and size-limit protections.
- Add structured logs and basic metrics without sensitive URL data.
- Document environment variables, deployment, and troubleshooting.
- Test resource use under concurrent requests.

**Exit:** security and operational acceptance criteria pass.

### Phase 5 — Compatibility rollout

- Deploy to a separate endpoint first.
- Test with the existing extension and representative real-world image sources.
- Compare output, status codes, headers, and failure behavior with the legacy service.
- Switch traffic gradually and keep a rollback path.
- Retire the Node.js implementation only after the compatibility window.

**Exit:** the Rust service is the production implementation and rollback is no longer needed.

### Phase 6 — Optional enhancements

After the compatibility release, consider width/height resizing, fit modes, AVIF or other formats, caching, and additional observability. Each enhancement must define validation, defaults, compatibility impact, and tests before implementation.

## Non-goals for the first release

- Requiring a browser-extension update.
- Moving the source image URL into the path.
- Supporting multiple competing URL syntaxes.
- Adding a large set of new image options before the compatibility layer is stable.
- Preserving insecure legacy network behavior.

## Final decisions

- **Runtime:** Rust rewrite.
- **Canonical configuration:** path-based.
- **Compatibility input:** existing query parameters.
- **Source image URL:** remains in the `url` query parameter.
- **Precedence:** path override > legacy query > default, per setting.
- **First-release scope:** compatibility, safe fetching, WebP/JPEG transformation, and a tested migration.
