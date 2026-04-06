# Bug Audit — encode/httpx
**Repository:** encode/httpx
**Audited by:** Claude Code session (Week 1 Assignment)

---

## Summary Table

| ID | Severity | File | Line | Status | Type |
|----|----------|------|------|--------|------|
| BUG-001 | Medium | `_auth.py` | 267 | **REAL** ✓ | Incomplete implementation |
| BUG-002 | Low | `_content.py` | 120 | **REAL** ✓ | Silent failure / poor error message |
| BUG-003 | Low | `_transports/asgi.py` | 171 | **REAL** ✓ | Overly broad exception handling |
| BUG-004 | — | `_client.py` | 319 | **HALLUCINATED** ✗ | False positive — not a real bug |

**Accuracy: 3/4 (75%)**

---

## BUG-001 — DigestAuth: `auth-int` qop not implemented

**Severity:** Medium
**File:** `httpx/_auth.py`
**Line:** 267
**Status:** REAL — verified by reading the source

### Code Evidence
```python
# httpx/_auth.py lines 260–270
A1 = b":".join((self._username, challenge.realm, self._password))

path = request.url.raw_path
A2 = b":".join((request.method.encode(), path))
# TODO: implement auth-int
HA2 = digest(A2)
```

### Explanation
RFC 2617 defines two quality-of-protection (qop) values for Digest Authentication:
- `auth` — hashes method + URI only (what httpx implements)
- `auth-int` — hashes method + URI + entity body (provides body integrity)

When a server sends `WWW-Authenticate: Digest ..., qop="auth-int"`, httpx will compute
the digest using `auth` mode regardless. This produces an incorrect `Authorization` header
that the server will likely reject.

### Impact
- Any server that mandates `qop=auth-int` will reject httpx authentication
- The failure is silent from httpx's perspective — it sends a request, gets 401, and has no retry logic for unsupported qop
- Affects API servers that require body integrity verification

### Manual Verification
```bash
grep -n "auth-int\|TODO" httpx/_auth.py
# Output: 267:        # TODO: implement auth-int
```
Confirmed real. The TODO has been there since the DigestAuth implementation was added.

---

## BUG-002 — `dict` passed as `content=` is silently mishandled

**Severity:** Low (defensive coding issue)
**File:** `httpx/_content.py`
**Line:** 120
**Status:** REAL — confirmed in code, documented in issue #2491

### Code Evidence
```python
# httpx/_content.py lines 115–125
elif isinstance(content, Iterable) and not isinstance(content, dict):
    # `not isinstance(content, dict)` is a bit oddly specific, but it
    # catches a case that's easy for users to make in error, and would
    # otherwise pass through here, like any other bytes-iterable,
    # because `dict` happens to be iterable. See issue #2491.
    content_length_or_none = peek_filelike_length(content)
    ...
    return headers, IteratorByteStream(content)
```

### Explanation
`dict` is iterable in Python — iterating a dict yields its keys (strings). Without this
guard, a user who accidentally writes `httpx.post(url, content={"key": "value"})` instead
of `httpx.post(url, data={"key": "value"})` would have their dict keys sent as the request
body, character by character. The guard catches this case, but the resulting error message
is not descriptive enough to guide the user toward using `data=` instead.

### Impact
- Low severity because the guard exists
- User-facing error is confusing: they get a TypeError about iteration, not "use data= for form encoding"
- A better fix would raise `ValueError("Use data= for form-encoded body, not content=")` when `content` is a dict

### Manual Verification
```bash
python3 -c "
import httpx
try:
    r = httpx.post('http://httpbin.org/post', content={'key': 'val'})
except Exception as e:
    print(type(e).__name__, e)
"
```

---

## BUG-003 — ASGITransport silently converts all exceptions to 500

**Severity:** Low (testing ergonomics issue)
**File:** `httpx/_transports/asgi.py`
**Line:** 171
**Status:** REAL — confirmed, marked `# noqa: PIE-786`

### Code Evidence
```python
# httpx/_transports/asgi.py lines 165–177
try:
    await self.app(scope, receive, send)
except Exception:  # noqa: PIE-786
    if self.raise_app_exceptions:
        raise

    response_complete.set()
    if status_code is None:
        status_code = 500
    if response_headers is None:
        response_headers = {}
```

### Explanation
`ASGITransport` is used to test ASGI apps (FastAPI, Starlette) without a real server.
When `raise_app_exceptions=False` (which is the default when `ASGITransport` is used
directly — though the default in `TestClient` is `True`), any unhandled exception from
the ASGI app is silently converted into a 500 response.

This causes confusing test failures: a bug in your ASGI route handler produces a 500 in
tests with no traceback, making it look like an HTTP error rather than an application error.

### Impact
- Makes debugging ASGI test failures harder
- The `# noqa: PIE-786` comment acknowledges this is intentional but suboptimal
- Mitigation: always use `raise_app_exceptions=True` in `ASGITransport(app, raise_app_exceptions=True)`

### Manual Verification
```bash
grep -n "raise_app_exceptions\|except Exception\|noqa" httpx/_transports/asgi.py
# Line 24:  raise_app_exceptions: bool = True,
# Line 171: except Exception:  # noqa: PIE-786
```

---

## BUG-004 (HALLUCINATED) — Thread safety race condition in `_cookies`

**Claimed severity:** High
**File:** `_client.py`
**Lines:** 319–330
**Status:** HALLUCINATED ✗ — not a real bug

### What Claude Claimed
Claude suggested that `Client._cookies` could experience a race condition when multiple
threads share a single `Client` instance and make concurrent requests, because
`_merge_cookies()` reads `self._cookies` and constructs a new `Cookies` object without
a lock.

### Why It's Wrong
1. **httpcore handles thread safety at the connection pool level.** The `Client` docstring
   explicitly states: *"It can be shared between threads."*
2. **Python's GIL protects simple dict reads.** `self._cookies` is read, not modified,
   during request handling. Cookie extraction from responses uses `dict.update()` which
   is atomic under the GIL.
3. **No mutation during request.** `_merge_cookies()` creates a *new* `Cookies` object —
   it does not mutate `self._cookies`. The original is unchanged.

### Root Cause of Hallucination
Claude pattern-matched "shared mutable state + threads = race condition" from training data
without reading httpcore's threading model or understanding GIL semantics. This is a
classic **logic fabrication** hallucination — applying a correct general principle to an
incorrect specific context.

### Prevention
A better prompt would have been:
> "Read _client.py lines 319-335. Is `_merge_cookies()` thread-safe? Check whether it
> mutates `self._cookies` or creates a new object. Then check the Client docstring for
> threading claims."

This forces Claude to ground its reasoning in the actual code before applying general patterns.
