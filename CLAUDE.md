# CLAUDE.md - Simple Keychanger UI

## Project Overview

Hive Account Key Updater - a web-based tool for securely updating Hive blockchain account keys. This is the frontend equivalent of the Python `update_password.py` script.

**Core Features:**
- Generate secure BIP39 mnemonic passphrases
- Preview new keys before updating
- Update Hive account keys using owner private key
- Download keys as JSON backup
- Multi-node selection with health indicators

**Security:** Enforces key download before account updates. Keys stored in-memory only with 30-minute expiration.

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (no build system)
- **UI Framework:** Bootstrap 5.3.2 (CDN)
- **Icons:** Font Awesome 6.4.0 (CDN)
- **Blockchain:** DHive 1.3.2 (CDN) - Hive JavaScript library
- **Crypto:** Custom BIP39 implementation (`bip39.js`)

All dependencies loaded from CDN - no npm/package.json.

## Directory Structure

```
├── index.html      # Main HTML (4-step wizard UI)
├── script.js       # Core application logic (1,293 lines)
├── styles.css      # Custom styling
├── bip39.js        # BIP39 mnemonic generator (Fisher-Yates shuffle)
├── words.js        # BIP39 English wordlist (2048 words)
├── nodes.txt       # Hive node URLs list
└── README.md       # User documentation
```

## Development Commands

**No build step required** - static web application.

```bash
# Run locally (choose one):
python -m http.server 8000
npx http-server
# Or just open index.html directly in browser
```

**Access:** `http://localhost:8000/index.html`

**Testing:** Manual browser testing only (no automated tests).

**Linting:** None configured.

## Key Files

| File | Purpose |
|------|---------|
| `index.html` | Entry point, 4-step wizard structure |
| `script.js` | All application logic, event handlers, blockchain operations |
| `bip39.js` | Mnemonic generation using Fisher-Yates shuffle |
| `words.js` | Standard BIP39 2048-word English list |

**Default Hive Node:** `https://api.hive.blog` (fallback: `https://api.syncad.com`)

## Coding Conventions

**Application Flow:**
1. Step 1 - Account info input (account name + owner key)
2. Step 2 - BIP39 password generation
3. Step 3 - Key preview (owner/active/posting/memo)
4. Step 4 - Confirmation and download

**Key Patterns:**
- Event-driven architecture with `addEventListener`
- Async/await for blockchain operations
- Direct DOM manipulation (no frameworks)
- In-memory key storage (`privateKeyStorage` object)
- 30-minute key expiration timeout
- 10-second auto-hide for displayed private keys

**Naming:** Functions use verb + context (e.g., `checkAccount()`, `generateNewPassword()`, `downloadKeysAsJson()`)

**Security:**
- Client-side only, no server communication
- Cryptographic key validation before transactions
- Mandatory key backup before account updates
- Keys never stored in DOM or localStorage

## CI/CD Notes

**No CI/CD configured.** Repository is on GitLab (gitlab.syncad.com).

**Deployment:** Static files only - copy to web server or CDN. No build required.

**Git:**
- Main branch: `main`
- Remote: `origin` (GitLab)
