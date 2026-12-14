# @solana-mobile/seeker-connect-core

## 0.3.0

### Minor Changes

- 7881c76: Reuse every shared type and the `SeekerConnectError` class from `@solana-mobile/seeker-connect-core` in `@solana-mobile/seeker-connect-react-native`. Core adds `SeekerConnectBaseConfig` (the config without `relayDomain`) and the `invalid-argument`, `no-activity`, `no-wallet-found` and `not-configured` error codes.

## 0.2.0

## 0.1.2

## 0.1.1

### Patch Changes

- 7679b7c: First connections now target the shared App Link domain `https://connect.solanamobile.com` by default instead of the generic `solana-wallet:` scheme, so certified wallets open without a disambiguation dialog. `firstConnectWalletBaseUri` remains available as an override.

## 0.1.0

### Minor Changes

- 5b92a00: init seeker connect
