# curl 8.24.0 and its nineteen advisories: Softanza's engine already ships the fixed release

```json
{
  "id": "2026-12-15-curl-8-24-advisories",
  "date": "2026-12-15",
  "title": "curl 8.24.0 and its nineteen advisories: Softanza's engine already ships the fixed release",
  "kind": "security",
  "summary": "curl 8.24.0 was released on December 9, 2026, with nineteen security advisories published the same day: five rated medium and fourteen low, none high or critical, six of them memory-safety mistakes. They touch the OpenSSL, GnuTLS, wolfSSL and Schannel backends, OCSP stapling, uploads after a failed redirect, HTTP/2 proxies, cookies and SSH known hosts. The release also drops NTLM and removes curl's own implementations of some cryptography.",
  "stance": "defend",
  "relevance": "medium",
  "level": "info",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "If your program links libcurl, move to 8.24.0; Softanza's engine already carries it, so a program using Softanza's HTTP client needs nothing more.",
    "maintainer": "Softanza's engine builds curl with Schannel and nghttp2 for HTTP and HTTPS only, so four advisories applied to it, and the vendored copy moved to 8.24.0 on 2026-12-10."
  },
  "areas": ["stzlib", "security"],
  "domains": ["security", "web"],
  "concerns": ["trust", "correctness"],
  "actions": [],
  "status": "done",
  "confidence": "read",
  "sources": [
    {"title": "curl security vulnerabilities table", "url": "https://curl.se/docs/security.html", "by": "curl project", "read": "2026-12-15"},
    {"title": "curl changelog, fixed in 8.24.0", "url": "https://curl.se/changes.html", "by": "curl project", "read": "2026-12-15"}
  ],
  "review_by": "2027-03-15",
  "tags": ["curl", "tls", "schannel", "http2", "vendored"]
}
```

## What happened

curl 8.24.0 came out on December 9, 2026. Its nineteen advisories, numbered 240 to 258 in curl's own table, are all
rated medium or low. The five medium ones are two use-after-free errors (in the OpenSSL provider code and in uploads
after a failed redirect), two OCSP stapling checks that accepted a bad answer (OpenSSL with SecTrust, and GnuTLS), and a
wolfSSL connection made without a certificate. The release also removes NTLM support and the common-name fallback for
OpenSSL.

## Why it matters to Softanza

Softanza's engine carries its own copy of curl. Read on stzlib's main on 2026-12-15, the build turns on Schannel for
TLS and nghttp2 for HTTP/2, and turns off every protocol except HTTP and HTTPS. So four of the nineteen reached it:
three in the Schannel backend, one a use-after-free, and one about an HTTP/2 proxy. The OpenSSL, GnuTLS, wolfSSL, SCP and
SSH advisories did not. The vendored copy moved to 8.24.0 on 2026-12-10, after last week's survey named this release
for this week, so the fix is already in place.

## What we do

- Nothing more: the engine ships 8.24.0. The entry records which advisories applied and why.
- Look again by 2027-03-15, or at the next curl release.

## Sources

- curl project, [security vulnerabilities table](https://curl.se/docs/security.html), advisories of 2026-12-09.
- curl project, [changelog](https://curl.se/changes.html), "Fixed in 8.24.0 - December 9 2026".
