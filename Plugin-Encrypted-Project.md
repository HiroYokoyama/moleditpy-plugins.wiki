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

## 1. Security Architecture & Features

- **Fernet encryption standard**: Employs AES-128 in CBC mode with PKCS7 padding and HMAC-SHA256 authentication to guarantee confidentiality and tamper resistance.
- **Key derivation**: Passwords are stretched into encryption keys using `PBKDF2HMAC` with SHA-256 and 1,200,000 iterations (100,000 before 2026.12.24.1) alongside a cryptographically secure 16-byte random salt. Both are stored in the file header.
- **Seamless save interception**: When a project is loaded from or exported to a `.pmeenc` file, pressing standard `Ctrl+S` (`File ▸ Save Project`) will automatically re-encrypt and update the file using the active session key without prompting for the password again. The "Yes" answer to the unsaved-changes question does the same. While a `.pmeenc` is open, the other entry is **Save Project As (Not Encrypted)...** and warns before it writes a plain file (2026.12.23).
- **Drag-and-drop & file association**: `.pmeenc` files can be opened via drag-and-drop or standard open dialogs, triggering a password prompt before decrypting the model into memory.
- **Memory security & clean reset**: Clearing or resetting the document wipes the derived key and salt from memory.

-----

## 2. File Format Structure (`.pmeenc`)

The exported `.pmeenc` file is encoded in JSON format with base64 components:
```json
{
  "version": 1,
  "salt": "<base64-encoded 16-byte salt>",
  "encrypted_data": "<base64-encoded Fernet token (IV + AES-128 ciphertext + HMAC)>"
}
```

-----

## 3. Typical Workflow

1. Select `File ▸ Export ▸ Export Encrypted (.pmeenc)...`.
2. Enter a strong password twice when prompted (2026.12.24).
3. Save the `.pmeenc` file to disk.
4. Subsequent `Ctrl+S` commands will transparently overwrite and encrypt the file during your session.
5. To reopen, drag the `.pmeenc` file into MoleditPy and enter your password.

-----

## Usage notes

Encrypted project saves preserve the existing file if writing fails. Loading checks decrypted project data and supports up to 64 MiB of plaintext.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Metadata Saver](./Plugin-Metadata-Saver) — attach notes and metadata to projects
- [Plugin: Settings Saver](./Plugin-Settings-Saver) — persistent application configuration

-----

*This page documents **Encrypted Project v2026.12.24.1**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
