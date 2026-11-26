# ORQUBE Multi-Device Mining Architecture

Status: implementation specification / NOT a claim of operational mining
Target: existing experimental independent-chain PoW v0.5
Principle: dedicated miners, desktop computers, and Android phones are workers for one consensus network. They do not define separate chains or separate reward rules.

## 1. Scope and compatibility
- Preserve the existing block header, hash byte order, compact-target decoding, inclusive proof-of-work comparison, transaction/Merkle rules, UTXO transition, issuance parameters, and consensus validation.
- A worker is a source of candidate nonce work only. It cannot authorize blocks, mint rewards, choose a different target, or bypass full node validation.
- Do not change consensus or issuance parameters as part of worker onboarding.
- Existing v0.5 mathematical rules remain the source of truth until a separately reviewed protocol upgrade is approved.

## 2. Worker classes
| Worker class | Runtime | Work execution | Required safeguards |
|---|---|---|---|
| Dedicated miner | Device firmware / Linux appliance agent | Device CPU or supported accelerator | Device identity, watchdog, thermal limits, signed updates |
| Desktop | Windows / Linux / macOS worker | CPU first; GPU only after algorithm-specific validation | User-configurable limits, pause/stop, signed releases |
| Android | Native Kotlin foreground worker | CPU worker threads | Foreground-service disclosure, battery/thermal throttling, pause on critical temperature |

All worker classes use the same job and share protocol. A browser page is a control/monitoring interface, not a mining worker.

## 3. Job lifecycle
1. Full node constructs a candidate block template under existing consensus rules.
2. Node issues a short-lived job containing network ID, job ID, template ID, previous block hash, height, header fields excluding nonce, compact target, nonce range, issue time, expiry time, and protocol version.
3. Worker validates the job envelope and computes candidate nonces locally.
4. Worker submits a share containing job ID, worker ID, nonce, computed block hash, and protocol version.
5. Node verifies job ownership/expiry, nonce bounds, exact header serialization, recomputed hash, target, duplicate status, and current parent/template validity.
6. A share is merely evidence of work. A block candidate is accepted only after complete block validation and the chain's existing consensus/fork-choice rules.
7. Reward is recorded only by the existing consensus/coinbase and state-transition rules after the block is accepted. No client-side reward credit is trusted.

## 4. Required API contract (versioned)
- GET /mining/v1/network: network ID, protocol version, current height, current tip hash, target/bits, node sync status.
- POST /mining/v1/workers/register: authenticate worker public key and issue worker ID / scoped credential.
- GET /mining/v1/jobs/current: return a signed, expiring job envelope.
- POST /mining/v1/shares: submit one or more candidate shares; return accepted/rejected reason codes.
- GET /mining/v1/workers/{worker_id}/status: last seen, assigned job, accepted/rejected shares, reported runtime and resource telemetry.
- GET /mining/v1/workers/{worker_id}/rewards: read-only confirmed reward history derived from canonical chain data.
All endpoints require TLS. Worker credentials must be revocable and scoped. Never put private keys or wallet signing secrets in worker telemetry.

## 5. Share validation and abuse controls
- Recompute every submitted hash on the node; never trust worker-reported hash rate or hash.
- Enforce unique (network_id, job_id, worker_id, nonce) submissions.
- Reject expired jobs, stale parents, malformed fields, out-of-range nonces, wrong protocol versions, and hashes above target.
- Use bounded request sizes, rate limits, authentication, replay protection, and audit logs.
- Distinguish accepted_share, valid_block_candidate, stale_share, duplicate_share, invalid_share, and expired_job.
- Do not convert accepted shares into spendable rewards unless an explicit, reviewed protocol rule defines that accounting.

## 6. Device and network safety
- Desktop and dedicated-device agents expose explicit stop/pause controls and configurable CPU limits.
- Android uses a user-visible foreground service while actively computing; pause on thermal or battery thresholds and obey OS lifecycle restrictions.
- Workers reconnect with exponential backoff and request a fresh job after parent changes or expiry.
- A worker must not continue hashing stale work after a new tip is observed.
- Telemetry is advisory only; consensus decisions use node-verified data.

## 7. Two-node verification gates
Before any worker class is described as operational, run against two independently started nodes sharing the same test network:
1. Both nodes agree on genesis, network ID, consensus parameters, and current tip.
2. A job issued by node A is processed by an actual worker process/device.
3. A valid share is accepted once; a duplicate is rejected.
4. Expired job, stale-parent job, altered nonce, wrong hash, and out-of-range nonce are rejected.
5. A valid block candidate passes full validation on both nodes.
6. Both nodes converge on the same block hash and UTXO/state root.
7. Stop/restart a node; persisted chain and worker reconnect do not duplicate work or rewards.
8. A rejected block leaves state unchanged (atomic rollback).
9. Reward appears only according to canonical block acceptance and existing issuance rules.
Record exact commands, software versions, hardware, timestamps, logs, block hashes, and test results. A test is not passed merely because test code exists.

## 8. Rollout sequence (10-work batch)
1. Audit existing PoW v0.5 header/hash/target implementation against the mathematical specification.
2. Identify and freeze the existing consensus constants for the test network.
3. Define canonical job envelope and versioned serialization tests.
4. Implement node-side job creation without changing block consensus.
5. Implement node-side share verification and duplicate/expiry protection.
6. Build a command-line CPU worker as the reference client.
7. Verify reference worker against two nodes and record actual results.
8. Add desktop packaging and resource controls.
9. Add Android Kotlin worker integration and lifecycle/thermal controls.
10. Add dedicated-device agent integration only after device protocol and hardware profile are specified; run cross-worker and restart tests.

## 9. Current status
This document is a design/implementation contract only. No endpoint, worker binary, device, accepted share, block, reward, or two-node result is claimed to have been newly executed or verified by this document. Implementation must be checked against the current private repository before code changes are made.