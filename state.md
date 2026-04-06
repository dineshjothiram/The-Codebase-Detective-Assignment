# State Diagrams — encode/httpx

## Client Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> UNOPENED : Client.__init__() completes

    UNOPENED --> OPENED : first .send() call
    OPENED --> OPENED : subsequent .send() calls
    OPENED --> CLOSED : .close() or __exit__()
    UNOPENED --> CLOSED : .close() before any request

    CLOSED --> [*]

    note right of UNOPENED
        ClientState.UNOPENED
        Config validated, no TCP connections yet.
        Cookies, headers, auth configured.
        Safe to modify client settings here.
    end note

    note right of OPENED
        ClientState.OPENED
        httpcore pool is active.
        Connections may be pooled/reused.
        Cookies accumulating across requests.
        Thread-safe for concurrent requests.
    end note

    note right of CLOSED
        ClientState.CLOSED
        All connections closed.
        Calling send() raises RuntimeError.
        Cannot be reopened — create new Client.
    end note
```

## Request Body Encoding State Machine

```mermaid
stateDiagram-v2
    [*] --> Inspect : encode_request(content, data, files, json)

    Inspect --> BytesBody : content is bytes or str
    Inspect --> JSONBody : json= provided
    Inspect --> FormBody : data= dict provided
    Inspect --> MultipartBody : files= provided
    Inspect --> IteratorBody : content is Iterable (not dict)
    Inspect --> AsyncIteratorBody : content is AsyncIterable
    Inspect --> EmptyBody : nothing provided

    BytesBody --> [*] : Content-Length set
    JSONBody --> [*] : Content-Type application/json
    FormBody --> [*] : Content-Type application/x-www-form-urlencoded
    MultipartBody --> [*] : Content-Type multipart/form-data; boundary=...
    IteratorBody --> [*] : Transfer-Encoding chunked
    AsyncIteratorBody --> [*] : Transfer-Encoding chunked
    EmptyBody --> [*] : No body headers

    note right of Inspect
        dict passed as content= is explicitly
        rejected here (issue #2491 guard)
        to prevent silent key-iteration bug.
    end note
```

## Response Decoding State Machine

```mermaid
stateDiagram-v2
    [*] --> RawStream : transport.handle_request() returns

    RawStream --> IdentityDecoder : no Content-Encoding
    RawStream --> GzipDecoder : Content-Encoding: gzip or x-gzip
    RawStream --> DeflateDecoder : Content-Encoding: deflate
    RawStream --> BrotliDecoder : Content-Encoding: br (if brotli installed)
    RawStream --> MultiDecoder : multiple encodings stacked

    IdentityDecoder --> TextDecode : response.text accessed
    GzipDecoder --> TextDecode
    DeflateDecoder --> TextDecode
    BrotliDecoder --> TextDecode
    MultiDecoder --> TextDecode

    TextDecode --> UseCharset : charset in Content-Type header
    TextDecode --> UseChardet : no charset, chardet available
    TextDecode --> UseDefault : fallback to client.default_encoding

    UseCharset --> [*] : decoded string
    UseChardet --> [*] : decoded string
    UseDefault --> [*] : decoded string (default: utf-8)
```
