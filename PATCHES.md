# Fixes on top of naxsi 1.8

Branch `release-1.8-patched`, tags `1.8-pN`. Base: upstream tag `1.8`, one commit per fix. It exists until
[wargio/naxsi](https://github.com/wargio/naxsi) ships these fixes; once a release does, use upstream again.

## Fixes in 1.8-p1

| # | Fix | Who is affected |
| --- | --- | --- |
| 1 | Connection leak on blocked requests ([PR #257](https://github.com/wargio/naxsi/pull/257)) | `DeniedUrl` response not sent in a single write |
| 2 | multipart parts with extra headers blocked by rule 13 ([#178](https://github.com/wargio/naxsi/issues/178)) | False positive |
| 3 | JSON log: long lines partly written in text format | `naxsi_json_log` |
| 4 | libinjection did not compile on FreeBSD (`MSIZE` macro) | FreeBSD |

libinjection (commit `40946c5`, the one upstream uses) is included instead of being a submodule, because GitHub source
archives leave submodules out.

## How the fixes were made

- **AI**: fixes and tests written by Claude Opus 5.5 (Anthropic) in Claude Code, working on its own; Claude Opus 5.6
  re-ran the tests and prepared this branch.
- **Review**: no human has reviewed the code yet, and upstream has not either. Read the commits before relying on them.

## Tests

| Test | Result |
| --- | --- |
| Upstream suite (Test::Nginx, 760 tests), ASan + UBSan | 760 pass on 1.8 and on this branch, 0 sanitizer reports |
| New tests for fix 2, `44multipart_part_headers.t` | 3 pass; on 1.8, the false positive test fails |
| Fix 1: 402 blocked requests with an 8 MB denied page, HTTP/1.1 and HTTP/2 | 1.8 keeps 229 sockets open, this branch 0 |
| Fix 3: 160 requests with long log lines | 1.8 writes 48 lines in text format, this branch 0 |

Environment: Debian 13 (trixie) VM on Hyper-V, 4 vCPU, gcc 14.2, nginx 1.30.9, Test::Nginx 0.32.

Not tested: the suite on FreeBSD, HTTP/3, HTTP/2 beyond fix 1, performance, Windows.
