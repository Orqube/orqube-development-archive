# ORQUBE — VAERUN Common Development Network & OPN Private Network

**ORQUBE Foundation · Engineering development record · 2026-12-18 (KST)**

[한국어](#한국어-개발-기록) · [Verification evidence](vaerun-opn-verification-2026-12-18.md) · [OQL Developer Portal](https://oql.orqubic.com/) · [Public OPN development history](https://oql.orqubic.com/manuals/opn-development.html) · [VAERUN explorer](https://chain.orqubic.com/)

## English development record

We are developing VAERUN as ORQUBE's independent blockchain research network and OPN as our application-level private communication layer for approved devices. Our objective is to connect desktop and Android nodes to a shared, independently validated development ledger while keeping existing standalone mining records and wallets intact.

OPN is an ORQUBE-developed prototype that combines established cryptographic primitives and existing software runtimes with our node enrollment, routing, session management, ledger synchronization and OQL policy integration. It is not a claim that we invented the underlying cryptography, a production VPN, or that public mainnet operation has been completed.

### Architecture and implemented components

| Layer | Implementation and verification scope |
|---|---|
| VAERUN development ledger | Isolated SQLite trial ledgers; independent block and checkpoint validation; no automatic migration of existing mining ledgers |
| OPN device identity | Distinct, password-protected device identities, signed registration, operator approval and revocation |
| OPN session and routing | Fixed approved routes, time-limited tickets, bounded messages, authenticated reconnection and failover |
| OPN secure transport | TLS 1.3 mutual authentication with a private trial CA, endpoint pinning, and separate hybrid-signature / ML-KEM / AES-GCM authenticated channel components |
| OQL policy integration | OQL-authored admission and route rules executed by an experimental JavaScript reference policy compiler/VM; native Rust/OQL network runtime remains unverified |
| Desktop/mobile setup | Windows and Android/Termux launcher scripts; Stage 32 device-local configuration generation using validated installed certificates and confirmed peer fingerprints |
| Operational diagnostics | Authenticated preflight probe without issuing a session ticket or accessing the ledger; local trial status records |

### Development chronology

The earlier Stages 18–24 and the subsequent GitHub Stages 25–30 were recorded on separate experimental development paths. We resumed Stage 31 from the Stage 30 source baseline, rather than assuming that these paths had been merged.

| Stage | Recorded milestone |
|---|---|
| 18–19 | Device readiness and three independent process roles; 32→40 synthetic test block synchronization |
| 20–21 | Approved relay, persistent device-specific trial ledger, Windows/Termux launch scripts |
| 22–24 | Reconnection scheduler, signed approval manifest, OQL reference-VM admission and read-only command policies |
| 25 | Device-specific encrypted identity and registration requests |
| 26 | Approved additional node enrollment without disrupting existing experimental routes |
| 27 | TLS 1.3 mutual authentication gateway and bounded OPN transport |
| 28 | Independent workers and verified persistent ledger synchronization |
| 29 | Operator-approved rounds, session tickets and integrated launchers |
| 30 | Private trial CA, device-local CSR, certificate issuance and installation |
| 31 | Authenticated connectivity preflight; 164/164 full regression tests passed |
| 32 | Device configuration generation, local credential checks, and preflight using generated settings; 165/165 full regression tests passed |

### Verification status as of December 18, 2026

Our Stage 32 recorded run contains **165 tests, 165 passed, 0 failed, 0 skipped** on the Linux development environment. See the [verification record](vaerun-opn-verification-2026-12-18.md) for selected verbatim test descriptions and artifact fingerprints.

The recorded tests include three separate worker processes synchronizing two isolated persistent ledgers over OPN TLS; private CA certificate issuance; approved peer failover; rejection of replay, stale requests, incorrect identities and revoked enrollment; and generation of device launch settings.

**Not yet verified:** physical Windows PCs and Android devices in a real shared network, LTE/5G and WAN reachability, unattended long-term session rotation, audited production security, a native OQL network runtime, or public mainnet launch. Existing standalone mining ledgers and wallets have not been merged or changed by the development trials.

### Publication scope

This public archive documents our engineering work and internally recorded test evidence. It does not contain private source repositories, keys, recovery phrases, operational endpoint configurations or private logs. The test record is self-reported and is not an independent audit or a public reproducible build. The full test package is maintained separately. Publicly available OQL policy examples and further documentation are available on the developer portal.

## 한국어 개발 기록

ORQUBE는 자체 블록체인 연구망 **VAERUN**과 승인된 기기를 연결하기 위한 응용 계층 사설 통신망 **OPN(ORQUBE Private Network)**을 개발하고 있습니다. PC와 모바일 노드가 별도의 시험 원장에서 블록을 검증하고 동기화하도록 하는 것이 목표입니다. 기존 독립 채굴 원장과 지갑은 보존합니다.

우리의 개발 범위는 기기 등록·인증, 승인 경로, 세션 관리, 암호화 통신, 검증 후 원장 저장, 연결 복구, 자체 OQL 정책 적용입니다. 암호 알고리즘 자체를 새로 발명했다는 의미는 아니며 범용 VPN이나 상용 메인넷 가동을 완료했다는 뜻도 아닙니다.

- **공동개발망:** 독립 프로세스와 SQLite 시험 원장 동기화, 원장 상태 및 체크포인트 검증.
- **자체 통신망 OPN:** 기기별 신원, 승인·취소, 서명된 요청, 제한된 통신 경로, 중계·복구 기능.
- **보안:** TLS 1.3 상호 인증, 자체 시험망 CA·인증서 발급, 공개키 지문 검증, 별도의 하이브리드 서명·ML-KEM·AES-GCM 통신 계층.
- **OQL:** 접속 승인 및 통신 정책을 자체 언어로 작성하고 실험용 JavaScript 참조 VM에서 실행. 네이티브 OQL 소켓과 전체 엔진은 미검증.
- **PC·모바일:** 장치별 설정 생성, 인증서 검증, 원격 접속 전 진단 및 실행기 제작.

18~24차는 별도 참조 시험 경로이고, GitHub에서 확인한 25~30차 개발을 바탕으로 31·32차를 이어갔습니다. 두 경로를 자동 병합한 것은 아닙니다.

**32차 개발환경 자동시험: 총 165개, 통과 165개, 실패 0개, 미실행 0개.** 실제 Windows PC와 모바일 S24의 공동망, LTE·5G 외부 접속, 장기 자동 세션 갱신 및 상용 보안 검증은 아직 남아 있습니다.

이 기록은 ORQUBE 프로젝트의 개발 문서이며 독립 기관의 감사나 실제 메인넷 가동을 증명하는 문서는 아닙니다. 공개 기록과 비공개 개발 소스는 분리합니다.

**ORQUBE Foundation — Independent digital trust, OQL and VAERUN research.**
