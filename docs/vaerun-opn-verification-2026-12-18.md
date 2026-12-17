# VAERUN / OPN — Engineering Verification Record (Stage 32)

**ORQUBE Foundation · 2026-12-18 KST**

[Development record](vaerun-opn-development-2026-12-18.md) · [OQL public development history](https://oql.orqubic.com/manuals/opn-development.html)

## Test scope and outcome

The following is a selected excerpt of the recorded internal automated regression run of the Stage 32 VAERUN/OPN development package, built upon the Stage 30 private development source baseline and Stage 31 preflight work.

- Runtime: Linux development environment, Node.js v24.24.0; JavaScript reference OQL policy backend.
- Test type: automated local prototype and regression tests, including loopback TCP/TLS, independent worker processes and isolated trial ledgers.
- Tests: **165**; passed: **165**; failed: **0**; skipped: **0**.
- The test names and timing values below are verbatim excerpts from our recorded run; the excerpt is selective, not the entire output.
- This is self-reported source/test evidence, not an external audit, public mainnet test or proof that production devices have been connected.

```text
✔ relay reconnect obtains only missing validated blocks after link closes (222.081294ms)
✔ moving snapshot cannot pass (0.190196ms)
✔ approved TLS credential cannot bypass hybrid peer allowlist (43.267052ms)
✔ disconnect after committed batch then reconnect and catch up (46.480799ms)
✔ OQL enforces approval and all five independent proof requirements (3.560683ms)
✔ OQL admits only registered authenticated fresh bounded operations (1.712845ms)
✔ generate launch config from installed PKI and independently pinned peer proof (2706.087708ms)
✔ primary relay listener stops after block 4; backup authenticates and completes remaining 20 (945.051143ms)
✔ if primary unavailable and backup revoked, fail closed without connecting (49.307658ms)
✔ three separate worker processes synchronize two persistent ledgers over OPN TLS and finish cleanly (1557.961011ms)
✔ device-local CSR and operator-approved private CA issue certificates; three launchers sync via issued certs (4707.302259ms)
✔ preflight rejects replay, stale timestamp, wrong key, and revoked enrollment (14.401408ms)
✔ actual TLS preflight does not forward mailbox frames or issue tickets (201.191898ms)
✔ oversize, duplicate fields set, out of state and closed fail closed (4.980116ms)
✔ disconnect mid-frame rejects receive and fresh socket reconnects (43.799484ms)
✔ resource abort stops actual reconnect loop after a committed batch (8.547368ms)
ℹ tests 165
ℹ pass 165
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
```

## Artifact integrity identifiers

The full package and raw test log are retained privately. These SHA-256 fingerprints identify the exact saved bytes; they do not grant file access or independently certify the test claims.

| Internal artifact | SHA-256 |
|---|---|
| Stage 32 source, report and test archive (ZIP; 251342 bytes) | `e42fcc51143d87475505a1fab0e80bd99ffa6b9d2fcb7d6eacbbf0f551991b7b` |
| Full Stage 32 automated test log | `b1bbacd42e5321f30efaa4efc67d4687e09a7f7ffd554b20791fc39841b94689` |

The Stage 32 package was saved separately and has not been merged into the private development branch. The public archive contains the documentation and selected verification evidence, not the full private test source. Existing wallets, production settings and standalone mining ledgers were not modified.

## 한국어 검증 요약

2026년 12월 18일 기준 32차 개발환경 시험 기록: 165개 실행, 165개 통과, 실패 및 미실행 0개. 위 원문 시험명과 파일 SHA-256은 내부 시험 기록을 식별하기 위한 자료입니다. 실제 PC 및 모바일의 LTE·WAN 공동망 연동과 네이티브 OQL 통신 엔진은 미검증이며, 독립 기관의 보안감사 또는 메인넷 가동을 인증하는 자료가 아닙니다.

비공개 소스와 원본 시험 로그, 개인키, 복구 구문, 접속 설정은 공개하지 않습니다.
