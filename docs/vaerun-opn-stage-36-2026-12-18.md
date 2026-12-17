# ORQUBE VAERUN / OPN — Stage 36 Bounded Operator-Approved Scheduling

**ORQUBE Foundation · 2026-12-18 KST**

[Stage 35](vaerun-opn-stage-35-2026-12-18.md) · [OQL development history](https://oql.orqubic.com/manuals/opn-development.html)

We added a local operator scheduling command to prepare successive approved trial rounds for an explicitly selected device roster and bounded count. The scheduler retains the approved device identities, enforces at least 65 seconds between rotations (the trial mailbox lifetime is 60 seconds), and stops on revocation, identity replacement or cancellation. No remote approval endpoint or unrestricted client-driven issuance was added. Stopping the schedule does not itself revoke an already issued round; existing expiry and revocation rules remain in force.

The first scheduled approval was used in the actual Linux loopback mTLS three-role 16-block trial. Schedule timing and count were verified with a substituted monotonic clock, not a real long-duration WAN run. Full internal regression: **174 passed, 0 failed, 0 skipped**.

Selected exact internal test output:
```text
✔ bounded operator schedule cannot rotate before 65s and stops at approved count (3.040263ms)
✔ revocation or identity replacement blocks further rounds (0.471379ms)
✔ stop cancels pending wait; invalid intervals and counts rejected (1.332123ms)
✔ device-local CSR and private CA; three supervisors discover approved rounds via mTLS and preserve verified ledgers (5256.285524ms)
ℹ tests 174
ℹ pass 174
ℹ fail 0
ℹ skipped 0
```

Private package SHA-256 (274888 bytes): `16b3db929410b163105407bda772fb140f2fd107c296f4eed18149d25dab5849`. Full test log SHA-256: `db62602ba48641c9caab93c61294717c84040d184cfac8ca904b4ea4b4c34cf4`.

## 한국어

36차에서는 운영자가 승인한 기기·횟수·시간 범위 안에서 새 시험 라운드를 예약 발급하는 기능을 추가했습니다. 최소 65초 간격, 최대 16회 발급, 승인 취소·신원 변경·중지 요청 시 후속 발급 차단을 검증했습니다. 실제 loopback TLS 시험에서 첫 예약 라운드를 사용했고, 반복 간격과 횟수는 대체 단조시계 시험으로 검증했습니다. 174개 자동시험 모두 통과.

실제 PC·모바일 LTE/WAN, 장시간 실제 무인 운전, Rust 네이티브 OQL 및 독립 보안감사는 미검증입니다. 기존 원장과 지갑을 변경하지 않았으며, 비공개 개발 브랜치에 별도 패키지를 아직 병합하지 않았습니다. 공개 기록은 내부 시험 증거이며 메인넷 가동 증명이 아닙니다.
