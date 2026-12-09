# Changelog

All notable changes to ALICE-Risk will be documented in this file.

## [Unreleased]

### Changed
- 版を 0.3.0 にする (破壊的変更): alice-sign を 0.3、alice-ledger を 0.4 に上げる 公開の `SignedRiskEvent` が `PublicKey` / `Signature` を持ち、その版が変わるため 利用側は alice-risk "0.3" と alice-sign "0.3" を揃える lock は alice-identity 5.0.0 / alice-sync 0.10.0 / sha2 0.11.3 (0.11.2 は取り下げ済み)、他の git 依存は動かさない
- `SignedRiskEvent::verify` は署名を strict に確かめる: 小さい位数の `R` や非正規の `S` を、緩い等式が成り立つ時も拒む 試験 `a_small_order_r_signature_is_refused` (R = 単位元、S = k·a の署名を外で計算、緩い検証は受け strict は拒む、検証を緩い方に戻すと red)

### Security
- serde / serde_core / serde_derive を 1.0.229 から 1.0.230 へ (1.0.229 が取り下げられた、Cargo.lock、他の依存は動かしていない)
- 依存: alice-ledger を main (alice-sync 0.9 / alice-sign 0.2) に、alice-sign を 0.2 に上げた (ed25519-dalek 3 / curve25519-dalek 5.1.0) RUSTSEC-2026-0620 (curve25519-dalek 4.x の AVX-512 backend の scalar 乗算) の版を lock から外す 鍵・署名の byte 列は同じ (alice-sign の golden で固定) alice-crypto 0.7.1・alice-identity も合わせて動いた、alice-db・alice-zip・alice-det-math は元の rev のまま

### Changed
- Cargo.lock: alice-db を main に取り直し、alice-db が前に rev で引いていた alice-serial も ALICE-Serial の main branch から (同じ commit 16b34eb) になった
- 依存: `alice-ledger` (path) と `alice-sign` (rev 指定) を ALICE の各 repo の main (git、branch) から取る (`alice-ledger` 0.3.0、`alice-sign` 0.1.0) `Cargo.lock` を追跡し、試験・clippy・doc は `--locked` で走らせる CI は隣の repo の checkout と中身の無い stub crate (ALICE-DB の stub を含む) をやめて実物の依存で build し、lock の alice-* がすべて git から来て `alice-det-math` が 1 つ以下であることと、通った試験が 180 件以上で失敗が 0 件であることを確かめる `scripts/preflight.sh` は生成し直した 公開 API は変わらない

- `alice-sign` の git rev を 8a1b00d に上げた (HMAC-SHA256 の追加のみ、使っている API と byte 列は同じ)
- Ed25519 の署名・検証を `alice-sign` (MIT OR Apache-2.0、公開) から取るようにした 鍵・署名の byte 列は同じ CI は非公開の依存を取得しなくなった
- **License: `AGPL-3.0-only` → `AGPL-3.0-only OR LicenseRef-Commercial` (dual-licensed、2026-09-27)** AGPL 側の条件は変更なし (既存 AGPL 利用者への影響ゼロ)、商用という選択肢が追加されただけ SPDX が AGPL 単独だと cargo-deny / FOSSA / SBOM に「商用オプションなし」と見えるため宣言を dual に 変更点: SPDX / `LICENSE` → `LICENSE-AGPL` / `LICENSE-COMMERCIAL.md` (商用トリガー 6 条件 = クローズド製品・商用 SaaS・エッジ / ファームウェア配布・plugin 再配布・プラットフォーム NDA・保証、社内利用は AGPL 側で無償と明記) / README の選択肢表 商用窓口は法人 `contact@extoria.co.jp`

## [0.1.0] - 2026-02-23

### Added
- `limit` — `RiskLimits` configuration (max order size, position limit, notional cap, daily loss limit, open order cap)
- `check` — `PreTradeChecker` enforcing all limits before order submission
- `margin` — `MarginCalculator` for initial / maintenance margin with `MarginParams`
- `circuit` — `CircuitBreaker` halting trading on anomalous price moves or fill rates
- `RiskReject` enum — typed rejection reasons (OrderSizeExceeded, PositionLimitBreached, NotionalExceeded, DailyLossExceeded, TooManyOpenOrders, CircuitBreakerTripped)
- Daily reset, circuit breaker trip/reset, P&L tracking
- Integration with ALICE-Ledger order types
- 85 tests (84 unit + 1 doc-test)
