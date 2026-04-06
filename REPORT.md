# REPORT.md — The Codebase Detective
**Repository:** encode/httpx (Python)
**Assignment:** Week 1 — Claude Code: AI-Augmented Software Engineering

---

## Thinking Questions

### Q1. Claude "understanding" vs "pattern matching" — how did it show up?

Claude does not build an execution model or trace data flow the way a human reading code does.
It pattern-matches structures it has seen in training data. In httpx, this showed up in two
opposite ways. When I asked about the auth system, Claude immediately described a generator-
based protocol — this was correct, but because generator-based auth is a well-known pattern
(Django REST framework, requests-oauthlib all use similar things), Claude may have recognised
the pattern from training rather than truly reading the flow. The distinction became visible
when I asked about DigestAuth specifically: Claude initially said it "fully implements RFC 2617"
— which is incorrect because auth-int is unimplemented. That mistake came from pattern-matching
"DigestAuth + RFC 2617 = complete implementation" rather than reading the TODO comment at
line 267. True code understanding would have caught the TODO. Pattern matching produces
confident-but-wrong answers at exactly the places where the real code diverges from the
textbook implementation.

---

### Q2. Context window filling — what changed and how did you manage it?

When asking broad questions covering 5+ files (e.g. "how does cookie handling work end-to-end"),
Claude's responses became increasingly abstract and less specific. It described concepts rather
than citing line numbers, and the merge-order answer was imprecise — it described client cookies
taking precedence over request cookies, when the actual code does the reverse (request-level
cookies override via dict update). After `/clear`, asking the same question scoped to a single
function (`_merge_cookies` at `_client.py:413`) produced a precise answer with correct behaviour
and correct line references. The strategy that worked best was: explore one module per session,
use `/clear` between modules, and open each session by loading `CLAUDE.md` to re-establish
project context. The degradation is gradual — Claude doesn't suddenly fail, it just becomes
less precise, which is more dangerous than a hard failure because it's harder to detect.

---

### Q3. Specific hallucination — what caused it and how to prevent it?

The clearest hallucination: when asked "are there any thread safety issues in the Client class?",
Claude described a race condition in `_cookies` updates during concurrent requests, suggesting
a threading lock was needed. This is false — `Client` is explicitly documented as thread-safe,
httpcore's pool handles concurrency, and `_merge_cookies()` creates a new object rather than
mutating `self._cookies`. The hallucination type was **logic fabrication**: Claude correctly
knows "shared mutable state + threads = potential race condition" as a general principle, and
applied it without verifying whether the specific code actually has the problematic mutation
pattern. Prevention: the prompt should have been "Read `_client.py` lines 319-335. Does
`_merge_cookies()` mutate `self._cookies` or create a new object? Then read the Client class
docstring for its thread safety claims." Forcing Claude to read before reasoning would have
blocked the pattern-matching shortcut. The hallucination taxonomy term is logic fabrication —
a correct principle applied to an incorrect context.

---

### Q4. Vague vs structured prompts — what made the difference?

Comparing "Fix the bug in the auth module" (vague) against the structured DigestAuth auth-int
prompt: the structured version had four elements the vague one lacked. First, a file path and
line number anchored Claude to the actual code rather than letting it use training patterns.
Second, RFC 2617 context told Claude exactly what behaviour was expected — not "make it better"
but "implement this specific RFC requirement." Third, an explicit constraint ("do not change
the generator interface") prevented Claude from rewriting the surrounding code to match its
training aesthetic. Fourth, a scoped output format ("output only the modified method") stopped
hallucinated additions like the invented `TokenAuth` class. The single most impactful element
across all three experiments was the file:line anchor. Without it, Claude draws from training
data; with it, Claude reads the actual code. Every other element of prompt structure is secondary
to that first grounding step.

---

### Q5. Bug accuracy — real vs hallucinated?

3 of 4 bugs were real (75% accuracy). The 3 real bugs shared a common property: each had a
code anchor — a `# TODO` comment, a `# noqa`, or an explicit comment referencing an issue
number. Claude found them because it found the anchor text, not because it reasoned about
the logic. The hallucinated bug (thread safety) had no anchor — Claude invented it from a
general principle. This suggests a specific strategy for AI code review: treat Claude as a
very fast grep for code smells with explicit textual signals (TODO, FIXME, noqa, issue
references, comments explaining non-obvious choices), and be skeptical of any finding that
comes with only reasoning and no textual evidence in the code. The 75% number would likely
improve significantly if every search was paired with "show me the exact lines that indicate
this problem" as a verification step.

---

### Q6. CLAUDE.md — contents and effect?

The CLAUDE.md I created contained: project overview with one-line summary, tech stack with
dependency roles, key entry point table, complete directory map with line counts, and three
non-obvious conventions (UseClientDefault sentinel, auth generator protocol, transport
pluggability). Loading it changed session startup noticeably — Claude stopped suggesting
non-existent methods, correctly used module paths with line numbers in answers, and most
importantly, understood the `UseClientDefault` vs `None` distinction on the first mention
rather than confusing them. The highest-value content was the conventions section, not the
overview. `/init` produced a reasonable draft but missed all three conventions — it described
what the code does but not the patterns that are easy to misread. I would use `/init` again
as a starting point but always edit the output to add the non-obvious patterns. The startup
cost (loading and reading CLAUDE.md at session start) is worth it for any session longer
than 30 minutes — it pays back in reduced hallucinations and more precise answers.

---

### Q7. Three onboarding prompts for a new team member

**Prompt 1 — Mental model:**
> "Read httpx/_client.py lines 1-130 and httpx/_transports/base.py (full file, 86 lines).
> Explain: (1) the relationship between Client, AsyncClient, and BaseClient, (2) what
> UseClientDefault is and why it's different from None, (3) what the transport abstraction
> provides."

This establishes the architectural mental model before touching any request logic. Without it,
everything else is pattern-matched from generic HTTP library knowledge.

**Prompt 2 — Execution trace:**
> "Trace httpx.get('https://example.com') from _api.py through to HTTPTransport.handle_request().
> List every method called in order with file path and line number."

This builds the execution model concretely. After running this, the new engineer has a map
they can reference for any question about request flow.

**Prompt 3 — The clever bit:**
> "Read httpx/_auth.py lines 1-120. Explain: (1) why auth_flow() uses yield instead of a
> function that returns a request, (2) how _send_handling_auth() in _client.py drives the
> generator using .send(), (3) what happens in DigestAuth that requires two HTTP round-trips."

The auth generator protocol is httpx's most elegant design and the least intuitive to a new
reader. Understanding it unlocks both the auth system and the general design philosophy
(stateful flows expressed as generators).

---

## Tactical Questions

### Q8. Top 5 tools used

1. **Read** — most used, most valuable. Every reliable answer started with Read. The single
   biggest reliability improvement in any prompt is adding an explicit `Read X:lines Y-Z first`
   instruction. Without grounding in file content, Claude defaults to training data.

2. **Grep** — essential for finding method definitions across 8000+ lines. `grep -n "def send"
   _client.py` finds the exact line before reading, keeping context usage efficient.

3. **Bash** — `wc -l httpx/*.py` gave module size overview in one call. `sed -n '879,1040p'`
   extracted specific line ranges without loading full files.

4. **Glob** — fast directory tree at session start. `httpx/**/*.py` gave the full file list
   that anchored the architecture discussion.

5. **LSP (go-to-definition)** — traced `BaseTransport` from `_client.py` to its implementations
   across `_transports/*.py` without grepping. Invaluable for inheritance chains.

Read was most valuable by a significant margin because it's the grounding mechanism. Everything
else serves read — Glob and Grep find the right files, Bash extracts line ranges, LSP traces
dependencies. But Read is what converts "Claude's training data about httpx" into "Claude's
knowledge of this specific version of httpx."

---

### Q9. Best architecture diagram prompt

```
Read these files in this exact order:
1. httpx/_api.py — lines 1-40 only (imports + __all__)
2. httpx/_client.py — lines 125-220 (ClientState enum + BaseClient.__init__)
3. httpx/_transports/base.py — full file (86 lines)
4. httpx/_transports/default.py — lines 135-230 (HTTPTransport class + __init__)

After reading all four, generate a Mermaid flowchart showing:
- System layers from user code to httpcore
- All 5 transport classes (default, asgi, wsgi, mock, base)
- Which classes inherit from which (use inheritance arrows)
- Which direction data flows (use data flow arrows, different style)
- BaseClient as a shared parent of Client and AsyncClient
Use subgraphs for "BaseClient shared logic" and "Data Models"
```

**Why it worked:**
Pre-specifying the read order meant Claude read the minimum necessary to understand the
architecture, in the order that builds understanding correctly (public → core → transport
interface → transport implementation). The explicit instruction to show both inheritance
AND data flow arrows, with different styles, forced two separate relationship types in one
diagram. The subgraph instruction produced the grouping that made the diagram immediately
readable. Most importantly, the line range constraints kept context usage low enough that
Claude could hold all four files in working context simultaneously.

---

### Q10. Before/after prompt pair

**Before (vague):**
```
How does httpx handle authentication?
```

**Before output:** Generic summary — "BasicAuth encodes credentials in base64, DigestAuth
implements the challenge-response protocol, you can pass auth= to any request method." Mentioned
a non-existent `TokenAuth` class. Did not mention the generator protocol at all. Described
auth as "request-response" rather than as a stateful generator loop.

**After (structured):**
```
Read httpx/_auth.py lines 1-120. Focus on the Auth base class and auth_flow() method.

Explain these three things specifically:
1. Why does auth_flow() use yield (a generator) instead of just returning a modified request?
2. In httpx/_client.py, how does _send_handling_auth() drive the auth generator — specifically,
   what does auth_flow.send(response) do compared to next(auth_flow)?
3. When DigestAuth makes two requests (first gets 401, then retries with credentials), which
   part of the generator controls this? Which lines in _auth.py correspond to the first yield
   and the second yield?
```

**After output:** Precise explanation of generator protocol — first `next()` gets the initial
request, `send(response)` passes the 401 back into the generator which then computes digest
credentials and yields the authenticated request, `StopIteration` signals completion. Correctly
cited the DigestAuth class structure and explained that the 401 response triggers the challenge
parsing between the two yields. Zero hallucinations, all claims tied to specific line numbers.

**What changed:** Three things. First, the file:line anchor forced reading before responding.
Second, three explicit sub-questions prevented a generic high-level summary — each sub-question
required a specific mechanism, not a concept. Third, asking about `send()` vs `next()` forced
engagement with the actual generator driving code rather than the auth class in isolation.

---

### Q11. Deepest call chain traced

```
httpx.get()              _api.py:174
  → request()            _api.py:39
    → Client.request()   _client.py:771
      → build_request()  _client.py:750
      → Client.send()    _client.py:879
        → _set_timeout() _client.py:584
        → _send_handling_auth()       _client.py:928
          → auth.sync_auth_flow()     _auth.py:82
          → _send_handling_redirects() _client.py:955
            → _send_single_request()  _client.py:1001
              → _transport_for_url()  _client.py:~680
              → HTTPTransport.handle_request() _transports/default.py:230
                → httpcore pool.handle_request()  [external]
```

**Depth:** 12 levels, across 4 files (`_api.py`, `_client.py`, `_transports/default.py`,
`_auth.py`) plus one external package (`httpcore`).

Claude needed to read all 4 files to produce the complete trace with accurate line numbers.
When given only `_client.py`, it correctly traced everything within that file but approximated
the transport layer details (said "httpcore is called" without the specific method path).
The cross-module boundary between `_client.py` and `_transports/default.py` was where
accuracy dropped most sharply without an explicit read instruction.

---

### Q12. Correct but not useful vs wrong but instructive

**Correct but not useful:**
When asked "what does `_content.py` do?", Claude accurately listed all 5 request body
encoding paths: bytes/str, JSON, form data (`data=` dict), multipart files, and async iterables.
Technically correct. Completely useless — I needed to know the difference between passing
`content={"key": "val"}` vs `data={"key": "val"}`, and that requires reading the specific
guard at line 120, not a module summary. A correct, complete, high-level answer can be the
worst answer when the question actually requires a specific detail. The lesson: when Claude
answers with a complete list, push back with "specifically for case X."

**Wrong but instructive:**
Claude claimed `response.text` uses "the charset from the Content-Type header." This is wrong
— the fallback chain is: Content-Type charset → chardet autodetection → `client.default_encoding`
(default: utf-8). The error was instructive because it revealed a real complexity I then
verified in `_models.py` lines 600-650. The encoding fallback chain is non-obvious and has
real implications: a response with no charset declaration will be autodetected by chardet,
which can produce different results than assuming utf-8. I would not have looked at this code
without the wrong answer pointing me there. Wrong answers that expose hidden complexity are
more valuable than correct-but-shallow answers, as long as you verify before trusting.
