# Knetterman's offline XBT wallet generator beta

A new Android Studio project in the Knettermans offline XBT wallet suite. This beta builds on the earlier offline generator prototypes and Version 1 project, with a reordered recovery/passphrase layout, BIP39 word suggestions, clipboard actions, and a combined public-wallet QR format intended for import into the Knettermans Watch-Only XBT Wallet.

## Recent updates across the Knettermans Android wallet suite

The latest signed APK release includes important recovery-phrase, watch-only transaction, and QR/PSBT improvements:

- **BIP39 recovery phrase lengths:** **24 words is now the default generation length**, and users can change it to **12, 15, 18, or 21 words**. The apps also accept and validate standard English BIP39 recovery phrases of all five supported lengths, including checksum validation, so existing wallets can be restored.
- **Automatic UTXO selection in the Watch-Only Wallet:** when creating an unsigned PSBT, users can enter the amount to send and let the app select UTXOs automatically. It selects the oldest available UTXOs first until the amount plus the estimated fee is covered. Manual UTXO selection remains available.
- **Animated QR export:** unsigned PSBT QR export advances through its frames automatically, with Play/Pause controls and a frame indicator.
- **Smaller unsigned PSBT QR payloads:** verified full previous transactions are removed where possible to reduce the exported PSBT size and make animated QR transfer more practical.
- **Signed PSBT QR import:** QR decoding supports the signed PSBT format returned by the offline signer, allowing the signed transaction to be imported back into the Watch-Only Wallet for review and broadcast.

The fee selection for automatic PSBT creation uses a fee rate in sat/vbyte. Review the resulting transaction and fee before signing or broadcasting. Always verify recovery phrases and transaction details carefully.

## Features

- Generates a **24-word English BIP39 recovery phrase by default**, using cryptographically secure random entropy. The user can change the word count to 12, 15, 18, or 21 words.
- Validates manually entered 12-, 15-, 18-, 21-, or 24-word BIP39 recovery phrases and their checksums before deriving wallet data.
- Optional BIP39 passphrase field is placed directly below the recovery phrase field.
- Recovery phrase entry has the same prefix-based BIP39 English word suggestion behavior as the Knettermans XBT Signer: type at least two letters of a word and choose from matching canonical words. Suggestions are drawn from the bundled `embit` BIP39 English list.
- Derives the BIP32 master fingerprint, BIP84 account xpub at `m/84'/0'/0'`, and native SegWit receiving addresses at `m/84'/0'/0'/0/index`.
- Displays and provides individual QR codes for the first receive address, a subsequently generated receive address, the account xpub, and the master fingerprint.
- Provides copy buttons for the recovery phrase, account xpub, master fingerprint, and first receiving address. Copying the recovery phrase displays a warning and schedules clipboard clearing after 60 seconds if the clipboard still contains that same phrase.
- Provides one combined QR code containing the account xpub and master fingerprint together, so a future/current watch-only import screen can scan them in one operation.
- Dark/light mode, matching Knettermans family logo, and slightly separated button rows for clearer controls.
- Clear wallet data action clears the visible seed, passphrase, derived wallet data, and current receive-address state.

## Combined xpub + fingerprint QR format

The combined public QR is UTF-8 JSON with this schema:

```json
{
  "type": "knettermans-watch-only",
  "version": 1,
  "xpub": "<BIP84 account xpub>",
  "fingerprint": "<8-character master fingerprint>",
  "derivation": "m/84'/0'/0'"
}
```

The QR contains public wallet information only. The recovery phrase and BIP39 passphrase are never placed in a QR code. The watch-only wallet import implementation must recognize this JSON type and read the `xpub`, `fingerprint`, and `derivation` fields. The combined QR has been defined here for compatibility; integration/scanning in the Watch-Only Wallet is a separate app change and must be tested there.

## Security and compatibility

- The app requests no `INTERNET` permission. Keep the device offline while generating and handling recovery material.
- Android's secure-window flag is enabled to block ordinary screenshots and recent-app previews.
- Copying the recovery phrase intentionally exposes it to the Android clipboard temporarily. Clipboard clearing is best-effort and occurs after 60 seconds if the copied phrase is still the current clipboard item. Clipboard managers, keyboards, and operating-system behavior may retain or synchronize clipboard contents; use a trusted offline device and disable clipboard history/sync.
- QR codes contain only public data (address, xpub, fingerprint, or the combined xpub/fingerprint JSON). No private key or recovery phrase is exported by QR.
- Master fingerprint is the HASH160 fingerprint of the BIP32 master public key, calculated from the BIP39 seed including the optional passphrase.
- BIP39 phrase lengths use different entropy sizes and include a checksum. Validate and independently verify the recovery phrase, derived fingerprint, and first receiving address with a second trusted implementation before relying on funds.
- This is experimental software and has not been independently audited. Do not treat a successful app build as a security audit.

## Build environment

Open this project folder in Android Studio. Project configuration: Android Gradle Plugin 8.9.3, Gradle 8.11.1, Kotlin 2.0.21, Chaquopy 16.1.0 / Python 3.11, compileSdk 35, minSdk 26, Java 17. The source archive does not include `gradle-wrapper.jar`; Android Studio may need to use its installed Gradle or regenerate the wrapper before command-line wrapper builds. A full Android Gradle build and physical-device test have not yet been verified for this beta.

## Development history — previous versions and prototypes

The following are the known earlier stages of this generator's development, in chronological order. Early stages were prototypes rather than separately numbered public releases:

1. **Standalone offline BIP39 HTML prototype** — `offline_bip39_bitcoin_wallet.html`; initial browser-based offline wallet-generation experiment.
2. **Initial Android wallet-generator prototype** — package/application work under `com.example.xbtreceiver`; early Android implementation and dependency/build experiments.
3. **Knetterman's offline XBT wallet generator version 1** — first packaged Android Studio generator project (2026-11-13); introduced 21-word generation, optional passphrase, fingerprint, BIP84 xpub and receive-address derivation, QR display, and day/night styling.
4. **Knetterman's offline XBT wallet generator beta** — this project; adds signer-style BIP39 word suggestions, copy controls, combined xpub/fingerprint QR, revised field order and spacing.

No additional numbered generator releases or intermediate ZIP archives were available in the supplied development history, so none are invented in this list.

## Third-party notices and licensing

The bundled `embit` Python library is distributed under the MIT License; its
license text is included at `LICENSES/EMBIT_LICENSE`. Direct build/runtime
dependency notices and upstream license links are listed in
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). That inventory is source-level
and is not a complete audit of transitive dependencies. Review the applicable
upstream licenses and vendor terms before redistribution.

## Source references

1. BIP-0039 — Mnemonic code for generating deterministic keys: https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
2. Official BIP39 English word list: https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt
3. BIP-0032 — Hierarchical Deterministic Wallets: https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki
4. BIP-0084 — Derivation scheme for P2WPKH: https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki
5. `embit` Python Bitcoin library (bundled): https://github.com/diybitcoinhardware/embit
6. ZXing QR Code library: https://github.com/zxing/zxing
7. Android ClipboardManager documentation: https://developer.android.com/reference/android/content/ClipboardManager
8. Android WindowManager secure-window flag documentation: https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE

## Current Android APK releases

Download the latest signed Android applications:

- [Knettermans Offline Signer APK](./knettermansofflinesigner.apk) - [Signing certificate](./knettermansofflinesigner.pem)
- [Knettermans Wallet Generator APK](./knettermanswalletgenerator.apk) - [Signing certificate](./knettermanswalletgenerator.pem)
- [Knettermans Watch Only Wallet APK](./knettermanswatchonlywallet.apk) - [Signing certificate](./knettermanswatchonlywallet.pem)

[SHA-256 checksums](./SHA256SUMS.txt) are provided to verify downloaded APK files.
