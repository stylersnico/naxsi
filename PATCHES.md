# Fixes on top of naxsi 1.8

Merged in `main`; branch `release-1.8-patched` and tags `1.8-pN` have the same fixes on top of upstream tag `1.8`, one
commit per fix. Proposed upstream in [PR #258](https://github.com/wargio/naxsi/pull/258). They exist until
[wargio/naxsi](https://github.com/wargio/naxsi) ships these fixes; once a release does, use upstream again.

## Fixes

`1.8-p1` has fixes 1, 9, 10 and 11; `1.8-p2` has all of them.

| # | Fix | Who is affected | Severity |
| --- | --- | --- | --- |
| 1 | Connection leak on blocked requests ([PR #257](https://github.com/wargio/naxsi/pull/257)) | `DeniedUrl` response not sent in a single write | Medium (resources) |
| 2 | Body of `DELETE`, `GET`, `OPTIONS`... never inspected | Everyone whose backend reads such bodies | Medium (WAF bypass) |
| 3 | Regex whitelists (`$URL_X`, `$*_VAR_X`) applied to every zone, not only theirs (since 1.7) | Regex whitelists limited to a zone | Medium (WAF bypass) |
| 4 | JSON values after a nested object checked under the last key of that object | `$BODY_VAR` whitelists on JSON bodies | Medium (WAF bypass) |
| 5 | Rest of the body skipped after a JSON parse error | Internal rule 15 whitelisted | Medium (WAF bypass) |
| 6 | Content of a multipart part with `filename=""` never inspected | Rule 1501 whitelisted | Low (WAF bypass) |
| 7 | `strfaststr()` read past the end of the checked value | Everyone, a few bytes read, no crash seen | Low |
| 8 | Worker stuck in a loop on a regex rule that matches an empty string | Such a rule (`rx:a*`) in the configuration | Low (DoS) |
| 9 | multipart parts with extra headers blocked by rule 13 ([#178](https://github.com/wargio/naxsi/issues/178)) | False positive | Bug |
| 10 | JSON log: long lines partly written in text format | `naxsi_json_log` | Bug |
| 11 | libinjection did not compile on FreeBSD (`MSIZE` macro) | FreeBSD | Build |

None of them gives code execution or access to data: 2 to 6 let a request skip the WAF, the application behind still
has to be vulnerable. Severities are our own estimate. libinjection (commit `40946c5`, the one upstream uses) is
included instead of being a submodule, because GitHub source archives leave submodules out.

After the update, more requests are inspected: watch the naxsi log for new false positives, mostly on `DELETE`/`GET`
requests with a body and on whitelists that worked only because of 3.

## How the fixes were made

I made them with Claude (Anthropic) in Claude Code: I bring the machines, the logic and the tests, it writes the code.
Opus 5.5 did the audit, the fixes and their tests; Opus 5.6 ran the tests again and prepared this branch.

- **Review**: I went over the fixes myself, and the naxsi maintainer approved them on 28 December 2026 in
  [PR #258](https://github.com/wargio/naxsi/pull/258) (fixes 1 to 10, not merged yet). Read the commits before relying
  on them.
- **Method**: each flaw was first reproduced on the unmodified 1.8, then tested again on the fixed build.
  Exceptions: 7 and 10 were found by reading the code; 10 was reproduced afterwards, 7 was not.

## Tests

| Test | Result |
| --- | --- |
| Upstream suite (Test::Nginx, 760 tests), ASan + UBSan | 760 pass on 1.8 and on this branch, 0 sanitizer reports |
| New tests: `44security_fixes.t` (29), `44multipart_part_headers.t` (3) | 32 pass; on 1.8, 17 of the 29 fail (the others check that normal requests still work) |
| Python suite used by the upstream CI (`.scripts/ci-test.sh`), nginx 1.26.3, 1.30.8 and 1.31.9 | 699 of 699 pass (667 existing, 32 new) |
| Fix 1: 402 blocked requests with an 8 MB denied page, HTTP/1.1 and HTTP/2 | 1.8 keeps 229 sockets open, this branch 0 |
| Fix 10: 160 requests with long log lines | 1.8 writes 48 lines in text format, this branch 0 |
| Mutation fuzzing (JSON, multipart, url-encoded), 2 processes, 10 min, ASan + UBSan | 1,457,839 requests, no crash, 0 sanitizer reports |
| Replay of 174,307 real URIs (no bodies) on 1.8 and on the fixes | same verdict for all of them |
| FreeBSD: same 792 tests, without sanitizers | 792 pass |
| FreeBSD: 8 attacks and 4 controls blocked, 7 legitimate requests accepted, 61,555 fuzzed requests | pass, no crash |
| FreeBSD, fix 1: 200 blocked requests | module of the `nginx-full` package keeps 200 dead sockets, this branch 0 |
| FreeBSD production reverse proxy: binary upgrade under traffic (115 requests) | none failed |

The 760 and 792 figures are for the Perl suite (Test::Nginx). The Python suite was only run on 2026-12-29: until then the
new test files, including those in tag `1.8-p2`, did not work with it. Only their request format changed, not the code.

Environment:

- **Debian**: 13 (trixie) VM on Hyper-V, 4 vCPU, gcc 14.2, nginx 1.30.9, Test::Nginx 0.32.
- **FreeBSD**: 15.1-RELEASE-p8, base clang 19.1.7, module built for the packaged nginx 1.30.9; the test suite loads that
  same module in a separate nginx 1.30.9.

Not tested: HTTP/3, HTTP/2 beyond fix 1, performance, Windows, real Go/Python/.NET backends (how they read these bodies
comes from their documented behaviour).
