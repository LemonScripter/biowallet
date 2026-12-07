<p align="center">
  <h1 align="center">BioWallet</h1>
  <p align="center"><strong>Your face is the key. Your secret stays offline.</strong></p>
  <p align="center">
    <a href="https://biowallet.metaspace.bio">Live demo</a> ·
    <a href="#air-gapped--offline-use">Single-file build</a> ·
    <a href="README.hu.md">Magyar</a> ·
    <a href="SECURITY.md">Security policy</a> ·
    <a href="THREAT_MODEL.md">Threat model</a> ·
    <a href="docs/architecture.md">Architecture</a> ·
    <a href="docs/formal-verification.md">Formal verification</a>
  </p>
</p>

<p align="center">
  <a href="https://biowallet.metaspace.bio"><img src="https://img.shields.io/badge/live-biowallet.metaspace.bio-6c63ff" alt="Live" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="License: AGPL-3.0" /></a>
  <a href="tests/verify_biowallet.py"><img src="https://img.shields.io/badge/Z3%20invariants-71%2F71%20PASS-brightgreen" alt="Z3 71/71" /></a>
  <a href="tests/verify_sss_gf256.py"><img src="https://img.shields.io/badge/SSS%20GF(2%E2%81%B8)-13%2F13%20PASS-brightgreen" alt="SSS GF(2^8)" /></a>
  <img src="https://img.shields.io/badge/CDN%20dependencies-zero-blue" alt="No CDN" />
  <a href="THREAT_MODEL.md"><img src="https://img.shields.io/badge/threat%20model-published-informational" alt="Threat model" /></a>
  <a href="build_single.py"><img src="https://img.shields.io/badge/single--file%20build-from%20source-informational" alt="Single-file build from source" /></a>
  <a href="https://doi.org/10.5281/zenodo.20517347"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20517347-blue" alt="DOI" /></a>
</p>

---

BioWallet is a self-sovereign, biometric Ethereum wallet that runs entirely in the browser. There is no server that handles your key, no account to create, no password to forget. A scan of your face derives the encryption key locally — and that key is discarded after every single operation.

**Import options:** create a new wallet with face enrollment, import an existing wallet from a 12–24-word BIP39 seed phrase, or import a raw private key (e.g. a MetaMask imported account). All three are stored under the same biometric vault — face scan is always required to open.

**Multi-network EVM support:** Ethereum, BNB Chain, Polygon, Arbitrum, Base, Optimism, Avalanche, Sepolia — plus any custom EVM network.

**What it is not:** BioWallet does not buy or sell crypto for fiat money — there is no card or bank on/off-ramp. It is for holding, receiving and sending crypto, and for in-wallet token swaps (via ParaSwap, with a 0.15% swap fee).

---

## Security — proved, not claimed

Most wallets tell you they are secure. BioWallet shows you the proof.

| Claim | Mechanism | Evidence |
|---|---|---|
| Private key never touches the main thread | Web Worker isolation — all signing in `vault_worker.js` | [src/app/vault_worker.js](src/app/vault_worker.js) |
| Face data cannot be reversed to the key | BCH(255,55,t=25) fuzzy extractor + HKDF — one-way derivation | [src/core/fuzzy_extractor.js](src/core/fuzzy_extractor.js) |
| Vault key erased after every operation | DCC auto-lock: `SIGN → LOCK` in the same causal chain | [DCC-4 formal proof](tests/verify_biowallet.py) |
| Vault cannot open without a fresh biometric token | Token TTL = 30 s, single-use, Z3-verified | [DCC-1, DCC-2](tests/verify_biowallet.py) |
| Cross-device open requires face + PIN | v3 vault: `PBKDF2(face_R ‖ PIN, salt, 300k)` — wrong PIN = wrong key, indistinguishable from wrong face | [src/core/vault.js](src/core/vault.js) |
| Enrolled device opens without PIN | WebAuthn PRF: `HKDF(face_R ‖ device_prf, salt)` — device factor is additional, not instead of biometric | [src/core/vault.js](src/core/vault.js) |
| Shamir GF(2⁸) arithmetic is provably correct | Z3 BitVec, 196 608 exhaustive cases verified | [tests/verify_sss_gf256.py](tests/verify_sss_gf256.py) · [DOI 10.5281/zenodo.20517347](https://doi.org/10.5281/zenodo.20517347) |
| No third-party code fetched at runtime | All vendors bundled locally, SHA-256 build fingerprint, SRI integrity attributes | [src/vendor/](src/vendor/) |
| No XSS via dApp metadata | All WalletConnect-provided strings (dApp name, symbol, image URL, chain name) HTML-escaped via `h()` before DOM injection; `javascript:` URIs blocked in image sources | [src/app/app.js](src/app/app.js) |
| Offline recovery without exposing the seed | Two-step paper formula — P value never enters the app | [recovery\_tool.html](recovery_tool.html) |
| DCC constitution tamper-evident | SHA-256 of `spec/biowallet.bio` anchored on Arbitrum One blockchain | [CONSTITUTION.md](CONSTITUTION.md) |
| Genesis identity chain tamper-evident | `genesis_hmac` = HMAC-SHA256(HKDF(vault\_key, "biowallet-genesis-hmac-v1"), JSON(genesis + dna\_chain)); verified on every vault open | [src/core/vault.js](src/core/vault.js) |
| MetaMask-compatible address derivation | Three key types: `raw` (native), `bip39` (BIP39 PBKDF2 → BIP32, matches MetaMask HD accounts), `privkey` (raw 32-byte key, matches MetaMask imported accounts) | [src/core/wallet.js](src/core/wallet.js) |
| Served JavaScript cannot be replaced by an unprivileged attacker on the server | `ext4 chattr +i` kernel immutable flag on all critical source files + DCC Ring 0 eBPF audit layer — active in production at `biowallet.metaspace.bio`. Does not resist root on the server (see THREAT_MODEL T11b) | [SECURITY.md](SECURITY.md#server-side-hardening-biowallet--bioos-production-active) |

### Formal verification results

```
$ python tests/verify_biowallet.py

DCC-1   PASS  vault_open → token_fresh
DCC-2   PASS  ¬(token_consumed ∧ vault_open_again)
DCC-3   PASS  vault_open → causal_chain_valid
DCC-4   PASS  sign → next_state = LOCKED
DCC-5   PASS  no token reuse across sessions
DCC-6   PASS  vault_state ∈ {LOCKED, OPEN, SIGNING}
DCC-7   PASS  bio_mismatch → remain_locked
...
ALKOT-1  PASS  enrolled_factors ≥ 2 → enrollment_complete
ALKOT-6  PASS  face_only ∧ ¬fingerprint ∧ ¬hw_key → ¬vault_open_p10
GENESIS-1  PASS  re-enrollment cannot change genesis.dna
GENESIS-2  PASS  v5 + chain_len=1 + dna_mismatch → sign_blocked
GENESIS-3  PASS  re-enrollment strictly grows chain_len
GENESIS-4  PASS  v5 + chain_len>1 → sign_blocked_genesis=False
GENESIS-OK PASS  v5 + face_open + genesis_match → SAT (consistent)

Result: 71 / 71  PASS ✓

$ python tests/verify_sss_gf256.py

GF-1   PASS  a ⊕ a = 0  (additive inverse)
GF-2   PASS  a · 1 = a  (multiplicative identity)
GF-3   PASS  a · b = b · a  (commutativity)
GF-4   PASS  a · (b · c) = (a · b) · c  (associativity)
GF-5   PASS  distributive law
GF-6   PASS  a ≠ 0 → a · a⁻¹ = 1  (multiplicative inverse)
SSS-1  PASS  reconstruct(split(secret, 2, 3)[0..1]) = secret
SSS-2  PASS  reconstruct(split(secret, 2, 3)[0,2]) = secret
SSS-3  PASS  reconstruct(split(secret, 2, 3)[1,2]) = secret
SSS-4  PASS  single share reveals no information about secret
EXH-1  PASS  196 608 exhaustive GF(2⁸) multiplication cases
EXH-2  PASS  256 exhaustive inverse cases
EXH-3  PASS  256 exhaustive Lagrange interpolation cases

Result: 13 / 13  PASS ✓
```

---

## Competitive comparison

BioWallet, Ledger, Trezor and MetaMask rated across 8 threat categories (scale 1–4):

<p align="center">
  <img src="docs/radar_chart.svg" alt="Security radar chart — BioWallet vs Ledger vs Trezor vs MetaMask" width="560"/>
</p>

Full analysis with data tables and bar charts: <a href="https://biowallet.metaspace.bio/docs/security_comparison_en.html" target="_blank" rel="noopener">English</a> · <a href="https://biowallet.metaspace.bio/docs/security_comparison_hu.html" target="_blank" rel="noopener">Magyar</a>

---

## How it works

```
┌─────────────────────────────────────────────────────────────────┐
│  Browser main thread                                            │
│                                                                 │
│  face scan  ──►  Float32Array embedding                         │
│                         │                                       │
│           postMessage() │  (embedding never stored)            │
│                         ▼                                       │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  vault_worker.js  (isolated Worker thread)               │   │
│  │                                                          │   │
│  │  embedding ──► BCH fuzzy extractor ──► vault_key         │   │
│  │  vault_key ──► AES-256-GCM decrypt ──► BIP39 seed        │   │
│  │  seed      ──► m/44'/60'/0'/0/0    ──► private key       │   │
│  │  private key ──► sign TX           ──► signed bytes      │   │
│  │  DCC auto-lock: private key erased immediately after     │   │
│  └─────────────────────────────────┬────────────────────────┘   │
│                                    │ signed bytes only          │
│                postMessage() ◄─────┘                           │
│                         │                                       │
│  signed TX  ──►  JSON-RPC  ──►  EVM node (public endpoint)     │
└─────────────────────────────────────────────────────────────────┘
```

**Key invariant:** the private key is derived, used, and discarded inside the Worker — it never appears in the main thread, the DOM, or any network request to BioWallet's infrastructure (there is none).

---

## Features

| Phase | Feature |
|---|---|
| Phase 1–3 | FaceNet biometrics, BCH fuzzy extractor, BIP39/BIP44 HD wallet |
| Phase 4–5 | AES-256-GCM vault, EIP-1559 fee estimation, ETH send |
| Phase 6 | DCC (Digital Causal Closure) auto-lock protocol |
| Phase 9.0 | Two-step paper recovery — P value never stored digitally |
| Phase 9.1 | PWA / offline support, verifiable SHA-256 build fingerprint |
| C1 | QR code for receive address |
| C2 | ERC-20 balances and transfers (USDC, USDT, WETH, …) |
| C3 | ENS resolution (name.eth → 0x…) |
| C5 | Brute-force cooldown (3 mismatches → exponential backoff) |
| C6 | WalletConnect v2 — dApp sessions, `eth_sendTransaction`, `personal_sign`, `wallet_switchEthereumChain` |
| C7 | Transaction history via Blockscout API v2 |
| v13 | Multi-network: 8 built-in EVM chains + custom network support |
| v22 | Bilingual UI (HU / EN) — language toggle in the header |
| v23 | P6 TX Commitment Invariant — 8-char fingerprint bound to transaction hash; user types first 4 chars before the second scan |
| v25 | WebAuthn PRF device factor — platform authenticator (fingerprint / Face ID) enrolled per device; opens vault without PIN on enrolled device |
| v26 | PIN mandatory 2FA — v3 vault: `PBKDF2(face_R ‖ PIN, salt, 300k)`; PIN required on new/unenrolled devices; device path is always PIN-free |
| v27 | Mobile camera compatibility (Samsung ideal constraints, Firefox file picker fix, WebAuthn 60 s timeout) |
| v28 | Named wallet save modal (`showSaveFilePicker`), scientific background docs (EN + HU), SW cache v12 |
| v29 | DCC constitution on-chain anchor (Arbitrum One), SRI integrity on vendor JS, CSP headers, Non-Commercial license, PWA auto-update banner; **Phase 10 SSS(2,3)** — Shamir 2-of-3: face share (x=1), WebAuthn device share (x=2), paper share (x=3); any 2-of-3 sufficient to open vault |
| v30 | Mobile compatibility: vault file picker fix (user gesture preserved), `visibilitychange` camera restart, vault pre-validation (`salt` + `vaultId` check) |
| v31 | Security comparison pages (radar chart + EN/HU bar-chart analyses), header comparison link |
| v32 | Vault v5: genesis.dna identity anchor, dna_chain re-enrollment history, genesis_backup (face-only emergency recovery); mandatory face re-enrollment after SSS paper+device open (`re_enrollment_via_sss` chain entry); annual re-enrollment reminder banner (365 / 730 day thresholds) |
| v33 | Paraswap swap integration (ERC-20 → any token, approve+swap, gas speed selector Slow/Normal/Fast, 5-4-3-2-1 countdown camera overlay, USD price display via DeFi Llama, 0.15% protocol fee) |
| v34 | **MetaMask import fix:** correct BIP39 seed derivation for HD accounts (`keyType: bip39`); **private key import** for MetaMask imported accounts (`keyType: privkey`); bilingual import UI (12–24-word tab / Private key tab); full i18n on import panel |
| v35 | **Genesis HMAC:** `genesis_hmac` field in vault JSON — HMAC-SHA256(HKDF(vault\_key), genesis+dna\_chain) verified on every open; `ignoreChecks` removed from Paraswap — balance verified before broadcast; **production-ready** |
| v35.1 | **Paper formula fix:** 12-word (16-byte) entropy support in `entropyToIndices`; `privkey` vault guard before DCC gate; split try-catch in `btnPaper`. **Worker self-healing:** `onerror`/`onmessageerror` reject all pending promises, 30 s timeout, `unhandledrejection` → scanning reset. **XSS hardening:** `h()` escape + `safeImgSrc()` on all WalletConnect-sourced HTML. **Mobile:** paper grid `minmax(0,1fr)`. **PWA fix:** nginx `sw.js no-cache`, `reg.update()` on load. **Docs:** `THREAT_MODEL.md` published, `SECURITY.md` liveness disclosure, GitHub Private Vulnerability Reporting enabled |
| v35.2 | **Multi-wallet UI:** `biowallet_wallets` index + per-wallet storage; wallet switcher modal with NATIVE / SEED / PRIVKEY type badges; address preview; add/delete wallets. **TX ABI decode:** `_decodeCalldata()` — common ERC-20 selectors (`transfer`, `approve`, `transferFrom`) shown in confirm dialog. **Paper recovery 12-word:** `recovery_tool.html` now accepts 12 or 24 numbers; length mismatch guard. **Paper share CRC-8:** `_crc8()` + `_paperHexWithCrc()` — 66-char codes, backward compatible with 64-char. **Audit:** `INTERNAL_AUDIT_V1.md` published, 15 flows 0 WARN. **User guide:** full rewrite HU+EN — import section, multi-wallet section, type badges, 12/24-word recovery |
| v35.3 | *Argon2id v6 attempt — rolled back due to stability issues* |
| v35.3s | **Stable baseline (v35.2 core + DCC hardening):** reverted to v35.2 codebase (v5 PBKDF2, no Argon2id, no liveness). **DCC GAP fixes:** GAP-2 Worker console blocks `Uint8Array`/`ArrayBuffer` logging; GAP-3 `issue()` validates R is 32-byte `Uint8Array`; GAP-4 `BroadcastChannel` enforces single vault session across tabs. **PWA auto-update:** `version.json` (no-cache) + SW unregister + cache clear on version mismatch — SW-independent, no banner required. **WC session expiry:** countdown in session bar |
| v35.4 | **Liveness / PAD:** dynamic head-turn challenge using `faceLandmark68Net` (already loaded, zero extra dependency) — baseline nose-ratio calibration (~1.2 s), detects ~20° turn in either direction, 8 s timeout; active at vault OPEN, face re-enrollment, and emergency seed recovery. Defeats static-photo attacks. `captureEmbedding` / `enrollEmbedding` untouched — only pre-scan challenge added. **Local-first:** tested on `localhost:8080` before deploy |
| v37 (SW v109) | **v5-only hardening + self-healing.** **Data-loss fix:** both startup `localStorage.clear()` paths removed — a corrupt active meta now recovers from the wallet index (`_recoverActiveFromIndex`) instead of wiping all wallets; `navigator.storage.persist()` requested against eviction. **Worker self-heal:** respawnable worker (`_spawnWorker`/`_respawnWorker`, backoff limit 5), `_initVaultWithRetry`, fast-fail when worker dead — a worker error never causes data loss. **v5-only:** `open()` accepts only the current v5 format (deviceWrap + SSS); everything else → `UNSUPPORTED_FORMAT`. Removed legacy v1–v4 read/create paths, the spurious PIN prompt, and the 'upgrade to 2-of-3' footgun. **Wallet switch:** clear "scan to switch" message, per-wallet snapshot sync after re-enroll/device-enroll, `BroadcastChannel` `senderId` (no self-lock), WC `accountsChanged` so connected dApps follow the active wallet. **Scan watchdog:** 90 s safety timer guarantees the scan UI never stays stuck. **Cache-bust:** module `?v=` bumps (vault 23, i18n 13, worker 30, app 23), root `/sw.js` → self-unregistering stub |
| v37.1–v37.3 | **Wallet switching:** restore and create now share one canonical `vaultId` (no phantom duplicates); full snapshot saved on every open. **SEND button:** token selector reconciled by symbol + address on every chain switch (no stale token). **Scan button** blue and the switch flow explained step by step (HU + EN) |
| v37.4 | **Failed attempts:** an undecodable face scan (`FE_DECODE_FAIL`) now counts as a failed attempt and triggers the worker cooldown, with a friendly message and "n attempts left". **Camera** is off by default and only on during a scan |
| v37.5 (SW v116) | **Domain-independent single-file build:** in single-file mode no update check, no service worker and no requests to our server; the footer no longer shows a server-derived fingerprint (meaningless off-origin) but explains how to verify the file's SHA-256 against the published `checksums.txt`. **Device factor** is used only on the host it was enrolled on — elsewhere the app asks for the paper code *before* the scan (66-char CRC codes accepted in the pre-check). **User guide:** authenticity = the published hash (GitHub Releases + Zenodo), not the domain; no absolute links to our domain. **Swap fee recipient** changed to `0x1B6aa94C507763190DEb5057E6B81e42c2363106` (0.15%, unchanged rate) |
| v37.6 (SW v117) | **Default network: Ethereum Mainnet** (was Sepolia). The selected network is remembered across reloads; an unknown or deleted network falls back to Ethereum. To test with free test ETH, switch to Sepolia in the network menu. |
| v37.7 (SW v118) | **Privacy policy** ([privacy.html](privacy.html), English + Hungarian), linked from the app footer: no accounts, keys, face data or cookies are collected; the web server keeps a standard access log for at most 90 days; the third-party services the wallet talks to (RPC nodes, Blockscout, DefiLlama, ParaSwap, WalletConnect relay) are listed. |
| v37.8 (SW v119) | **DOI links** in the in-app guide, README and SECURITY.md now point to the Zenodo **concept DOI** [10.5281/zenodo.20517347](https://doi.org/10.5281/zenodo.20517347), which always resolves to the latest archived release (previously the first version's DOI). |

---

## Architecture

See [docs/architecture.md](docs/architecture.md) for a complete technical description including the vault format, the DCC state machine, and the worker message protocol.

---

## Cryptography

See [docs/cryptography.md](docs/cryptography.md) for the full cryptographic specification:
- BCH(255,55,t=25) fuzzy extractor with HKDF-SHA-256
- AES-256-GCM vault encryption (vault format p3)
- BIP39 mnemonic → BIP44 HD key derivation
- Shamir Secret Sharing over GF(2⁸) (Phase 10)
- DCC causal token protocol

---

## Air-gapped / offline use

BioWallet can be built into a **single self-contained HTML file** with every asset inlined (`npm ci`, then `python build_single.py` in the repo root, ~12 MB).

> **Status (v37.5):** the single-file build runs without our server and domain. Measured end-to-end on Chrome desktop opened as `file://` (camera, create, restore from files + paper code, send on Sepolia). Other browsers / Android not yet measured. Download it from the [GitHub release](https://github.com/LemonScripter/biowallet/releases) or build it from source, and always compare the SHA-256 against `checksums.txt`.

```bash
npm ci                   # installs the pinned build tool (esbuild 0.28.0) from package-lock.json
python build_single.py   # stops with an error if any other esbuild version would run
sha256sum biowallet.html
# Compare against the biowallet.html line in checksums.txt (same commit)
```

| Property | Status |
|----------|--------|
| Contents | All JS, CSS, face-api models, ethers.js, WalletConnect inlined; no CDN, no telemetry |
| Reproducible | Yes — **measured**: in a fresh clone, `npm ci` + `python build_single.py` rebuilt the published v37.8 `biowallet.html` bit-for-bit (SHA-256 equal to `checksums.txt`; Windows, with and without `core.autocrlf`, 2026-12-07). The build tool is pinned in `package.json` / `package-lock.json`, and `build_single.py` refuses to run with any other esbuild version. Linux / macOS not yet measured |
| Contacts our server | No — in single-file mode there is no update check (`/version.json`) and no service worker; only RPC / price / WalletConnect endpoints are contacted |
| Served from `localhost` (Chrome desktop) | Loads, face models load, no requests to our server — **measured** |
| Opened as `file://` (Chrome desktop) | Camera, create, restore (`.biowallet` + `.P.json` + paper code), send on Sepolia, offline recovery-tool link — **measured** (2026-11-26) |
| Other browsers, Android | Not yet measured |
| Device key (WebAuthn) | Bound to the host it was enrolled on. On any other origin the app says so **before** the scan and requires the paper recovery code (face + paper) |
| Build fingerprint | The footer fingerprint applies to the official origin only. In single-file mode the footer tells you to verify the file's SHA-256 against `checksums.txt` instead |
| WalletConnect | The WalletConnect project is domain-allowlisted, so dApp connections are not expected to work from other origins. Not needed to hold or move funds |

**Why a file, not the installed app:** an installed PWA keeps starting from the browser cache if our server goes down, but the browser may clear that cache at any time, and if the domain ever changed hands its new owner could ship an update to installed apps. A file whose SHA-256 you check against a hash published elsewhere (GitHub release, Zenodo) does not depend on our domain at all.

**What works without us today:** the private key can always be recovered from your paper parts with the standalone, offline [`recovery_tool.html`](recovery_tool.html) and moved to any other wallet.

> **Note:** balances, sending and dApp connections need internet access (RPC endpoints, WalletConnect).

---

## Self-hosting

BioWallet is a static site — no backend required.

```bash
# Clone
git clone https://github.com/LemonScripter/biowallet.git
cd biowallet

# Serve from src/
# Any static file server works. Example with Python:
cd src && python3 -m http.server 8080

# Or with nginx — see docs/architecture.md for the recommended
# Content-Security-Policy headers (no unsafe-inline for scripts).
```

**Requirements:** HTTPS (required by WebCrypto API and camera access), modern browser (Chrome 90+, Firefox 88+, Safari 15+).

---

## Running the formal verification

```bash
pip install z3-solver
python tests/verify_biowallet.py
python tests/verify_sss_gf256.py
```

Both scripts are self-contained and produce human-readable PASS/FAIL output for every property.

**Citable archive:** [DOI 10.5281/zenodo.20517347](https://doi.org/10.5281/zenodo.20517347)

---

## Roadmap

- [x] **Phase 10 SSS(2,3)** — face + WebAuthn hardware key + paper, any 2-of-3 sufficient *(LIVE since v29)*
- [x] **MetaMask import** — BIP39 seed phrase (12–24 words) and raw private key, correct HD derivation *(LIVE since v34)*
- [x] **Paraswap swap** — ERC-20 token swaps with gas speed selector, balance-checked *(LIVE since v35)*
- [x] **Genesis HMAC** — tamper-evident identity chain, verified on every vault open *(LIVE since v35)*
- [x] **Single-file build** — `python build_single.py` produces `biowallet.html` (~12 MB, all assets inlined); domain-independent since v37.5, end-to-end test matrix in progress, see [Air-gapped / offline use](#air-gapped--offline-use)
- [ ] **Signed app package** — Android / desktop package with bundled assets, so updates are bound to a signing key instead of the domain
- [x] **Multi-wallet UI** — wallet switcher, NATIVE/SEED/PRIVKEY type badges, add/delete *(LIVE since v35.2)*
- [x] **TX ABI decode** — ERC-20 function names shown in confirm dialog *(LIVE since v35.2)*
- [x] **DCC hardening** — GAP-2 console guard, GAP-3 R validation, GAP-4 single-session enforcement *(LIVE since v35.3s)*
- [x] **WC session expiry** — countdown in session bar *(LIVE since v35.3s)*
- [x] **PWA auto-update** — `version.json` SW-independent forced update *(LIVE since v35.3s)*
- [ ] **Argon2id KDF** — replace PBKDF2 with memory-hard KDF (v6 vault format, pending stable implementation)
- [x] **Liveness / PAD** — dynamic head-turn challenge at vault open, re-enrollment, emergency recovery *(LIVE since v35.4)*
- [x] **v5-only vault format** — single canonical format; legacy v1–v4 and the PIN path removed *(LIVE since v37)*
- [x] **Data-loss guard** — no startup `localStorage.clear()`; corrupt meta recovers from the wallet index *(LIVE since v37)*
- [x] **Worker self-heal** — respawnable crypto worker + retry; a worker error never wipes data *(LIVE since v37)*
- [ ] **External security audit** — independent third-party review (Trail of Bits / Least Authority)

---

## Project structure

```
biowallet/
├── src/
│   ├── app/            # UI layer (index.html, app.js, sw.js)
│   ├── core/           # Business logic (vault, rpc, wc2, bio_capture, …)
│   └── vendor/         # Bundled third-party libraries (no CDN)
├── tests/
│   ├── verify_biowallet.py   # 71 Z3 formal properties
│   └── verify_sss_gf256.py   # 13 GF(2^8) SSS proofs
├── tools/
│   └── build_wc2_entry.js    # WalletConnect v2 bundle entry point
├── recovery_tool.html         # Offline paper recovery decoder
├── docs/
├── README.md
├── README.hu.md
├── SECURITY.md            # Responsible disclosure, audit status, liveness disclaimer
├── THREAT_MODEL.md        # Asset inventory, attacker models, trust boundaries, risk matrix
├── HASHES.md              # SHA-256 build fingerprints (verified by app footer)
└── checksums.txt          # sha256sum -c verifiable file hashes
```

---

## Support the project

BioWallet is independent, self-funded, and has no token, no VC, and no server that monetizes your data. If it is useful to you, you can help keep it maintained and audited:

- **GitHub Sponsors** — the ❤️ Sponsor button at the top of the repo
- **Gitcoin / Giveth** — quadratic-funding rounds (links in [`.github/FUNDING.yml`](.github/FUNDING.yml))
- **Direct (crypto)** — see [`.github/FUNDING.yml`](.github/FUNDING.yml)

Small recurring donations from many supporters matter far more than a few large ones — under quadratic funding, 50 people giving a little unlocks much more matching than one large gift.

## License

BioWallet is **dual-licensed**:

- **Open source:** [GNU AGPL-3.0](LICENSE) — free to use, study, modify, and self-host. If you run a modified version as a network service, you must publish your source.
- **Commercial:** for closed-source or hosted-without-disclosure use, a separate commercial license is available — see [COMMERCIAL.md](COMMERCIAL.md) or contact **admin@metaspace.bio**.

© 2025–2026 Szőke László-Ferenc — [MetaSpace.Bio Logic Engine](https://metaspace.bio). If you find a security issue, please read [SECURITY.md](SECURITY.md) before disclosing publicly.
