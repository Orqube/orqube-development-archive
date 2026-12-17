# ORQUBE VAERUN / OPN — Stage 35 Authenticated Approved-Round Discovery

**ORQUBE Foundation · 2026-12-18 KST**

[Stage 34](vaerun-opn-stage-34-2026-12-18.md) · [OQL development history](https://oql.orqubic.com/manuals/opn-development.html)

We added a bounded authenticated discovery path to the trial OPN gateway. A registered device may discover the currently prepared operator-approved round via pinned mutual TLS and a hybrid-signed device, peer, network-context, nonce and timestamp request. Discovery does not issue a ticket or access the ledger; clients cannot create or approve new rounds. The gateway checks registration, peer routes, replay and unused ticket state. A bounded device follower waits for discovery and launches a newly approved round without manually entering its ID, while refusing duplicate attempts.

Recorded Linux loopback integration confirmed approved-round discovery across three device roles, identical verified 16-block trial ledgers, consumed ticket state, replay rejection and denial after revocation. The follower's bounded polling, duplicate suppression and failure stop were tested separately. Overall **171 tests passed, 0 failed, 0 skipped**.

Selected exact test output:
```text
✔ device-local CSR and private CA; three supervisors discover approved rounds via mTLS and preserve verified ledgers (5915.413601ms)
✔ follower waits for explicit approval, ignores repeated IDs, and bounds attempts (302.814608ms)
✔ discovery denial stops follower before any additional connection (1.073756ms)
ℹ tests 171
ℹ pass 171
ℹ fail 0
ℹ skipped 0
```

Private stage 35 archive SHA-256 (269947 bytes): `7edf4f04cad899df8230bf1da90c41bf47b37997012a2e16f9657fc747b59ee4`. Full internal log SHA-256: `8d89c689c51d60087cb07f928c63f13e46066d74298ee23c68a1a85b2e7ec0d2`.

## 한국어

35차에서는 운영자가 발급한 승인 라운드를 등록 기기가 인증된 통신으로 자동 조회하고, 새 라운드가 확인되면 동기화를 시작하는 제한형 추종기를 구현했습니다. 운영자 승인 자체는 자동 생성하지 않으며, 사용한 티켓이나 라운드를 재사용하지 않습니다. Linux 시험 환경에서 세 역할의 TLS 승인 조회와 16블록 시험 원장 일치, 재전송·등록 취소 차단을 검증했습니다. 총 171개 자동시험 통과.

실제 Windows·Android·LTE/WAN 및 무인 장기 가동, 네이티브 OQL 통신 엔진은 아직 미검증입니다. 비공개 원본 브랜치에 이 개발 패키지를 병합하지 않았으며 기존 채굴 원장과 지갑은 그대로 보존합니다. 공개 문서는 내부 시험 기록이지 독립 감사나 메인넷 가동 증명이 아닙니다.
