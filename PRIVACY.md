# Datenschutzerklärung / Privacy Policy — PasswortTresor

*Stand / Last updated: 2026-12-05*

---

## Deutsch

**PasswortTresor** ist ein **100 % lokaler (Local-First) Passwortmanager** für Windows 11, Android und Browser-Erweiterungen. Der Entwickler betreibt **keinen eigenen Server** und erhebt **keinerlei Telemetrie-, Nutzungs-, Tracking- oder Werbedaten**.

### 1. Lokale Speicherung & Verschlüsselung
- Alle Passwörter, Benutzernamen, TOTP-Geheimnisse, Notizen und Einstellungen werden **ausschließlich lokal auf deinem Gerät** in einem zweistufig verschlüsselten Container (`.ptvault`: `Argon2id`, `HKDF-SHA-512`, `XChaCha20-Poly1305` + `AES-256-GCM`) gespeichert.
- Dein Master-Passwort und dein 256-Bit-Secret-Key verlassen niemals dein Gerät.
- Lokale Rolling-Backups (bis zu 10) und gerätegebundene Schlüssel (Windows DPAPI / Windows Hello, Android Keystore/StrongBox) verbleiben ausschließlich auf deinem Gerät.

### 2. Optionaler Microsoft OneDrive-Sync
- Die Synchronisation über Microsoft OneDrive ist **vollständig optional** und standardmäßig deaktiviert.
- Nur wenn du dich aktiv per OAuth 2.0 PKCE bei deinem persönlichen Microsoft-Konto anmeldest, kommuniziert PasswortTresor direkt mit der Microsoft Graph API (`Files.ReadWrite.AppFolder`), um ausschließlich deine bereits lokal verschlüsselte `.ptvault`-Datei in deinem privaten OneDrive-App-Ordner abzulegen und abzugleichen.
- Weder der Entwickler noch Dritte haben Zugriff auf dein Microsoft-Konto, deine OAuth-Tokens oder deine Tresor-Inhalte. Es gelten ergänzend die Datenschutzbestimmungen von Microsoft.

### 3. Lokale Browser-Erweiterung (PQC-IPC)
- Die Kommunikation zwischen der Browser-Erweiterung und der Windows-App erfolgt ausschließlich **lokal auf deinem Gerät** über eine Benutzer-SID-beschränkte Named Pipe mit Post-Quantum-Verschlüsselung (`ML-KEM-1024 + P-384`, `ML-DSA-87`). Es werden keine Webseiten- oder Zugangsdaten an externe Server gesendet.

### 4. Optionales In-App-Feedback & Updates
- **Feedback (`F11` / Android):** Daten werden nur gesendet, wenn du das Feedback-Formular aktiv absendest. Dabei wird auf deinen Wunsch ein öffentliches GitHub-Issue im Repository `Tollator/passworttresor-releases` erstellt. Optionale Diagnose-Logs werden vor dem Versand lokal um personenbezogene Daten (E-Mail-Adressen, Tokens, Benutzerpfade) bereinigt und enthalten niemals Tresor-Inhalte oder Passwörter.
- **Updates:** In der Microsoft-Store-Version (MSIX) erfolgen Updates ausschließlich über den Microsoft Store. In Standalone-/Android-Versionen ruft die App zur Update-Prüfung ausschließlich die statische, kryptografisch signierte Datei `update.json` von GitHub Releases (`Tollator/passworttresor-releases`) ab.

### 5. Datenkontrolle & Löschung
- Da alle Daten ausschließlich lokal (bzw. optional in deinem eigenen OneDrive-AppFolder) liegen, hast du jederzeit die volle Kontrolle und kannst sie durch Löschen der lokalen Dateien bzw. deines OneDrive-App-Ordners vollständig entfernen.

### 6. Kontakt
- Support & Datenschutz-Anfragen: [GitHub Issues (`Tollator/passworttresor-releases`)](https://github.com/Tollator/passworttresor-releases/issues)

---

## English

**PasswortTresor** is a **100% local-first password manager** for Windows 11, Android, and companion browser extensions. The developer operates **no backend server** and collects **zero telemetry, analytics, tracking, or advertising data**.

### 1. Local Storage & Encryption
- All passwords, usernames, TOTP secrets, notes, and settings are stored **exclusively locally on your device** inside a dual-AEAD encrypted vault file (`.ptvault`: `Argon2id`, `HKDF-SHA-512`, `XChaCha20-Poly1305` + `AES-256-GCM`).
- Your master password and 256-bit Secret Key never leave your device.
- Local rolling backups (up to 10) and device-bound secrets (Windows DPAPI / Windows Hello, Android Keystore/StrongBox) stay strictly on your device.

### 2. Optional Microsoft OneDrive Sync
- OneDrive synchronization is **strictly optional** and disabled by default.
- Only if you explicitly sign in via OAuth 2.0 PKCE with your personal Microsoft account, PasswortTresor communicates directly with the Microsoft Graph API (`Files.ReadWrite.AppFolder`) to sync only your already locally encrypted `.ptvault` file inside your personal OneDrive AppFolder.
- Neither the developer nor third parties have access to your Microsoft account, OAuth tokens, or vault contents. Microsoft's privacy statement applies to your OneDrive storage.

### 3. Local Browser Extension (PQC-IPC)
- Communication between the browser extension and the Windows desktop app occurs strictly **locally on your machine** via a user-SID-restricted Named Pipe protected by Post-Quantum cryptography (`ML-KEM-1024 + P-384`, `ML-DSA-87`). No browsing or credential data is transmitted over the internet.

### 4. Optional In-App Feedback & Updates
- **Feedback (`F11` / Android):** Data is transmitted only when you explicitly submit the feedback form, creating a public GitHub issue in `Tollator/passworttresor-releases`. Optional diagnostic logs are scrubbed locally for PII (emails, tokens, local user paths) before submission and never include vault entries or passwords.
- **Updates:** The Microsoft Store (MSIX) edition receives updates exclusively through the Microsoft Store. Standalone and Android builds only fetch the static cryptographically signed `update.json` manifest from GitHub Releases (`Tollator/passworttresor-releases`).

### 5. Data Control & Deletion
- Because all data resides exclusively on your device (and optionally in your own OneDrive AppFolder), you remain in full control and can permanently delete all data at any time by removing your local vault files and/or your OneDrive AppFolder.

### 6. Contact
- Support & privacy inquiries: [GitHub Issues (`Tollator/passworttresor-releases`)](https://github.com/Tollator/passworttresor-releases/issues)
