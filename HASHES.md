# BioWallet — Build Hashes

A `Build: <fingerprint>` értéke az app footer-ében ezekkel egyezik meg, ha a szerver
nem módosított fájlokat szolgált ki.

## v0.9 (2026-11-30, commit `3b4a73f`)

| Fájl | SHA-256 |
|------|---------|
| `index.html` | `d66abc928b7f693b83972a35161f4b0655e23d5ff4f26abc171df8ec9ff88a9e` |
| `app.js` | `d6cc64dae7718c8ce7f3eb01db76b00568d59831907524925af1f8ea5dc62e98` |
| `vault_worker.js` | `ffe9dcdd445553a7f6a1145abd94823fc26e4e3b3f6cd731e0bd89055a51bc1e` |
| `vault.js` | `4e458607c47aab21e07a3f71b8496220beb906b6149e034ca32883abb75c6596` |
| `recovery_formula.js` | `dae76b4d4e7232481fc534cf44eb6e46cc1c43d872aaadefb558709e9ab0d833` |

**Combined fingerprint:** `8d86ea5abea59aa9`

### Ellenőrzés

```bash
cd BioWallet
python build_hash.py
```

Az app által mutatott fingerprint == a fenti Combined érték → a szerver hiteles.
