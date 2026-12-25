# Plugin: Encrypted Project

**Encrypted Project** provides password-protected, authenticated AES-128 encryption for MoleditPy project files (`.pmeenc`), ensuring proprietary molecular designs and confidential research data remain secure on disk.

> [!WARNING]
> **Update every computer that shares `.pmeenc` files to v2026.12.24.1.** Earlier versions cannot open a file saved with it and report a wrong password. Files of earlier versions still open; save them once to give them the stronger key derivation.
>
> **Upgrade to v2026.12.23 if you used v2026.10.19 or earlier.** In earlier versions Ctrl+S on an open `.pmeenc` did not write it: MoleditPy offered a plain `.pmeprj`, and every later save went to that **unencrypted** file. Look for `.pmeprj` files beside your `.pmeenc` files. They may hold newer content than the encrypted file: open them, export them again with `File ▸ Export ▸ Export Encrypted (.pmeenc)...`, check that the new file opens, and then delete the plain ones.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Encrypted_Project`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Export Encrypted (.pmeenc)...` (also transparently opens `.pmeenc` files) |
| Extra dependencies | `cryptography` |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Save and open

1. Choose `File ▸ Export ▸ Export Encrypted (.pmeenc)...` and pick the file name.
2. Enter a password twice. A lost password cannot be recovered.
3. To reopen the file, drop it onto MoleditPy or open it as usual, and enter the password.

While a `.pmeenc` file is open, `Ctrl+S` (`File ▸ Save Project`) encrypts it again without asking for the password. Answering "Yes" to the unsaved-changes question does the same. The other menu entry becomes **Save Project As (Not Encrypted)...**, which warns before it writes a plain file.

If writing fails, the existing file is kept. A project can be up to 64 MiB before encryption. The password-derived key is discarded when you start a new document.

-----

## 2. Encryption

- **Cipher**: Fernet (AES-128 in CBC mode with HMAC-SHA256 authentication), so a changed file is rejected.
- **Key derivation**: `PBKDF2HMAC` with SHA-256, 1,200,000 iterations and a random 16-byte salt.

-----

## 3. File format (`.pmeenc`)

A `.pmeenc` file is binary: the marker `PMEENC`, a format version, the iteration count, the salt and the Fernet token. The salt and iteration count are not secret.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Metadata Saver](./Plugin-Metadata-Saver) — attach notes and metadata to projects
- [Plugin: Settings Saver](./Plugin-Settings-Saver) — persistent application configuration

-----

*This page documents **Encrypted Project v2026.12.24.1**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
