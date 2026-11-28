<!-- ===================== HEADER ===================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0e7490,100:10b981&height=220&section=header&text=Client-Side%20Secrets%20Organizer&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Zero-Knowledge%20%7C%20Browser-Only%20%7C%20AES-256-GCM&descSize=18&descAlignY=58" alt="banner" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=10B981&center=true&vCenter=true&width=700&lines=Your+secrets+never+leave+your+browser.;PBKDF2+%C2%B7+600%2C000+rounds+%C2%B7+AES-256-GCM;No+server.+No+cloud.+No+plaintext+stored." alt="Typing SVG" /></a>

<br/>

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-Dark_Theme-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![WebCrypto](https://img.shields.io/badge/Web_Crypto_API-Native-green?style=for-the-badge&logo=letsencrypt&logoColor=white)
![IndexedDB](https://img.shields.io/badge/IndexedDB-Storage-orange?style=for-the-badge&logo=databricks&logoColor=white)

![Encryption](https://img.shields.io/badge/Encryption-AES--256--GCM-success?style=flat-square&logo=keepassxc)
![KDF](https://img.shields.io/badge/KDF-PBKDF2--SHA256-blue?style=flat-square)
![Rounds](https://img.shields.io/badge/Iterations-600%2C000-critical?style=flat-square)
![Model](https://img.shields.io/badge/Model-Zero--Knowledge-black?style=flat-square)
![Network](https://img.shields.io/badge/Network_Calls-0-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-Academic-lightgrey?style=flat-square)
![University](https://img.shields.io/badge/GLA_University-Mini_Project--1-red?style=flat-square)

**GLA University – Department of Computer Engineering & Applications**
Mini Project – 1 &nbsp;|&nbsp; Batch 7 &nbsp;|&nbsp; Section AC &nbsp;|&nbsp; Semester V
**Faculty Mentor / Guide:** Mr. Gagan Vishwakarma

<br/>

[🔐 Security](#-security-architecture--zero-knowledge-model) ·
[📊 Diagrams](#-visual-architecture) ·
[📸 Screenshots](#-screenshots) ·
[🛠️ Tech Stack](#️-tech-stack--built-in-tools) ·
[🚀 Getting Started](#-getting-started) ·
[🗓️ Timeline](#️-project-timeline) ·
[👥 Team](#-team)

</div>

---

## ✨ Why This Project?

Traditional cloud password managers send your (encrypted) vault to a remote server. If that server is breached, attackers get your data to attack offline. **Client-Side Secrets Organizer removes the server entirely.**

| | ☁️ Traditional Cloud Manager | 🔒 Client-Side Secrets Organizer |
|---|:---:|:---:|
| Vault stored on remote server | ✅ | ❌ |
| Needs internet to unlock | ✅ | ❌ |
| Master password ever transmitted | Hashed / derived | **Never** |
| Single point of breach | ✅ | ❌ |
| Key kept in persistent storage | Varies | **RAM only** |
| Auto-lock + RAM flush | Varies | ✅ |
| Open, auditable logic (native Web Crypto) | Rarely | ✅ |

---

## 📸 Screenshots

> 💡 Create a `docs/screenshots/` folder, drop your images there and keep the same file names below.

<div align="center">

| 🔓 Unlock Screen | 🗄️ Vault Dashboard |
|:---:|:---:|
| <img src="docs/screenshots/unlock.png" alt="Unlock screen" width="420"/> | <img src="docs/screenshots/vault.png" alt="Vault dashboard" width="420"/> |

| ➕ Add / Edit Entry | 🎲 Password Generator + Strength Meter |
|:---:|:---:|
| <img src="docs/screenshots/add-entry.png" alt="Add entry" width="420"/> | <img src="docs/screenshots/generator.png" alt="Generator" width="420"/> |

| ⏱️ Auto-Lock Settings | 💾 Encrypted Backup / Restore |
|:---:|:---:|
| <img src="docs/screenshots/autolock.png" alt="Auto lock" width="420"/> | <img src="docs/screenshots/backup.png" alt="Backup" width="420"/> |

<!-- Optional demo GIF -->
<!-- <img src="docs/screenshots/demo.gif" alt="Live demo" width="800"/> -->

</div>

---

## 🔒 Security Architecture & Zero-Knowledge Model

Unlike traditional cloud password managers where credentials are sent to a remote server, **Client-Side Secrets Organizer** executes the complete cryptographic lifecycle directly inside the user's browser:

### 1️⃣ Master Password & Salt
- The user selects a master password on initialization.
- A unique 128-bit (16-byte) cryptographically secure random salt is generated via `crypto.getRandomValues`.
- The salt is stored in IndexedDB alongside the vault.

### 2️⃣ Key Derivation (PBKDF2)
- Uses `PBKDF2-HMAC-SHA256` with **600,000 rounds** (OWASP recommendation) to derive a 256-bit `CryptoKey`.
- Marked with `extractable: false` so it cannot be exported or leaked via JavaScript introspection.
- Stored **strictly in transient browser RAM**. It is never written to disk, IndexedDB, localStorage, or transmitted over any network.

### 3️⃣ Per-Entry Authenticated Encryption (AES-256-GCM)
- Every secret entry is encrypted individually using **AES-GCM** (Galois/Counter Mode).
- Each entry uses a freshly generated, unique 96-bit (12-byte) Initialization Vector (IV).
- Ciphertext and IV are saved in IndexedDB as Base64 strings.

### 4️⃣ Auth Sentinel Verification
- Master password validity is authenticated upon unlocking by attempting to decrypt an encrypted sentinel token (`CLIENT_SECRETS_VAULT_AUTH_VALID_V1`). No hash or plaintext password is ever stored.

### 5️⃣ Inactivity Auto-Lock & RAM Flush
- Configurable inactivity monitor (1m, 2m, 5m, 15m, 30m) watches for user interactions (`mousemove`, `keydown`, `click`, `touchstart`).
- If the user is idle, the vault automatically flushes the in-memory `CryptoKey` and decrypted entries, restoring the locked state.
- A manual **"Lock Now"** control is permanently accessible in the top navigation bar.

### 6️⃣ Encrypted Backup & Restore
- Users can export their vault into a `.json` backup file.
- All secret credentials remain 100% encrypted (AES-256-GCM ciphertext + IV) inside the backup file, allowing safe storage anywhere.
- The backup can be imported onto any device and unlocked using the master password.

---

## 📊 Visual Architecture

### 🧩 System Overview

```mermaid
flowchart LR
    U([👤 User]) -->|types| MP[Master Password]
    subgraph Browser["🌐 Browser Sandbox (everything happens here)"]
        direction LR
        MP --> KDF["PBKDF2-HMAC-SHA256<br/>600,000 rounds + 16B salt"]
        KDF --> KEY["🔑 AES-256 CryptoKey<br/>extractable: false<br/>(RAM only)"]
        KEY --> ENC["AES-256-GCM<br/>unique 12B IV per entry"]
        ENC --> IDB[("💾 IndexedDB<br/>ciphertext + IV + salt")]
    end
    IDB -. "❌ no network" .-> CLOUD[(☁️ Remote Server)]
    style CLOUD stroke-dasharray: 5 5,fill:#fee2e2,stroke:#ef4444
    style KEY fill:#d1fae5,stroke:#10b981
    style Browser fill:#0f172a10,stroke:#0e7490
```

### 🔓 Unlock Flow (Sentinel Verification)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as React UI
    participant Crypto as Web Crypto API
    participant DB as IndexedDB

    User->>UI: Enter master password
    UI->>DB: Read salt + encrypted sentinel
    DB-->>UI: salt, sentinel (ciphertext + IV)
    UI->>Crypto: PBKDF2(password, salt, 600k)
    Crypto-->>UI: CryptoKey (non-extractable)
    UI->>Crypto: AES-GCM decrypt(sentinel)
    alt Decrypts to CLIENT_SECRETS_VAULT_AUTH_VALID_V1
        Crypto-->>UI: ✅ Valid
        UI->>DB: Load encrypted entries
        UI->>Crypto: Decrypt entries (in RAM)
        UI-->>User: Vault unlocked 🔓
    else GCM tag mismatch
        Crypto-->>UI: ❌ Error
        UI-->>User: Wrong master password
    end
```

### 🔁 Vault State Machine

```mermaid
stateDiagram-v2
    [*] --> Uninitialized
    Uninitialized --> Locked: Set master password<br/>(salt + sentinel saved)
    Locked --> Unlocked: Correct password<br/>(key derived into RAM)
    Unlocked --> Locked: Lock Now
    Unlocked --> Locked: Idle timeout<br/>(1 / 2 / 5 / 15 / 30 min)
    Unlocked --> Unlocked: Add / Edit / Delete entry<br/>Export / Import backup
    Locked --> Locked: Wrong password
```

### 🗃️ Data Model (IndexedDB)

```mermaid
erDiagram
    VAULT_META ||--o{ ENTRY : protects
    VAULT_META {
        string salt_b64 "16 bytes"
        string sentinel_ct "encrypted token"
        string sentinel_iv "12 bytes"
        int autoLockMinutes
    }
    ENTRY {
        string id PK
        string ciphertext_b64 "AES-256-GCM"
        string iv_b64 "unique 12 bytes"
        number updatedAt
    }
```

### 📈 Why 600,000 Rounds? (Brute-force cost scales linearly)

```mermaid
xychart-beta
    title "PBKDF2 iterations: relative cost per password guess"
    x-axis ["Legacy (10k)", "Older default (100k)", "This project (600k)"]
    y-axis "Relative attacker cost (x)" 0 --> 60
    bar [1, 10, 60]
```

> Each guess an attacker makes must repeat all PBKDF2 rounds, so 600k rounds make offline guessing roughly **60x** slower than a legacy 10k setup.

### 🛡️ Threat Model Coverage

```mermaid
mindmap
  root((Threats))
    Server breach
      No server exists ✅
    Stolen device storage
      Only ciphertext + salt on disk ✅
    Shoulder surfing / unattended PC
      Auto-lock + RAM flush ✅
    Tampered ciphertext
      GCM auth tag detects it ✅
    Key theft via JS
      extractable false ✅
    Brute force on backup
      600k PBKDF2 rounds ✅
```

---

## 🛠️ Tech Stack & Built-in Tools

| Layer | Technology | Purpose |
|---|---|---|
| ⚛️ Frontend | [React 19](https://react.dev/), [Vite](https://vitejs.dev/) | Component UI and fast build |
| 🎨 Styling | [Tailwind CSS](https://tailwindcss.com/) | Cybersecurity dark-mode theme |
| 🧩 Icons | [Lucide React](https://lucide.dev/) | Consistent iconography |
| 🔐 Cryptography | [Web Cryptography API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) (`window.crypto.subtle`) | PBKDF2, AES-GCM, secure random |
| 💾 Storage | [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) | Local encrypted vault |

<div align="center">

<img src="https://skillicons.dev/icons?i=react,vite,tailwind,js,html,css,git,github,figma&theme=dark" alt="tech icons"/>

</div>

---

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Start Local Development Server
```bash
npm run dev
```
Open `http://localhost:5173` in your browser.

### 3. Build for Production
```bash
npm run build
```

---

## 🧪 Cryptographic Verification Test

You can run automated verification tests covering PBKDF2 derivation, AES-GCM encryption/decryption, password generation, and password entropy:
```bash
node -e "import('./src/crypto/crypto.js').then(() => console.log('Web Crypto subsystem active'))"
```
Or run the included test suite in the scratch directory.

| Test Area | What is verified |
|---|---|
| 🔑 PBKDF2 derivation | Same password + salt gives same key; different salt gives different key |
| 🔒 AES-GCM round trip | Encrypt then decrypt returns original plaintext |
| 🎲 IV uniqueness | Fresh 12-byte IV on every encryption |
| 🧬 Password generator | Length and character-set rules respected |
| 📏 Entropy / strength | Strength meter scores weak vs strong passwords correctly |

---

## 🗓️ Project Timeline

```mermaid
gantt
    title Mini Project-1 Milestones (2026)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Planning
    Synopsis Submission              :done, s1, 2026-09-18, 1d
    Design and Figma wireframes      :done, s2, 2026-09-18, 2026-09-26
    section Presentations
    First Progress Presentation      :done, p1, 2026-09-20, 2026-09-26
    Second Progress Presentation     :done, p2, 2026-10-26, 2026-10-31
    Third Progress Presentation      :active, p3, 2026-11-23, 2026-11-28
    section Development
    Vault unlock flow and CRUD       :done, d1, 2026-11-04, 2026-11-15
    Auto-lock, backup and polish     :active, d2, 2026-11-15, 2026-11-28
```

---

## 🔮 Future Scope

- [ ] 🔄 Encrypted multi-device sync
- [ ] 📱 TOTP 2FA code storage
- [ ] 🕵️ Breach check using k-anonymity
- [ ] ♻️ Weak / reused password detection
- [ ] 🧩 Browser extension autofill

---

## 👥 Team

<div align="center">

| Member | Role |
|---|---|
| **Kanha Pandey** | ⚙️ Backend & Crypto Logic |
| **Harsh Pachahara** | 🎨 Frontend & UI/UX |
| **Govind Khandelwal** | 🗄️ Vault Storage & Data Handling |
| **Jitendra Chauhan** | 🧪 Testing & Documentation |
| **Gagan Kumar** | 🔎 Research & Presentation |

</div>

---

## 📜 Disclaimer

This is an academic project built for learning. It uses standard, browser-native cryptography, but it has not undergone an independent security audit. Do not rely on it as your only store for critical credentials.

<div align="center">

⭐ **If you like this project, give it a star!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:10b981,50:0e7490,100:0f172a&height=120&section=footer" alt="footer" width="100%"/>

</div>
