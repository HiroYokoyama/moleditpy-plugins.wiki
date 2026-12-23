# Plugin: Encrypted Project Pro

**Encrypted Project Pro** saves encrypted molecular projects as `.pmeecp` files with authenticated encryption, opened by a password, a key file, a PEM public/private key pair or a YubiKey PIV key. All encryption and decryption runs locally. The format is separate from the basic [Encrypted Project](./Plugin-Encrypted-Project) plugin's `.pmeenc`.

| | |
| :--- | :--- |
| Repository | [`moleditpy_encrypted_project_pro`](https://github.com/HiroYokoyama/moleditpy_encrypted_project_pro) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Encrypted Project Pro (.pmeecp)...` + `.pmeecp` opener + `File ▸ Generate encryption key file...` |
| Extra dependencies | `cryptography>=46,<52`; optional `yubikey-manager>=5.9,<6` |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Save and open

1. Choose `File ▸ Export ▸ Encrypted Project Pro (.pmeecp)...`.
2. Add **Password**, enter and confirm a password, and save — or add key-based methods from the same dialog.
3. Open the file through `File ▸ Import`, by drag and drop, or from the command line (`moleditpy project.pmeecp`), and supply the requested credentials. A project that cannot be read is refused before the open one is closed, and the message names the cause, for example a wrong YubiKey PIN (1.0.2).

A file has one policy: **Any one method** (any listed method opens it; add recovery alternatives here) or **All methods** (every listed method is required; losing any one makes the file unrecoverable). Up to eight methods can be listed; use independent credentials for each. There is no backdoor, password reset or automatic recovery, so keep backups of your keys and files.

| Method | Credentials |
| :--- | :--- |
| Password | a confirmed passphrase; scrypt derives the wrapping key |
| Key file | exactly 32 random bytes, created with `File ▸ Generate encryption key file...`; existing keys are never overwritten |
| Public/private key | a PEM public key or certificate to save, the matching PEM private key (passphrase-protected PKCS#8 included) to open; RSA 2048/3072/4096, X25519, ECDH P-256 |
| YubiKey PIV | a device-generated RSA or P-256 key and certificate in PIV slot 9d, PIN policy Once/Always and touch policy Always |

Encrypting to a public key does not need its private key, and does not authenticate the sender: open public-key files only from sources you trust.

-----

## 2. YubiKey

Install the optional SDK in the same Python: `python -m pip install "yubikey-manager>=5.9,<6" "cryptography>=46,<49"` (the SDK currently needs cryptography below 49). Linux also needs a running PC/SC service. Prepare the PIV key and certificate with Yubico's tools first; connect exactly one YubiKey when saving, and when opening its serial and key fingerprint must match the file. Enter the PIV PIN, then touch the key. The plugin never provisions keys, changes PINs, resets a device or retries a failed PIN. Physical devices have not yet been validated, so do not rely on a token as your only recovery method.

-----

## 3. Security and file behaviour

From 1.1.0, the plugin asks before MoleditPy's own Save or Save As writes a project opened from a `.pmeecp` file as an unencrypted `.pmeprj`; earlier versions wrote it without asking.

AES-256-GCM authenticates the encrypted project and its header, with a fresh random data key and nonce for each export. Each method wraps the data key independently in Any mode; All mode wraps independent XOR shares. Passwords use scrypt (N=131072, r=8, p=1) with a random 16-byte salt; public keys use RSA-OAEP-SHA256 or ephemeral X25519/P-256 agreement with HKDF-SHA256. The header records the policy, method types, salts, nonces, key fingerprints and YubiKey routing in cleartext; the project data and plugin state are encrypted, and passwords, PINs, private keys and key files are never stored. Files are limited to 64 MiB of project JSON and a 64 KiB header.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Encrypted Project](./Plugin-Encrypted-Project) — the basic password-only `.pmeenc` format

-----

*This page documents **Encrypted Project Pro v1.1.0**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
