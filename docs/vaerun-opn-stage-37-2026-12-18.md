# ORQUBE VAERUN / OPN — Stage 37 Real-Time Connection Readiness

**ORQUBE Foundation · 2026-12-18 KST**

[Stage 36](vaerun-opn-stage-36-2026-12-18.md) · [OQL development history](https://oql.orqubic.com/manuals/opn-development.html)

We ran the first real-time repeated operator-approved scheduling test using three automatic device-role followers, an actual loopback mutual-TLS gateway and isolated trial ledgers. Two scheduled rounds were issued 65.003 seconds apart. All three roles completed both rounds and reopened trial ledgers whose checkpoints matched at height 16. This was a real elapsed-time test, not a substituted clock, but it was still a single Linux development host, not physical devices or an external WAN.

We added a device-local preparation diagnostic for Windows/WSL and Android/Termux, checking Node.js, required cryptographic primitives, SQLite, temporary space and OpenSSL. It does not connect to a network, read existing wallets or ledgers, change firewall settings or prove device identity. The physical-device results have not yet been collected.

Recorded tests: **175 regular regression tests + 1 separate real-time integration test, all passed**. Selected exact output:
```text
{"rounds":2,"roles":3,"intervalMs":65003,"height":16,"checkpointsMatched":true,"externalNetworkTested":false}
✔ real-time 65-second scheduled rotation with three automatic TLS followers (68214.085272ms)
ℹ tests 1
ℹ pass 1
ℹ fail 0
```
Regular run: 175 passed, 0 failed, 0 skipped.

Private package SHA-256 (283212 bytes): `3889128c08a90aaae4606f84064b071c57304fefa70b2ec41d4833309352573f`. Regular log: `95e98bef003d45c52a23936e79b16dfe44aa75be0e2195f62e0f098a69211919`. Real-time log: `66734f3b34dbc506f254800d9fc67a8f11e8771ca09b60f6f28212b04e0341f8`.

## 한국어

37차에서는 대체 시계가 아닌 실제 시간으로 65.003초 간격 두 승인 라운드를 발급했으며, Linux 개발환경의 세 자동 기기 역할이 실제 mTLS 통신으로 두 라운드를 모두 완료하고 시험 원장 높이 16 및 체크포인트가 일치했습니다. 일반 회귀시험 175개와 별도 실측 시험 1개가 모두 통과했습니다.

실제 Windows/WSL 및 Android/Termux의 로컬 준비 진단 도구와 연결 단계별 운영 절차를 추가했습니다. 실물 장치의 결과, LTE/WAN 접근, 장시간 무인 운용, 네이티브 OQL은 미검증입니다. 기존 채굴 원장·지갑·운영 서비스는 변경하지 않았고, 비공개 개발 브랜치에 별도 패키지를 아직 병합하지 않았습니다. 이 자료는 내부 시험 증거이며 메인넷 가동 또는 독립 보안 감사 증명이 아닙니다.
