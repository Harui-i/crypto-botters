# Changelog

## 0.9.0 (2026-12-05)

### Changed
- (BREAKING) Update reqwest to 0.13 and tokio-tungstenite to 0.30. If your
  request handlers import reqwest types directly, update your dependency to
  reqwest 0.13 or use the types re-exported by `crypto_botters::http`.
  Consumers using tungstenite types alongside `TungsteniteError` should
  use tungstenite 0.30.
- With both rustls root features enabled, the HTTP client uses the platform
  certificate verifier. To use only bundled Mozilla roots for HTTP, enable
  `rustls-tls-webpki-roots` as the sole TLS feature.
- Update the remaining direct dependencies to their latest stable releases
  and refresh the lockfile.

## 0.8.1 (2026-11-09)

### Changed
- (BREAKING) Bundle HTTP and WebSocket transport. Replace imports through
  the `generic_api_client` re-export with `crypto_botters::http` and
  `crypto_botters::websocket`.
- Emit structured tracing diagnostics. The examples use tracing-subscriber.

## 0.8.0 (2026-11-03)

### Changed
- (BREAKING) Add variants to the public `BitbankHandleError` enum, which is not
  marked `#[non_exhaustive]`. Downstream exhaustive matches must handle the new
  variants or include a fallback arm.

### Fixed
- Map 25 previously unrecognized official bitbank error codes to typed errors,
  preserving the original response and error code for callers.
- Cover each added mapping with HTTP 200/400 regression tests.

## 0.7.0 (2026-10-14)

First release of `crypto-botters-bitbank`, a fork of
[negi-grass/crypto-botters](https://github.com/negi-grass/crypto-botters) v0.6.0.
The entries below v0.7.0 describe upstream releases.

### Added
- bitbank public/private REST APIs and public Socket.IO WebSocket subscriptions.
- bitbank examples for REST, trades, and order books.
- Offline regression tests for signing, typed API errors, malformed frames, and resubscription.
- Release checks for all exchanges, bitbank alone, and each TLS backend.

### Changed
- (BREAKING) Binance, bitFlyer, Bybit, and Coincheck WebSocket handler types now take
  a callback type parameter instead of storing a boxed callback. Code that names
  these types must specify the callback type (for example `BinanceWebSocketHandler<H>`)
  or let Rust infer it. Calls to `Client::websocket` keep the same form.
  This change is based on [richwomanbtc's implementation](https://github.com/richwomanbtc/crypto-botters/commit/0e1feb202527e4b7ee89138ca448bb014f054f61).
- Package renamed to `crypto-botters-bitbank`; Rust library name stays `crypto_botters`.
- Use the published `generic-api-client` 0.3 dependency without a local path override.
- The private REST example only reads assets and active orders.

### Fixed
- Avoid panics on empty, truncated, or unexpected WebSocket frames.
- Preserve Engine.IO ping payloads and JSON-escape subscription channel names.
- Detect API errors before deserializing the caller's successful response type.
- Sign requests according to the HTTP method, including POST without a body.
- Correct the bitbank rate-limit error spelling to `RequestLimitExceeded`.


## 0.6.0 (2023-12-07)
- [crates.io](https://crates.io/crates/crypto-botters/0.6.0)
- [docs.rs](https://docs.rs/crypto-botters/0.6.0)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.6.0)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.6.0)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.5.1...v0.6.0)

### Changed
- Update `generic-api-client` to `v0.3.0`

## 0.5.1 (2023-03-20)
- [crates.io](https://crates.io/crates/crypto-botters/0.5.1)
- [docs.rs](https://docs.rs/crypto-botters/0.5.1)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.5.1)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.5.1)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.5.0...v0.5.1)

### Changed
- Changed error and warning logs to debug logs

## 0.5.0 (2023-03-17)
- [crates.io](https://crates.io/crates/crypto-botters/0.5.0)
- [docs.rs](https://docs.rs/crypto-botters/0.5.0)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.5.0)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.5.0)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.4.3...v0.5.0)

### Added
- Module `crypto-botters::exchanges` was added. ([#34](https://github.com/negi-grass/crypto-botters/pull/34))
- Module `crypto-botters::traits` was added. ([#34](https://github.com/negi-grass/crypto-botters/pull/34))

### Changed
- (BREAKING) Type parameters of `WebSocketHandler`s were removed. ([#38](https://github.com/negi-grass/crypto-botters/pull/38))
- (BREAKING) The variants of `crypto-botters::exchanges::bybit::BybitHttpAuth` were changed support the V5 API. ([#35](https://github.com/negi-grass/crypto-botters/pull/35))

### Removed
- Crates `crypto-botters-binance`, `crypto-botters-bitflyer`, `crypto-botters-bybit`, and `crypto-botters-coincheck` were
removed and their functionality are now available in `crypto-botters::exchanges`. ([#34](https://github.com/negi-grass/crypto-botters/pull/34))
- Crate `crypto-botters-api` was removed. Its functionality is now available in `crypto-botters::traits` ([#34](https://github.com/negi-grass/crypto-botters/pull/34))

### Fixed
- Fixed a bug which had been causing authentication to fail for Bybit's older endpoints.

## 0.4.3 (2023-02-28)
- [crates.io](https://crates.io/crates/crypto-botters/0.4.3)
- [docs.rs](https://docs.rs/crypto-botters/0.4.3)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.4.3)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.4.3)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.4.2...v0.4.3)

### Added
- Added cargo features to allow users to choose which library to use for TLS connection.
The features are `native-tls`, `native-tls-vendored`, `rustls-tls-native-roots`, `rustls-tls-webpki-roots`.
`native-tls` is enabled by default.

## 0.4.2 (2023-01-30)
- [crates.io](https://crates.io/crates/crypto-botters/0.4.2)
- [docs.rs](https://docs.rs/crypto-botters/0.4.2)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.4.2)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.4.2)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.4.1...v0.4.2)

### Added
- Added `crypto-botters-binance::BinanceRequestError`
- Added `crypto-botters-bitflyer::BitFlyerRequestError`
- Added `crypto-botters-bybit::BybitRequestError`
- Added `crypto-botters-coincheck::CoincheckRequestError`
- Added `crypto-botters-binance::BinanceOption::Spot4` to support endpoint `https://api4.binance.com`
- Added implementation of `Clone` for `crypto-botters::Client`

## 0.4.1 (2023-01-23)
- [crates.io](https://crates.io/crates/crypto-botters/0.4.1)
- [docs.rs](https://docs.rs/crypto-botters/0.4.1)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.4.1)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.4.1)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.4.0...v0.4.1)

This release fixes a mistake in README.md

## 0.4.0 (2023-01-23) (YANKED)
- [crates.io](https://crates.io/crates/crypto-botters/0.4.0)
- [docs.rs](https://docs.rs/crypto-botters/0.4.0)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.4.0)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.4.0)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.3.0...v0.4.0)

### Added
- Support for Bybit WebSocket API was added. ([#10](https://github.com/negi-grass/crypto-botters/pull/10))
- Support for Coincheck API was added. ([#11](https://github.com/negi-grass/crypto-botters/pull/11))

## 0.3.0 (2023-01-05)
- [crates.io](https://crates.io/crates/crypto-botters/0.3.0)
- [docs.rs](https://docs.rs/crypto-botters/0.3.0)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.3.0)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.3.0)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.2.0...v0.3.0)

This release drastically changes how users use this library. ([#6](https://github.com/negi-grass/crypto-botters/pull/6))

I will not list all changes as there are too many of them.

### Added
- Added `crypto-botters::Client` so that users don't have to deal with `RequestHandler`s directly.
- Many `struct`s, `enum`s and `trait`s were added.
- Support for Bybit HTTP API was added. ([#8](https://github.com/negi-grass/crypto-botters/pull/8))

### Changed
- (BREAKING) Users will use `crypto-botters::Client` from now on.

### Removed
- (BREAKING) Many `struct`s were removed.

## 0.2.0 (2022-12-26)
- [crates.io](https://crates.io/crates/crypto-botters/0.2.0)
- [docs.rs](https://docs.rs/crypto-botters/0.2.0)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.2.0)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.2.0)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/5f627177743aa7a48e41aca67989a816710f7856...v0.2.0)

### Added
- Added `crypto-botters-binance::BinanceHttpUrl::EuropeanOptions` to support endpoint `https://eapi.binance.com` ([#2](https://github.com/negi-grass/crypto-botters/issues/2))
- Added `crypto-botters-binance::BinanceWebSocketUrl::EuropeanOptions` to support endpoint `wss://nbstream.binance.com` ([#2](https://github.com/negi-grass/crypto-botters/issues/2))

### Changed
- (BREAKING) Renamed `crypto-botters-binance::RequestResult` to `BinanceRequestResult`
- (BREAKING) Renamed `crypto-botters-bitlyer::RequestResult` to `BitFlyerRequestResult`

### Fixed
- Fixed an issue which had been preventing `RequestHandler`s from being `Send` ([#3](https://github.com/negi-grass/crypto-botters/issues/3))

## 0.1.1 (2022-12-24) (YANKED)
- [crates.io](https://crates.io/crates/crypto-botters/0.1.1)
- [docs.rs](https://docs.rs/crypto-botters/0.1.1)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/5f627177743aa7a48e41aca67989a816710f7856)
- [full diff on GitHub](https://github.com/negi-grass/crypto-botters/compare/v0.1.0...5f627177743aa7a48e41aca67989a816710f7856)

### Added
- Added `crypto-botters-binance::Binance.request_max_try`, `crypto-botters-bitflyer::BitFlyer.request_max_try`

## 0.1.0 (2022-12-22) (YANKED)
- [crates.io](https://crates.io/crates/crypto-botters/0.1.0)
- [docs.rs](https://docs.rs/crypto-botters/0.1.0)
- [GitHub release](https://github.com/negi-grass/crypto-botters/releases/tag/v0.1.0)
- [snapshot on GitHub](https://github.com/negi-grass/crypto-botters/tree/v0.1.0)

First release.
