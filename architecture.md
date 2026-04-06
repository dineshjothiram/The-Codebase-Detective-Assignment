# Architecture Diagram — encode/httpx

## System Layers Flowchart

```mermaid
graph TD
    A[User Code] --> B["httpx._api\nget() / post() / request()"]
    A --> C["httpx.Client\n(sync)"]
    A --> D["httpx.AsyncClient\n(async)"]

    B --> C

    subgraph BaseClient ["BaseClient (shared logic)"]
        E1["_build_request()\nmerge headers/cookies/params"]
        E2["_build_request_auth()\nresolve auth strategy"]
        E3["_merge_cookies()\nclient + request level"]
    end

    C --> BaseClient
    D --> BaseClient

    BaseClient --> F["_send_handling_auth()\nAuth generator loop"]
    F --> G["_send_handling_redirects()\nEvent hooks + redirect loop\nmax_redirects enforced"]
    G --> H["_send_single_request()\n_transport_for_url() selection"]

    H --> I["HTTPTransport\n(sync)"]
    H --> J["AsyncHTTPTransport\n(async)"]
    H --> K["WSGITransport\n(test WSGI apps)"]
    H --> L["ASGITransport\n(test ASGI apps)"]
    H --> M["MockTransport\n(unit tests)"]

    I --> N["httpcore\nConnectionPool\nHTTP/1.1 + HTTP/2\nTLS via ssl module"]
    J --> N

    subgraph Models ["Data Models (_models.py)"]
        O["Request\nmethod, url, headers\nstream, extensions"]
        P["Response\nstatus_code, headers\nstream, cookies"]
        Q["Headers / Cookies\nimmutable, case-insensitive"]
    end

    H --> O
    N --> P

    style BaseClient fill:#e8f5e9,stroke:#388e3c
    style Models fill:#e3f2fd,stroke:#1976d2
```

## Module Dependency Overview

```mermaid
graph LR
    api["_api.py"] --> client["_client.py"]
    client --> models["_models.py"]
    client --> auth["_auth.py"]
    client --> config["_config.py"]
    client --> exceptions["_exceptions.py"]
    client --> urls["_urls.py"]
    client --> transport_base["transports/base.py"]
    client --> transport_default["transports/default.py"]

    models --> content["_content.py"]
    models --> decoders["_decoders.py"]
    models --> urls

    urls --> urlparse["_urlparse.py"]
    transport_default --> transport_base
    transport_default --> httpcore(["httpcore (external)"])

    style httpcore fill:#ffccbc,stroke:#e64a19
```
