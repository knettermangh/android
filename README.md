# Knetterman's offline XBT signer beta

A new Android Studio project for signing XBT PSBT transactions offline. This beta continues the Knettermans XBT Signer development line while introducing a dedicated signer identity and privacy-focused recovery-phrase display.

## Features

- Dedicated signer app logo: a secure shield with a signing pen, Bitcoin mark, lock, and blue/orange energy accents. The same artwork is used in the app header and launcher icon.
- Dark/night and light/day themes.
- BIP39 English recovery phrase entry with word suggestions from the bundled 2,048-word list.
- A recovery phrase is validated before signing. Once a valid phrase is accepted for signing, it is masked in the entry field. A loaded saved seed is masked immediately, and a successfully validated seed saved to encrypted storage is masked after saving.
- An explicit Show seed / Hide seed control is available when the user needs to inspect or edit the phrase. The default after successful validation or loading is hidden.
- Optional BIP39 passphrase support.
- Optional encrypted seed storage using AES-GCM with an Android Keystore key held on the device. The user chooses whether to include the passphrase in the encrypted entry.
- Import unsigned PSBT from a file or animated `ur:crypto-psbt` QR.
- Automatic QR scanning with per-frame progress; no manual Next-frame action is required.
- Transaction review before signing, including input/output summary, destination addresses, amounts, and fee.
- Local XBT signing using the project's unified SIGHASH_ALL value (`0x21`), followed by local signature verification.
- Export signed PSBT to a file or display it as an animated `ur:crypto-psbt` QR.
- Secure-window flag prevents ordinary screenshots and recent-app previews. The manifest requests camera permission for QR scanning and does not request INTERNET permission.
- Clear-sensitive-data action clears the seed, passphrase, PSBT and signature from the app interface and in-memory fields.

## Security notes

This app is intended to remain offline. Do not connect the signer phone to the internet while handling real wallet secrets. The masked seed is still present in the app's editable text field so the signer can use it; masking is a visual privacy measure, not encryption or memory erasure. The Show seed control deliberately allows the owner to reveal it when needed. Android clipboard is not used for seed transfer. Encrypted saved-seed storage is optional and is protected by a key in Android Keystore, but it does not replace a secure offline backup. Test with a disposable wallet and small amounts before relying on any build. Verify transaction details on the review screen before signing.

## Compatibility

Designed for the Knettermans XBT watch-only wallet workflow: BIP84 account path `m/84'/0'/0'`, native SegWit P2WPKH addresses, matching master fingerprint, compact witness-UTXO PSBTs, and XBT unified SIGHASH_ALL `0x21`. It retains the current compact-PSBT signer engine and automatic animated-UR scanner/display behaviour from the previous project line. Compatibility must still be confirmed with a complete Android build and physical-device end-to-end test.

## Development history

This is a new beta project, not a replacement of the archived development builds. Earlier versions and project archives in the Knettermans Signer development line include:

1. `KnettermansSigner_AndroidStudio_Project.zip` — initial Android Studio project.
2. `KnettermansSigner_AndroidStudio_Project_REBUILT.zip` — rebuilt project.
3. `KnettermansSigner_AndroidStudio_Project_FIXED.zip` — early fixes (2026-11-09).
4. `Knettermans_XBT_Signer_Android_Studio_Project.zip` — renamed XBT signer project.
5. `Knettermans_XBT_Signer_Android_Studio_Project_FIXED.zip` — fixed revision.
6. `Knettermans_XBT_Signer_Android_Studio_Project_FIXED2.zip` — additional fixed revision.
7. `Knettermans_XBT_Signer_Manual_QR_Android_Studio_Project.zip` — manual QR transfer development branch.
8. `Knettermans_XBT_Signer_Compact_PSBT_Compatible_Android_Studio_Project.zip` — compact PSBT compatibility branch (2026-11-13).
9. `Knettermans_offline_XBT_signer_version_1_Android_Studio_Project_FIXED.zip` — Version 1 automatic QR scanner and compact PSBT baseline (2026-11-13).
10. `Knettermans_offline_XBT_signer_version_1_Android_Studio_Project.zip` — original Version 1 archive.

## Source references

1. BIP-0039 — Mnemonic code for generating deterministic keys: https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
2. BIP-0032 — Hierarchical deterministic wallets: https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki
3. BIP-0084 — Derivation scheme for native SegWit P2WPKH: https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki
4. BIP-0174 — Partially Signed Bitcoin Transaction format: https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki
5. embit — bundled Python Bitcoin toolkit: https://github.com/diybitcoinhardware/embit
6. Hummingbird — Uniform Resources / animated QR implementation: https://github.com/sparrowwallet/hummingbird
7. ZXing — QR encoding: https://github.com/zxing/zxing
8. JourneyApps ZXing Android Embedded — Android QR scanning integration: https://github.com/journeyapps/zxing-android-embedded
9. Android Keystore — platform key storage documentation: https://developer.android.com/privacy-and-security/keystore
10. Android secure-window flag — WindowManager.LayoutParams.FLAG_SECURE: https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE

## Third-party notices and licensing

This project includes a source-level third-party component inventory in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). License texts for the bundled `embit` and Krux reference components are also included in the `LICENSES/` directory and at the project root. The inventory covers bundled source components and direct declared dependencies; it is not an exhaustive audit of transitive dependencies or build tooling. Review the referenced vendor terms before redistributing a built application.
