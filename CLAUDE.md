# CLAUDE.md — encode/httpx

## Project Overview
httpx is a next-generation async HTTP client for Python (3.9+). It provides both a
synchronous (`Client`) and asynchronous (`AsyncClient`) API with identical interfaces.
The core dependency `httpcore` handles the actual socket-level HTTP/1.1 and HTTP/2 logic —
httpx adds auth, cookies, redirects, event hooks, and the dual sync/async API on top.

## Tech Stack
- Python 3.9+ (fully type-annotated with py.typed marker)
- httpcore==1.* — connection pooling, actual I/O (HTTP/1.1 + HTTP/2)
- anyio — async backend abstraction (supports asyncio and trio)
- certifi — TLS certificate bundle
- idna — Unicode hostname encoding

## Key Entry Points
| File | Purpose |
|------|---------|
| `httpx/_api.py` | Top-level convenience functions: `httpx.get()`, `httpx.post()`, `httpx.request()` |
| `httpx/_client.py` | `Client` (sync) and `AsyncClient` (async) — all request orchestration lives here |
| `httpx/_transports/default.py` | `HTTPTransport` / `AsyncHTTPTransport` — bridges httpx to httpcore |

## Directory Map
| Path | Purpose | Lines |
|------|---------|-------|
| `httpx/_client.py` | Main Client/AsyncClient classes | 2019 |
| `httpx/_models.py` | Request, Response, Headers, Cookies | 1277 |
| `httpx/_auth.py` | BasicAuth, DigestAuth, FunctionAuth (generator protocol) | 348 |
| `httpx/_transports/` | Pluggable backends: default, ASGI, WSGI, mock | — |
| `httpx/_urls.py` | URL class and QueryParams | 641 |
| `httpx/_urlparse.py` | Low-level RFC 3986 URL parser | 527 |
| `httpx/_config.py` | Timeout, Limits, Proxy, SSL config objects | 248 |
| `httpx/_content.py` | Request body encoding (bytes, JSON, form, files) | 240 |
| `httpx/_decoders.py` | Response body decoders (gzip, brotli, deflate) | 393 |
| `httpx/_exceptions.py` | Full exception hierarchy mapped from httpcore | 377 |
| `httpx/_types.py` | Type aliases: AuthTypes, HeaderTypes, etc. | 114 |
| `tests/` | pytest suite — uses MockTransport and ASGITransport heavily | — |

## Critical Non-Obvious Conventions

### UseClientDefault sentinel
```python
USE_CLIENT_DEFAULT = UseClientDefault()
```
Used for parameters like `auth=` and `timeout=`. Distinct from `None`:
- `None` = explicitly disable (e.g. no timeout)
- `USE_CLIENT_DEFAULT` = use whatever the Client was configured with
Never confuse these when reading method signatures.

### Auth uses Python generator protocol
```python
def auth_flow(self, request):
    yield request          # client sends this request
    response = yield ...   # client sends response back into generator
```
The client drives the generator in `_send_handling_auth()` via `auth_flow.send(response)`.
This allows auth schemes (like Digest) to inspect a 401 response and make a second request.

### Transport is fully pluggable
`Client` accepts a `transport=` argument. Tests use `MockTransport` and `ASGITransport` —
no real HTTP server needed. The base interface is in `_transports/base.py`.

### Private module naming
All implementation modules are prefixed with `_` (e.g. `_client.py`).
Public surface is re-exported from `httpx/__init__.py`.

## Commands
```bash
# Install in dev mode
pip install -e ".[dev,http2,brotli]"

# Run tests
pytest tests/

# Run CLI
python -m httpx https://httpbin.org/get

# Type checking
mypy httpx/
```

## Common Gotchas
1. `response.text` encoding falls back to chardet → `default_encoding` if no charset in Content-Type
2. Redirects strip `Authorization` header cross-origin (not for HTTPS upgrades)
3. `dict` passed as `content=` is explicitly guarded against — use `data=` for form encoding
4. DigestAuth does not implement `auth-int` (body integrity) — only `auth` qop is supported
5. `Client` can be shared between threads safely; `AsyncClient` requires a single event loop
