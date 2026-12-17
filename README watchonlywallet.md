# Knetterman's watch-only XBT wallet beta

A new Android Studio project for a watch-only XBT wallet that connects directly to the user's own Bitcoin Knots-compatible XBT node over JSON-RPC. The phone stores public wallet metadata only. Recovery phrases and private keys remain offline in the Knettermans Generator/Signer workflow.

## What's new in this beta

- App name and title bar use the single-line name **Knetterman's watch-only wallet beta** on the connection, wallet-selection, and dashboard screens.
- The Add wallet screen now offers three QR import actions:
  1. **Scan QR: account xpub** — scans the Generator's individual account-xpub QR and fills the xpub field.
  2. **Scan QR: master fingerprint** — scans the individual 8-character hexadecimal master-fingerprint QR and fills the fingerprint field.
  3. **Scan QR: xpub + fingerprint together** — scans the combined public-wallet QR and fills both fields in one operation.
- The combined QR reader accepts the Generator beta's JSON schema: `type=knettermans-watch-only`, `version=1`, `xpub`, `fingerprint`, and `derivation=m/84'/0'/0'`.
- Scanned values are placed into the form for review. Scanning does not automatically import/rescan a wallet or connect to the node; the user must still press **Import / scan selected watch-only wallet**.
- Individual xpub/fingerprint QRs remain supported, and manual entry remains available.
- QR scanning uses the bundled ZXing Android scanner integration. Camera permission is requested by Android when scanning is first used.

## Existing wallet functionality retained

- Three-page navigation: node connection, saved wallet selection/import, and wallet dashboard.
- Direct connection to the user's own XBT Knots JSON-RPC node; trusted LAN or Tailscale recommended.
- Saved RPC login selector, session-only Connect, and encrypted Save and connect credentials using Android Keystore AES-GCM.
- Multiple BIP84 watch-only wallet profiles, descriptor import/rescan, balance, transaction history, receive addresses, UTXOs and optional coin control.
- Account xpub derivation path `m/84'/0'/0'` and matching 8-hex-character master fingerprint.
- Transaction construction through Knots, UTXO selection, fee handling, change handling and review.
- Compact native SegWit PSBT export using `witness_utxo`, with BIP32 derivation/fingerprint/script checks and XBT unified `SIGHASH_ALL` (`0x21`).
- Unsigned PSBT QR export and signed PSBT QR/file import, local signature verification, mempool acceptance check, and broadcast through the user's own node after explicit confirmation.
- Saved recipients, address/TXID copy actions, unlock reserved UTXOs, scroll controls, portrait orientation, and light/dark themes.

## Combined QR interchange format

The Generator beta emits UTF-8 JSON in this format:

```json
{
  "type": "knettermans-watch-only",
  "version": 1,
  "xpub": "<BIP84 account xpub>",
  "fingerprint": "<8-character master fingerprint>",
  "derivation": "m/84'/0'/0'"
}
```

This is public data only. It must never contain a recovery phrase, passphrase, private key, or xprv. The Watch-Only app validates the format/version/path and basic xpub/fingerprint shape before populating the fields. Full key/fingerprint consistency is checked by the wallet import/PSBT validation workflow; always confirm the fingerprint corresponds to the xpub.

## Important setup and safety

1. Configure your own XBT Knots node for RPC access from a trusted LAN or Tailscale network. Never expose RPC port 8332 to the public internet.
2. Enter the node IP/hostname, RPC port, username and password. Use a dedicated RPC account where possible.
3. Add a watch-only wallet by scanning the combined QR or scanning/entering the xpub and fingerprint separately.
4. Review the imported values and wallet label, then explicitly start the wallet import/rescan.
5. Review recipient, amount, fee rate, inputs and outputs before exporting a PSBT.
6. Transfer the unsigned PSBT to Knettermans Offline XBT Signer, sign offline, and return the signed PSBT for local verification and explicit broadcast approval.
7. Never enter seed words or private keys into this watch-only app.

## Fee and coin-selection behavior

The fee-rate field is sat/vB and the default is 2 sat/vB. Knots performs coin selection, fee calculation and change calculation. With no manually checked UTXOs, Knots retains automatic input selection. With manually selected UTXOs, only those outpoints are passed and Knots funds the transaction using those inputs. The app validates that selected inputs cover the amount and fee. Inspect the actual fee and all outputs before signing.

## Security and limitations

- The app stores public xpub/fingerprint metadata and node connection settings, not seed words or private keys.
- Saved RPC passwords are encrypted using Android Keystore AES-GCM. RPC transport is HTTP Basic authentication; use a trusted LAN or Tailscale and do not expose the endpoint publicly.
- A QR code containing an xpub can reveal wallet history and future addresses. Treat it as sensitive public metadata.
- The project is experimental and has not undergone an independent security audit.
- The coinbase maturity display is an estimate based on the app's configured display schedule; it is not a substitute for verifying the exact XBT consensus rules and node-reported spendability.

## Build configuration

- Android Gradle Plugin 8.9.3
- Gradle 8.11.1
- Kotlin 2.1.21
- Chaquopy 16.1.0 / Python 3.11
- compileSdk 35 / minSdk 26
- Java target 17 (JBR 21 is acceptable)

Open the project root in Android Studio and allow Gradle sync. The supplied archive does not include `gradle-wrapper.jar`; use an installed compatible Gradle distribution or regenerate the wrapper if needed. A complete Android Gradle build and physical-device QR round-trip have not been independently verified in this environment.

## Development history — previous versions and prototypes

This is a new beta project based on the existing watch-only wallet codebase. Known earlier development stages and archived project names include:

1. **Initial Knettermans Watch-only Wallet Android Studio project** — `Knettermans_Watch_Only_Wallet_AndroidStudio_Project.zip`.
2. **Address-lines fix** — `Knettermans_Watch_Only_Wallet_FIXED_addressLines.zip`.
3. **Revision 2** — `Knettermans_Watch_Only_Wallet_Rev2.zip`.
4. **Version 2** — `Knettermans_Watch_Only_Wallet_v2_Android_Studio_Project.zip`.
5. **Version 2 fixed** — `Knettermans_Watch_Only_Wallet_v2_FIXED.zip`.
6. **Watch-only Wallet beta v1 / early Beta** — `Knettermans_Watch_Only_Wallet_Beta_V1.zip` and `KnettermansWallet_Beta_Android_Studio_Project.zip`.
7. **Beta v2 PSBT fix** — `Knettermans_Watch_Only_Wallet_Beta_V2_PSBT_Fix.zip`.
8. **Version 3 PSBT manual fingerprint test** — `Knettermans_Watch_Only_Wallet_V3_PSBT_Manual_Fingerprint_Test.zip`.
9. **Version 3 PSBT rollback test** — `Knettermans_Watch_Only_Wallet_V3_PSBT_Rollback_Test.zip`.
10. **Version 3 Android Studio project** — `Knettermans_Watch_Only_Wallet_v3_Android_Studio_Project.zip`.
11. **Beta 1.0** — `Knettermans_Watch_Only_Wallet_Beta_1_0.zip`.
12. **Beta 1.1 QR** — `Knettermans_Watch_Only_Wallet_Beta_1_1_QR_Android_Studio_Project.zip`.
13. **Beta 1.2 QR fix** — `Knettermans_Watch_Only_Wallet_Beta_1_2_QR_Fix_Android_Studio_Project.zip`.
14. **Beta 1.3 manual QR** — `Knettermans_Watch_Only_Wallet_Beta_1_3_Manual_QR_Android_Studio_Project.zip`.
15. **Beta 1.4 compact PSBT manual QR** — `Knettermans_Watch_Only_Wallet_Beta_1_4_Compact_PSBT_Manual_QR_Android_Studio_Project.zip` (direct source project for this beta).
16. **Knetterman's watch-only XBT wallet beta** — this project; adds Generator-compatible single-field and combined QR scanning, and the simplified one-line app title.

The list reflects the archived filenames available during this update; some entries are fixes/test builds rather than public release milestones.

## Source references

1. BIP-0032 — Hierarchical Deterministic Wallets: https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki
2. BIP-0039 — Mnemonic code for generating deterministic keys: https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
3. BIP-0084 — Derivation scheme for P2WPKH: https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki
4. BIP-0174 — Partially Signed Bitcoin Transaction format: https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki
5. Bitcoin Core / Knots JSON-RPC interface reference: https://bitcoincore.org/en/doc/
6. `embit` Python Bitcoin library (bundled): https://github.com/diybitcoinhardware/embit
7. Sparrow Wallet Hummingbird / BC-UR implementation: https://github.com/sparrowwallet/hummingbird
8. ZXing core and Android Embedded: https://github.com/zxing/zxing and https://github.com/journeyapps/zxing-android-embedded
9. Android Activity Result APIs: https://developer.android.com/training/basics/intents/result
10. Android Keystore system: https://developer.android.com/privacy-and-security/keystore

## Electrum connection and PSBT workflow (Beta 1.6)

Page 1 now offers **Use Electrum server (no Knots connection)** as an independent path. Electrum mode does not require Knots RPC credentials or a running Knots RPC connection. The original Knots connection path and its wallet-funded PSBT workflow remain available.

Electrum mode:

- Connects over TCP or TLS, optionally through an unauthenticated HTTP CONNECT proxy.
- Negotiates protocol 1.4 and reads `server.features` (including the server-reported genesis hash).
- Scans BIP84 receiving and change branches using a 75-address gap limit and loads balance, transaction IDs/confirmations, addresses and UTXOs.
- Builds a PSBT locally from Electrum UTXOs. Before funding, it fetches each previous transaction and verifies the TXID, vout, value and P2WPKH script against the account xpub.
- Adds BIP32 fingerprint/path metadata and XBT unified `SIGHASH_ALL` (0x21) to each input, matching the Knettermans Signer workflow.
- Supports signed PSBT import by file or QR, local signature verification/finalization, and broadcast through the configured Electrum server after explicit confirmation. Signed inputs are also checked against the currently imported xpub and master fingerprint.

Electrum fees are estimated locally from a conservative P2WPKH vsize model (68 vB/input, 31 vB/output, 10 vB overhead); this is not equivalent to Knots' wallet-funded fee calculation. The user must review the fee and every output. Unconfirmed UTXOs are excluded, and coinbase outputs below the configured XBT maturity thresholds are excluded.

**Important safety and compatibility notes:**

- Use an Electrum server indexing XBT, never an ordinary Bitcoin server. On first connection, manually compare `server.features.genesis_hash` with the genesis hash from a trusted XBT node. The app stores the reported value and refuses later operations if the same server reports a different value; this is not an independent chain-authentication mechanism.
- The app uses the legacy `blockchain.scripthash.*` methods negotiated at protocol 1.4. A server that only supports the newer scriptPubKey API is not supported.
- Electrum broadcast is submitted to the selected server. The app checks the returned TXID against the locally calculated TXID, but the server may still reject a transaction under its chain or mempool policy.
- TLS uses Android's system trust store. Custom CA import and authenticated HTTP proxies are not implemented.
- Transaction history currently shows TXIDs and confirmation state; full amount/time decoding is not implemented.
- The Python PSBT builder and the signed-PSBT verification/finalization path passed synthetic tests, including a test signature using unified sighash 0x21. A full Android Gradle build and live XBT Electrum integration test have not been run in this environment. Test with disposable funds first.


## Beta 1.14.3 scanner correction

Restores the explicitly declared `PortraitCaptureActivity` as the capture activity for the JourneyApps single-QR scanner launchers (Knots RPC, wallet import, and recipient QR). Beta 1.14.2 had removed this explicit selection and therefore fell back to the library default capture activity. The QR parsing logic and wallet/transaction code are unchanged. This source ZIP has not been built or tested on a physical Android device in this environment.
