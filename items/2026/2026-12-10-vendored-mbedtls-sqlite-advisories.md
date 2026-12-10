# Two advisories on libraries Softanza's engine vendors: Mbed TLS 3.6.7 and SQLite 3.53.4

```json
{
  "id": "2026-12-10-vendored-mbedtls-sqlite-advisories",
  "date": "2026-12-10",
  "title": "Two advisories on libraries Softanza's engine vendors: Mbed TLS 3.6.7 and SQLite 3.53.4",
  "kind": "security",
  "summary": "Two advisories published in the week of November 30 touch libraries that Softanza's engine carries in its own source. Mbed TLS's mbedtls_x509_dn_gets() can leave its output without the closing null byte when a certificate's name is empty (CVE-2026-115489, rated high); every version to 3.6.7 is affected and 3.6.8 fixes it. A program that copies the output as a C string can read past it or overflow a buffer; the engine calls the function directly, copies exactly the length it returns and never relies on the null byte, which is the advisory's own workaround. SQLite before 3.54.0 lets an INSERT ... SELECT copy skip the authorizer (CVE-2026-145577, rated low); the engine vendors 3.53.4 and sets no authorizer. curl 8.24.0, released on 2026-12-09 with 19 advisories, follows next week.",
  "stance": "defend",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "Neither flaw is reachable through the engine's code as written: its certificate reader copies by length, and it uses no SQLite authorizer. Both vendored copies still sit in the affected ranges, and moving them, Mbed TLS to 3.6.8 and SQLite to 3.55.0, closes the classes for any future caller."
  },
  "areas": ["softanza"],
  "domains": ["security", "code"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "move the vendored Mbed TLS from 3.6.7 to 3.6.8 and SQLite from 3.53.4 to 3.55.0, updating DIGESTS and the SBOM and rebuilding the TLS and data guards; and review curl 8.24.0's 19 advisories against the engine's build next week, with the move of curl already proposed", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "GHSA-g6pf-mx3q-wgrr: non-null-terminated output from mbedtls_x509_dn_gets()", "url": "https://github.com/advisories/GHSA-g6pf-mx3q-wgrr", "by": "GitHub Advisory Database", "read": "2026-12-10"},
    {"title": "Mbed TLS security advisory 2026-11, mbedtls_x509_dn_gets empty sequence", "url": "https://mbed-tls.readthedocs.io/en/latest/security-advisories/mbedtls-security-advisory-2026-11-mbedtls_x509_dn_gets-empty-sequence", "by": "Mbed TLS", "read": "2026-12-10"},
    {"title": "GHSA-jfc7-5qvg-3489: SQLite authorizer bypass in xferOptimization()", "url": "https://github.com/advisories/GHSA-jfc7-5qvg-3489", "by": "GitHub Advisory Database", "read": "2026-12-10"}
  ],
  "review_by": "2027-01-15",
  "tags": ["mbedtls", "sqlite", "vendored-libraries", "cve", "supply-chain"]
}
```

## What happened

| library | advisory | versions | Softanza's engine |
|---|---|---|---|
| Mbed TLS | CVE-2026-115489, rated high: `mbedtls_x509_dn_gets()` can leave its output without the closing null byte when a certificate's name is empty | every version to 3.6.7; fixed in 3.6.8, 4.1.2 and 4.3.0 (released 2026-11-16; on GitHub's database 2026-12-03) | vendors 3.6.7 and calls the function directly |
| SQLite | CVE-2026-145577, rated low: an `INSERT ... SELECT` copy can skip the authorizer, the callback an application uses to deny access to tables | before 3.54.0; 3.53.7 released 2026-12-04, 3.55.0 on 2026-12-07 | vendors 3.53.4 and sets no authorizer |

**Why the engine's code is not exposed.** The advisory's danger is a program that treats the output as a C string,
copying it until the null byte. The engine's certificate reader copies exactly the length the function returns,
`subj[0..su]`, and never reads a null byte: the workaround the advisory itself recommends. The SQLite flaw only matters
to a program that relies on an authorizer to contain untrusted SQL, and the engine sets none.

curl 8.24.0 came out on 2026-12-09 with 19 advisories; the engine vendors 8.22.0, and its move was proposed on
2026-12-02. It is read in next week's survey.

## Why it matters to Softanza

The engine carries its C libraries in its own source, so their advisories are Softanza's to follow. Here the code as
written is safe, which was checked line by line; the vendored copies are still inside the affected ranges, and moving
them closes the class for any caller added later.

## What we do

- Send to Softanza's security desk: move Mbed TLS to 3.6.8 and SQLite to 3.55.0, and review curl 8.24.0 next week.
- Look again by 2027-01-15.

## Sources

- GitHub Advisory Database, [GHSA-g6pf-mx3q-wgrr](https://github.com/advisories/GHSA-g6pf-mx3q-wgrr) and
  [GHSA-jfc7-5qvg-3489](https://github.com/advisories/GHSA-jfc7-5qvg-3489).
- Mbed TLS, [security advisory 2026-11](https://mbed-tls.readthedocs.io/en/latest/security-advisories/mbedtls-security-advisory-2026-11-mbedtls_x509_dn_gets-empty-sequence).
- Softanza's engine source, `engine/src/x509.zig` and `engine/vendor/DIGESTS`, read on 2026-12-10.
