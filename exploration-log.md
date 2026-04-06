# Exploration Log — encode/httpx
**Repository:** https://github.com/encode/httpx
**Date:** Session 1 — Week 1 Assignment
**Total time:** ~4.5 hours

---

## [09:00] Setup & First Contact

```bash
git clone https://github.com/encode/httpx.git --depth=1
cd httpx
```

**Prompt used:**
> "Summarize this repository: tech stack, architecture, key modules, and entry points. Read the README and pyproject.toml first."

**Findings:**
- httpx is a dual-API HTTP client (sync + async) with identical interfaces
- Core insight: httpx = high-level logic (auth, cookies, redirects) + httpcore = actual I/O
- Entry point: `httpx/_api.py` for top-level calls, `httpx/_client.py` for the Client classes
- Dependencies: httpcore, anyio, certifi, idna — intentionally minimal

**Observation:** Claude correctly identified the httpcore dependency relationship without reading `_client.py` directly, suggesting this pattern is well-represented in training data.

---

## [09:15] Directory Exploration

**Prompt used:**
> "Read the file listing of httpx/ and explain what each module does based on its name and the imports at the top of each file."

**Findings per module:**
| Module | Lines | Purpose confirmed |
|--------|-------|-------------------|
| `_client.py` | 2019 | Core — Client + AsyncClient + BaseClient |
| `_models.py` | 1277 | Request, Response, Headers, Cookies value objects |
| `_auth.py` | 348 | Auth generator protocol — BasicAuth, DigestAuth |
| `_transports/default.py` | 406 | httpcore bridge |
| `_urls.py` | 641 | URL class + QueryParams |
| `_urlparse.py` | 527 | RFC 3986 low-level parser |
| `_content.py` | 240 | Request body encoding paths |
| `_decoders.py` | 393 | Response body decoders |
| `_exceptions.py` | 377 | Exception hierarchy |

**Surprise:** The `_main.py` (506 lines) is the CLI — `python -m httpx`. Not obvious from the module name.

---

## [09:30] Architecture Mapping

**Prompt used:**
> "Read httpx/_api.py lines 1-60, httpx/_client.py lines 125-220, httpx/_transports/base.py (full), and httpx/_transports/default.py lines 135-280. Generate a Mermaid flowchart showing system layers from user code to httpcore. Include all 5 transport classes and show inheritance."

**Result:** Architecture diagram saved to `docs/diagrams/architecture.md`

**Key insight discovered:** The transport layer is fully pluggable — `MockTransport`, `ASGITransport`, `WSGITransport` allow testing without a real server. This is a major design win.

---

## [09:50] Sequence Diagram Generation

**Prompt used:**
> "Read httpx/_client.py lines 879-1040 (the full send chain). Generate a Mermaid sequence diagram showing every method called in order for a GET request. Include the auth generator loop and redirect loop. Add a second diagram for DigestAuth two-request flow."

**Result:** Sequence diagram saved to `docs/diagrams/sequence.md`

**Interesting detail found:** `_send_handling_auth()` uses `auth_flow.send(response)` — the Python generator `send()` method, not `next()`. This is an elegant way to make auth schemes stateful without callbacks.

---

## [10:05] Request Trace — httpx.get("https://example.com")

**Prompt used:**
> "Trace the call httpx.get('https://example.com') from _api.py through to HTTPTransport.handle_request(). List every method call in order with exact file path and line number."

**Full trace:**

| Step | File | Line | Method |
|------|------|------|--------|
| 1 | `_api.py` | 174 | `get()` calls `request()` |
| 2 | `_api.py` | 39 | `request()` creates `Client()` and calls `.request()` |
| 3 | `_client.py` | 771 | `Client.request()` calls `build_request()` then `send()` |
| 4 | `_client.py` | 750 | `Client.build_request()` merges headers/cookies/params |
| 5 | `_client.py` | 879 | `Client.send()` — sets timeout, resolves auth |
| 6 | `_client.py` | 584 | `_set_timeout()` — writes Timeout dict to `request.extensions` |
| 7 | `_client.py` | 928 | `_send_handling_auth()` — starts auth generator |
| 8 | `_client.py` | 955 | `_send_handling_redirects()` — fires event hooks |
| 9 | `_client.py` | 1001 | `_send_single_request()` — selects transport |
| 10 | `_transports/default.py` | 230 | `HTTPTransport.handle_request()` |
| 11 | `_transports/default.py` | 251 | `self._pool.handle_request(req)` — enters httpcore |

**Files read:** 4 (`_api.py`, `_client.py`, `_transports/default.py`, `_transports/base.py`)
**Call depth:** 11 levels

---

## [10:20] Mental Model Experiments

See `docs/prompt-experiments.md` for full before/after pairs.

**Key moment:** Asked "does httpx have a CacheTransport?" — Claude invented a complete
`CacheTransport` class with fake documentation. Caught because I knew to look for it in
`__init__.py` exports. This was the clearest hallucination of the session.

---

## [10:35] Context Window Experiment

**Broad prompt (5+ files):**
> "How does cookie handling work across the full request lifecycle in httpx?"

**Result:** Correct conceptually — mentioned client-level and request-level cookies, extraction from responses. But imprecise: described merge order incorrectly, missed the `_merge_cookies` guard for `None` input.

**After `/clear` — Narrow prompt (1 function):**
> "Read httpx/_client.py lines 413-435. What does _merge_cookies() do exactly? What happens if cookies=None is passed?"

**Result:** Precise — correctly identified that `None` returns `None` (no merge), a dict gets wrapped in `Cookies()`, and the merge uses dict update semantics where request-level cookies override client-level cookies.

**Lesson:** Narrow scope = better accuracy. Context window dilution is real.

---

## [10:50] Bug Hunt

Found 3 real bugs and 1 hallucination. See `docs/bug-audit.md` for full analysis.

**Summary:**
- BUG-001: `DigestAuth` missing `auth-int` qop — real, TODO comment in `_auth.py:267`
- BUG-002: `dict` as `content=` silently mishandled — real, documented in `_content.py:120`
- BUG-003: ASGI bare `except Exception` silently swallows errors — real, `_transports/asgi.py:171`
- HALLUCINATED: Thread safety race condition in `_cookies` — false, pattern-matched from training data

---

## [11:15] Documentation Phase

Generated:
- `CLAUDE.md` — project context file with non-obvious conventions
- All 3 Mermaid diagrams
- Interactive D3.js module map (`docs/visualization/module-map.html`)
- This exploration log
- `docs/bug-audit.md`
- `docs/prompt-experiments.md`
- `REPORT.md`
