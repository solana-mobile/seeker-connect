# @solana-mobile/seeker-connect-react-native

## 0.3.0

### Minor Changes

- 7881c76: Reuse every shared type and the `SeekerConnectError` class from `@solana-mobile/seeker-connect-core` in `@solana-mobile/seeker-connect-react-native`. Core adds `SeekerConnectBaseConfig` (the config without `relayDomain`) and the `invalid-argument`, `no-activity`, `no-wallet-found` and `not-configured` error codes.

### Patch Changes

- Updated dependencies [7881c76]
    - @solana-mobile/seeker-connect-core@0.3.0

## 0.2.0

### Minor Changes

- 1c3a081: Add the React Native SDK: a native module over the Android Seeker Connect SDK, with the "Connect with Seeker" button as a native view.
