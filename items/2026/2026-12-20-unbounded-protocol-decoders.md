# Four protocol decoders trusted a declared length: WebSocket, HTTP/1 chunks, HPACK integers and images

```json
{
  "id": "2026-12-20-unbounded-protocol-decoders",
  "date": "2026-12-20",
  "updated": "2026-12-29",
  "title": "Four protocol decoders trusted a declared length: WebSocket, HTTP/1 chunks, HPACK integers and images",
  "kind": "security",
  "summary": "Between 2026-12-15 and 2026-12-16 GitHub's reviewed advisory database added four high-severity flaws of one shape: a decoder that trusts a length the peer declares. http4s (Scala) buffered WebSocket fragments without a limit and accepted any frame length up to 2^31; the fix caps frames and messages at 64 MiB. Mint (Elixir) buffered an HTTP/1 chunk until its declared size arrived, so a server could announce a huge chunk and dribble bytes; the fix hands data on as it arrives. hpax (Elixir) decoded HPACK integers with no cap on value or length, costing quadratic time; the fix caps the value at 2^32-1. vLLM decoded an uploaded image before checking its declared pixel count; the fix checks it first, against about 179 million pixels by default.",
  "stance": "defend",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "Softanza's engine already bounds these inputs: a WebSocket frame and message at 16 MiB, after decompression too, and a server connection's unread bytes at 8 MiB. Each bound now gets a guard that sends a declared length far above it and expects a quick refusal.",
    "developer": "Never let a length the other side declares decide how much you allocate or how long you wait: check it against a limit of your own before you read the body."
  },
  "areas": ["stzlib.security"],
  "domains": ["security", "web"],
  "concerns": ["trust"],
  "actions": [
    { "area": "stzlib.security", "do": "add one guard per bound of the engine's network readers, each sending a declared length far above the bound with few real bytes behind it (a WebSocket frame header, a continuation run, a Content-Length, a compressed message that inflates past the limit) and expecting a refusal within a second and no growth of memory past the bound; and list each reader together with its bound, starting with image decoding of uploaded files", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-29" } }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    { "title": "GHSA-jrxx-w2m8-5hf5: http4s unbounded WebSocket message buffering", "url": "https://github.com/advisories/GHSA-jrxx-w2m8-5hf5", "by": "GitHub Advisory Database", "read": "2026-12-20" },
    { "title": "GHSA-c59h-fq4p-r36r: Mint HTTP/1 chunked decoder unbounded memory", "url": "https://github.com/advisories/GHSA-c59h-fq4p-r36r", "by": "GitHub Advisory Database", "read": "2026-12-20" },
    { "title": "GHSA-jj2p-32j7-whj2: hpax unbounded HPACK integer decoding", "url": "https://github.com/advisories/GHSA-jj2p-32j7-whj2", "by": "GitHub Advisory Database", "read": "2026-12-20" },
    { "title": "GHSA-v267-gpq6-pvhv: vLLM oversized images exhaust memory", "url": "https://github.com/advisories/GHSA-v267-gpq6-pvhv", "by": "GitHub Advisory Database", "read": "2026-12-20" }
  ],
  "review_by": "2027-03-20",
  "tags": ["websocket", "http", "hpack", "vllm", "denial-of-service", "limits"]
}
```

## What happened

Four advisories reached GitHub's reviewed database on December 15 and 16, 2026. Each is rated high, and each is the
same mistake in a different protocol: the decoder believes a length that the other side declares.

- **http4s** (a Scala HTTP library), WebSocket, CVSS 7.5. Continuation fragments were gathered into a buffer with no
  limit, and a frame could declare any payload length up to 2^31. A client that finished the handshake could fill the
  server's memory. Fixed in 0.23.35 and 1.0.0-M47: a frame and a whole message are each capped at 64 MiB by default,
  and the server builder takes another limit.
- **Mint** (an Elixir HTTP client), HTTP/1 chunked bodies, CVSS 8.7. The chunk size was parsed with no maximum, and
  the chunk's bytes were held back until all of them had arrived. A server could announce a chunk of two gigabytes and
  send it a byte at a time. Fixed in 1.9.1 by passing partial chunk data on as it arrives.
- **hpax** (Elixir's HPACK decoder for HTTP/2 headers), CVSS 8.7. An integer continued over any number of octets, and
  the growing big number cost quadratic time: a header block of about 400 KB took seconds. Fixed in 1.0.4: the value is
  capped at 2^32-1 and at most four continuation octets are read.
- **vLLM** (a model server), uploaded images, CVSS 8.2. An image was decoded in full before its declared size was
  checked, so a small file with huge dimensions could take the worker's memory. Fixed in 0.25.0: the declared width and
  height are checked first, against about 179 million pixels by default, and video frames get the same check.

The first three were published by their projects in July 2026 and entered the reviewed database this week; the vLLM
advisory was published on December 11.

## Why it matters to Softanza

Softanza's engine reads WebSocket frames, HTTP/1 requests and responses, and uploaded images. The desk read its code
on main before writing this entry:

- the WebSocket reader refuses a frame or a message above 16 MiB by default, before it allocates, and applies the
  same limit after decompression;
- the HTTP server caps a connection's unread bytes at 8 MiB, so a huge Content-Length cannot make it wait for ever
  with a growing buffer, and the length addition is checked for overflow;
- the engine speaks HTTP/1.1, so the hpax case, which is HTTP/2, falls outside it.

So the bounds exist. The next step proves each one by attack: a declared length far above the bound, few real bytes,
and a refusal that comes quickly.

## What we do

- Propose to the security desk one guard per bound, in the shape above, and a list of every reader with its bound,
  starting with image decoding.
- Look again by 2027-03-20.

## Sources

- GitHub Advisory Database, [GHSA-jrxx-w2m8-5hf5](https://github.com/advisories/GHSA-jrxx-w2m8-5hf5) (http4s),
  with its fix commit, read 2026-12-20.
- GitHub Advisory Database, [GHSA-c59h-fq4p-r36r](https://github.com/advisories/GHSA-c59h-fq4p-r36r) (Mint), with its
  fix commit, read 2026-12-20.
- GitHub Advisory Database, [GHSA-jj2p-32j7-whj2](https://github.com/advisories/GHSA-jj2p-32j7-whj2) (hpax), with its
  fix commit, read 2026-12-20.
- GitHub Advisory Database, [GHSA-v267-gpq6-pvhv](https://github.com/advisories/GHSA-v267-gpq6-pvhv) (vLLM), with its
  fix commit, read 2026-12-20.
