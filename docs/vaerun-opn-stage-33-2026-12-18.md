# ORQUBE VAERUN / OPN — Stage 33 Guarded Connection Launcher

**ORQUBE Foundation · 2026-12-18 KST**

[Stage 32 development baseline](vaerun-opn-development-2026-12-18.md) · [Prior verification evidence](vaerun-opn-verification-2026-12-18.md) · [OQL public development history](https://oql.orqubic.com/manuals/opn-development.html)

We have integrated device configuration, authenticated TLS preflight and the operator-approved round launcher into a guarded trial execution path. A single local password entry unlocks the device-specific identity. Device role, peer fingerprint and plan validation precede the authenticated diagnostic. Check-only mode does not open the trial ledger or request session tickets. Only successful preflight permits the existing approved-round launcher to start. A failed round is not automatically retried; a fresh operator-approved round is required.

The Linux development-environment regression run recorded **167 passed, zero failed, zero skipped**. Selected exact test descriptions:

```text
✔ guarded launcher blocks failed preflight, invalid pin and cancellation before any launch (7.462545ms)
✔ check-only leaves round and ledger untouched; failed round is never retried (1.7619ms)
✔ device-local CSR and operator-approved private CA issue certificates; three launchers sync via issued certs (4646.104266ms)
ℹ tests 167
ℹ pass 167
ℹ fail 0
ℹ skipped 0
```

Private retained Stage 33 package SHA-256: `3bce1046399d483fe45e5f103b01abae2ccf4ccfbe2df2fe5c26f98e2f6abcc1` (257613 bytes). Full internal test log SHA-256: `128e5e8fcf0ca089b244d7dfc226966e36a33681e94aa84a75e30c3d3fc79151`.

## 한국어

33차에서는 설정 생성, 사전 연결 진단, 운영자 승인 라운드 및 검증 원장 실행을 연결했습니다. 사전 진단이 실패하면 원장이나 티켓에 접근하지 않으며, 진단 전용 모드도 제공합니다. 기존 사설 CA와 TLS를 사용한 3역할 16블록 동기화 시험에 성공했습니다. 총 167개 자동시험 전부 통과했습니다.

실제 Windows PC·Android 및 LTE/WAN은 아직 검증되지 않았습니다. 장기 무인 세션 갱신과 Rust 네이티브 OQL 소켓 구현도 남아 있습니다. 이 기록은 내부 시험 증거이며 독립 보안 감사나 메인넷 가동 증명이 아닙니다. 기존 원장과 지갑은 변경하지 않았으며 31–33차 소스는 별도 시험 패키지에 보관했습니다. 비공개 소스·기기 키·운영 설정은 공개하지 않습니다.
