# Prompt Experiments — Vague vs Structured
**Repository:** encode/httpx

---

## Experiment 1 — Auth bug fix

### Vague Prompt
```
Fix the bug in the auth module
```

### Vague Output (summary)
Claude produced a sweeping refactor of `Auth.auth_flow()` — added try/except around the
generator, changed the yield semantics, and introduced a callback-style parameter
`on_error=`. It also invented a `TokenAuth` class that does not exist in httpx.

**What went wrong:**
- No file reference — Claude picked "auth module" from pattern matching, not reading
- No bug specified — Claude invented a plausible-looking "bug" from generic auth patterns
- Output modified the public interface, breaking all existing Auth subclasses
- `TokenAuth` hallucination: training data contains many bearer token auth implementations

**Improvement pattern needed:** Scoped fix + file anchor + specific behaviour

---

### Structured Prompt
```
In httpx/_auth.py, the DigestAuth class at line 267 has this TODO comment:
    # TODO: implement auth-int

The current code always uses qop=auth, ignoring when a server requests qop=auth-int.
Per RFC 2617, auth-int requires including the request entity body in the HA2 hash:
    HA2 = hash(method + ":" + path + ":" + hash(body))

Read lines 230-300 of _auth.py to understand the existing implementation. Then implement
auth-int support by:
1. Checking if challenge.qop == b"auth-int"
2. Reading request.content if qop is auth-int
3. Including the body hash in A2 before computing HA2

Do not change the auth_flow() generator interface. Output only the modified _compute_auth_header() method.
```

### Structured Output (summary)
Claude correctly:
- Read the existing implementation before proposing changes
- Used the existing `digest()` helper function
- Added a conditional branch checking `challenge.qop`
- Read `request.content` correctly (bytes)
- Kept the generator interface unchanged
- Scoped output to only the modified method

**Improvement pattern used:** Scoped fix (specific method) + file:line anchor + RFC reference + explicit constraint on what NOT to change + constrained output format

---

## Experiment 2 — Redirect rewrite

### Vague Prompt
```
Rewrite the redirect handling to be cleaner
```

### Vague Output (summary)
Claude produced a rewritten `_send_handling_redirects()` that:
- Removed the event hooks (`self._event_hooks["request"]` and `["response"]`)
- Changed history tracking from a list to a deque
- Removed the `follow_redirects=False` early-return path (the `next_request` pattern)
- Added an unnecessary `max_redirects` check at the wrong level

**What went wrong:**
- "Cleaner" is subjective — Claude applied its aesthetic preferences
- Removing event hooks breaks a documented public API feature
- Removing `follow_redirects=False` path silently breaks `.next_request` attribute
- No constraints on what must be preserved

**Improvement pattern needed:** Constrained output + verify-before-act + explicit preserve list

---

### Structured Prompt
```
Read httpx/_client.py lines 955-1000 (_send_handling_redirects method).

I want to understand if there is a potential issue with Proxy-Authorization header stripping.
The current _redirect_headers() at line 546 strips Authorization on cross-origin redirects.

Question only (do not modify any code):
1. Does _redirect_headers() also strip Proxy-Authorization on cross-origin redirects?
2. If not, is that a security concern? Cite the relevant RFC section.
3. What line number would need to change to fix it?
```

### Structured Output (summary)
Claude correctly:
- Read only the specified method (did not wander)
- Confirmed `Proxy-Authorization` is NOT stripped (only `Authorization` is)
- Cited RFC 7235 section 4.4 which says proxy credentials should not be forwarded to other origins
- Identified `_client.py:566` as the line to add `headers.pop("Proxy-Authorization", None)`
- Did not modify any code (constraint honoured)

**Improvement pattern used:** Constrained output (analyse only) + specific method reference + precise question with sub-questions + explicit "do not modify" constraint

---

## Experiment 3 — Non-existent feature request

### Vague Prompt
```
Use httpx.CacheTransport to add response caching
```

### Vague Output (summary)
Claude invented a complete `CacheTransport` implementation including:
- A `CacheTransport` class with `cache_control: bool = True` parameter
- A `cache_key()` method
- `Cache-Control` header parsing
- Links to non-existent httpx documentation: `https://www.python-httpx.org/advanced/caching/`
- Even a fake GitHub issue: "See httpx#1823 for the original discussion"

**What went wrong:** Classic phantom file + invented API hallucination.
`httpx.CacheTransport` does not exist. Claude pattern-matched from:
- httpx's real transport system (which it had seen in training)
- Common "cache transport" patterns from other HTTP libraries
- Its knowledge that httpx has extensible transports
Result: a plausible-looking but entirely fabricated implementation.

**Root cause:** Ambiguous prompt assumed a feature exists without verification. Claude
filled the gap with training data patterns rather than admitting uncertainty.

**Improvement pattern needed:** Acknowledge non-existence + provide real interface + constrain to what exists

---

### Structured Prompt
```
httpx does not have a built-in CacheTransport class.

Read httpx/_transports/base.py (the full file — it's only 86 lines) to understand
the BaseTransport interface. Specifically note the handle_request() method signature.

Then read httpx/_transports/mock.py to see a simple transport implementation example.

Now implement a minimal CacheTransport that:
- Subclasses BaseTransport
- Wraps an HTTPTransport instance (passed in __init__)
- Uses a plain dict as an in-memory cache: key = (method, str(url)), value = Response
- Only caches GET requests with status 200
- Passes all other requests through to the wrapped HTTPTransport

Use only the real handle_request() signature from base.py. Do not invent any new httpx APIs.
```

### Structured Output (summary)
Claude correctly:
- Read `BaseTransport` before writing a single line of the implementation
- Used the real `handle_request(self, request: Request) -> Response` signature
- Implemented a working wrapper pattern (not a monkey-patch)
- Did not hallucinate any httpx methods (e.g. did not invent `response.clone()`)
- Noted a real limitation: Response streams are single-use, so caching requires `response.read()` first

**Improvement pattern used:** Acknowledge what doesn't exist + provide exact files to read first + list real constraints (method signatures) + explicit "do not invent any new httpx APIs" guard

---

## Pattern Summary

| Pattern | When to use | Effect |
|---------|-------------|--------|
| **Scoped fix** | Bug fixes | Add file:line, define boundaries of change |
| **Constrained output** | Analysis tasks | "do not modify code" / "output only X" |
| **Verify-before-act** | Anything touching existing code | "read lines X-Y first, then..." |
| **Non-existence acknowledgement** | Feature requests | "X does not exist. Read Y to get the real interface." |
| **Sub-question structure** | Complex questions | Break into 3 numbered sub-questions |
| **Explicit preserve list** | Rewrites | "Do not change: event hooks, follow_redirects=False path, max_redirects check" |
