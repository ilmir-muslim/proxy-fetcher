# proxy-fetcher

Collects HTTP/HTTPS proxies from public sources and validates them concurrently, keeping only the
ones that actually work for your target site. Published on PyPI.

The point is not "does this proxy respond" but "does this proxy return the content I need". A proxy
can answer with 200 and still serve a block page, a captcha or an empty shell, so validation can be
aimed at a specific URL and judged by a custom predicate over the response and its body.

## Install

```bash
pip install proxy-fetcher
```

Requires Python 3.11+.

## Quick start

```python
from proxy_fetcher import get_proxies

proxies = get_proxies()          # list of "ip:port" strings
print(f"Found {len(proxies)} working proxies")
```

## Validating against a target site

```python
from proxy_fetcher import get_proxies

proxies = get_proxies(
    custom_url="https://example.com/rates",
    custom_validator=lambda response, content: response.status == 200 and "USD" in content,
    user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64)",
    MIN_WORKING_PROXIES=5,
    CONCURRENT_CHECKS=250,
)
```

`custom_validator` receives the `aiohttp` response object and the decoded body, and returns a bool.
Without it, a proxy is accepted on HTTP 200 alone.

## Using the class

```python
from proxy_fetcher import ProxyFetcher

fetcher = ProxyFetcher(
    MIN_WORKING_PROXIES=10,
    CUSTOM_TEST_URL="https://example.com/rates",
    CUSTOM_VALIDATOR=None,
    CONCURRENT_CHECKS=250,
    USER_AGENT="Mozilla/5.0",
)

if fetcher.fetch_proxies():
    for proxy in fetcher.working_proxies:
        print(proxy)
```

`fetch_proxies()` returns whether the requested number of working proxies was reached;
`working_proxies` holds the accepted addresses in `ip:port` form.

## How it works

1. **Collect.** Addresses are pulled from three public sources — the Geonode proxy-list API, the
   ProxyScrape API and free-proxy.cz — and de-duplicated.
2. **Validate.** Candidates are checked with `aiohttp` in batches, with a connector limit derived
   from `CONCURRENT_CHECKS` and a per-request timeout. Progress is shown with `tqdm`.
3. **Judge.** With a custom URL and validator, a proxy passes only if the validator accepts the
   response; otherwise HTTP 200 is enough.
4. **Retry.** If not enough proxies passed, another round of collection and validation runs, up to
   the attempt limit, stopping as soon as `MIN_WORKING_PROXIES` is reached.

The public API is synchronous; the asynchronous machinery lives inside, so callers do not need an
event loop.

## Configuration

Passed as keyword arguments to `get_proxies()` or `ProxyFetcher()`:

| Key | Meaning |
| --- | --- |
| `MIN_WORKING_PROXIES` | how many working proxies to collect before stopping |
| `CONCURRENT_CHECKS` | parallelism of the validation stage |
| `CUSTOM_TEST_URL` | URL to validate against instead of the built-in test URLs |
| `CUSTOM_VALIDATOR` | predicate `(response, content) -> bool` deciding acceptance |
| `USER_AGENT` | User-Agent header used during validation |

Remaining options fall back to `DEFAULT_SETTINGS` in `proxy_fetcher/core.py`.

## API

- `get_proxies(custom_url=None, custom_validator=None, user_agent=None, **kwargs) -> list[str]` —
  convenience wrapper; returns an empty list if the target count was not reached.
- `ProxyFetcher(**settings)` — configurable collector.
  - `fetch_proxies() -> bool`
  - `working_proxies: list[str]`
  - `get_proxies() -> list[str]` — collect candidate addresses from the sources (no validation)

## Limitations

- Free public proxies are short-lived and unreliable; expect a low pass rate and re-run collection
  rather than caching results for long.
- Sources are third-party services: their availability, format and rate limits are outside this
  package's control, and a source failing is logged and skipped.
- Proxy addresses are used through the `http://` scheme, and TLS certificate verification is
  disabled during validation — this is a reachability probe, not a security check.
- The result is a snapshot list, not a rotating pool with health tracking; rotation belongs in the
  calling code.

## Dependencies

`aiohttp` (validation), `requests` (source fetching), `tqdm` (progress).

## Development

```bash
git clone https://github.com/ilmir-muslim/proxy-fetcher.git
cd proxy-fetcher
pip install -r requirements.txt
```

`build_and_publish.sh` is the helper used to build and upload a release to PyPI.
Extended usage notes live in [docs/advanced.md](docs/advanced.md).
