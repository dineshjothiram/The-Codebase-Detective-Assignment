# Sequence Diagram — httpx Request Lifecycle

## httpx.get() — Full Request Trace

```mermaid
sequenceDiagram
    autonumber
    participant U as User Code
    participant A as _api.py
    participant C as Client
    participant BC as BaseClient
    participant Auth as Auth (generator)
    participant T as HTTPTransport
    participant HC as httpcore pool

    U->>A: httpx.get("https://example.com")
    A->>C: Client().request("GET", url, **kwargs)

    Note over C,BC: Build Phase
    C->>BC: build_request(method, url, headers, cookies, params...)
    BC->>BC: _merge_headers(headers)
    BC->>BC: _merge_cookies(cookies)
    BC->>BC: _merge_queryparams(params)
    BC-->>C: Request object

    Note over C: Send Phase
    C->>C: send(request, auth=..., follow_redirects=...)
    C->>C: _set_timeout(request) → writes to request.extensions
    C->>BC: _build_request_auth(request, auth)
    BC-->>C: Auth instance

    Note over C,Auth: Auth Loop (usually 1 iteration for Basic/Bearer)
    C->>Auth: auth.sync_auth_flow(request) → generator
    Auth-->>C: yield request (with auth headers injected)

    loop Redirect Loop
        C->>C: _send_handling_redirects(request)
        C->>C: fire event_hooks["request"]
        C->>C: _send_single_request(request)
        C->>C: _transport_for_url(request.url) → selects transport
        C->>T: transport.handle_request(request)
        T->>T: Build httpcore.Request from httpx.Request
        T->>HC: pool.handle_request(req)
        HC->>HC: TLS handshake / connection reuse
        HC-->>T: httpcore.Response
        T->>T: Wrap in httpx.Response + ResponseStream
        T-->>C: httpx.Response
        C->>C: fire event_hooks["response"]
        C->>C: cookies.extract_cookies(response)

        alt has redirect (3xx with Location header)
            C->>BC: _build_redirect_request(request, response)
            BC->>BC: _redirect_method() — POST→GET on 301/302/303
            BC->>BC: _redirect_url() — resolve relative Location
            BC->>BC: _redirect_headers() — strip Auth if cross-origin
            BC->>BC: _redirect_stream() — drop body if GET
            BC-->>C: new Request
            Note over C: loop continues with new request
        else no redirect
            C-->>C: return response
        end
    end

    C->>Auth: auth_flow.send(response)
    Auth-->>C: StopIteration (no second request needed)

    alt stream=False (default)
        C->>C: response.read() — drain stream into memory
    end

    C-->>U: Response(status=200, ...)
```

## DigestAuth — Two-Request Auth Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant DA as DigestAuth
    participant S as Server

    Note over C,DA: First attempt — no credentials
    C->>DA: sync_auth_flow(request)
    DA-->>C: yield request (no Authorization header)
    C->>S: GET /protected
    S-->>C: 401 + WWW-Authenticate: Digest realm=..., nonce=...
    C->>DA: auth_flow.send(response_401)

    Note over DA: Parse WWW-Authenticate header
    Note over DA: Compute HA1=hash(user:realm:pass)
    Note over DA: Compute HA2=hash(method:path)
    Note over DA: Compute response=hash(HA1:nonce:HA2)

    DA-->>C: yield request (with Authorization: Digest ...)
    C->>S: GET /protected + Authorization: Digest ...
    S-->>C: 200 OK
    C->>DA: auth_flow.send(response_200)
    DA-->>C: StopIteration
    C-->>C: return response_200
```
