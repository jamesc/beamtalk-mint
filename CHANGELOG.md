# Changelog

## Unreleased

- `MintH2Frame parse:maxFrame:` is now declared to answer `Tuple | #more` rather than `Tuple | Symbol`, `#more` being the only symbol it answers. A newer compiler (0.11.0 nightly) no longer warns when a caller reads the tuple after ruling `#more` out. No behaviour change.
- `MintH2Frame`, the HTTP/2 frame codec behind `MintHTTP2`, is now `internal`: the compiler refuses its name in another package (E0401). The next release therefore needs a new series, 0.3.0 (BT-7390).

## 0.2.4

Patch release. Requests on a kept-alive connection no longer wait about 44 ms, and HTTP/2 uploads over 16 KiB no longer stall.

- `MintHTTP2`: a server that sends `SETTINGS_ENABLE_PUSH` 1 is now refused with `PROTOCOL_ERROR`, and a window over 2^31 - 1 set by `SETTINGS` closes the connection with `FLOW_CONTROL_ERROR` rather than `PROTOCOL_ERROR` (RFC 9113 §6.5.2, §6.9.2).
- `MintHTTP2`: a request body over 16 KiB could stall until the request timed out (against Cowboy, 32,769 bytes was enough on a connection already in use). Only one `DATA` frame went out before the client waited for a `WINDOW_UPDATE`, which a server need not send while most of the window is unused. The body now goes as far as both flow-control windows allow, and a `SETTINGS` change that widens them resumes it.
- A request now reaches the socket in one write. `MintHTTP1` wrote each header line separately, and `MintHTTP2` wrote `HEADERS`, `DATA` and `END_STREAM` separately, so Nagle's algorithm and the peer's delayed acknowledgement could stall a request for about 44 ms (measured on Linux: every HTTP/1 request on a kept-alive connection, and some HTTP/2 requests with a body). Every release since 0.1.0 wrote this way.
  A request body over 16 KiB is still sent by `MintHTTP1` as a second write, without copying it.
- Mint's TCP and TLS sockets now have `nodelay` set, including a TLS socket handed to `connectTlsOn:`. HTTP/2 needs it for its own small control frames (`SETTINGS` acknowledgements, `WINDOW_UPDATE`s), which the next request waited behind, and HTTP/1 for a large body's second write.
- `request:` on both protocols now refuses a CR or LF in the method, target, host or a header line with `Result error:`. Before, `MintHTTP1` wrote them to the wire as given.
- **Removed:** `MintHTTP1 sendLine:`, which only `request:` used.

## 0.2.3

Patch release. Depends on hpack 0.1.2 instead of 0.1.1, so Mint can be used alongside Buccaneer 0.1.11 and other packages that have moved to hpack 0.1.2. No API or behaviour change.
