# BioWallet — Build Hashes

A `Build: <fingerprint>` értéke az app footer-ében ezekkel egyezik meg, ha a szerver
nem módosított fájlokat szolgált ki.

## v0.9 (2026-11-30, commit `5fe73f0`)

| Fájl | SHA-256 |
|------|---------|
| `index.html` | `cb2c42119ca517b4b31a4fbde8bb7f7f736bb767cfcd84a4845bc62ec12dea30` |
| `app.js` | `32caf70e0dbe1dc3bff2b19aec27a736f33026fc80b9b9adbc19fb0d169144b5` |
| `vault_worker.js` | `ffe9dcdd445553a7f6a1145abd94823fc26e4e3b3f6cd731e0bd89055a51bc1e` |
| `vault.js` | `4e458607c47aab21e07a3f71b8496220beb906b6149e034ca32883abb75c6596` |
| `recovery_formula.js` | `dae76b4d4e7232481fc534cf44eb6e46cc1c43d872aaadefb558709e9ab0d833` |

**Combined fingerprint:** `68a1f17e12656396`

### Ellenőrzés

```bash
cd BioWallet
python build_hash.py
```

Az app által mutatott fingerprint == a fenti Combined érték → a szerver hiteles.
