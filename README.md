# PasswortTresor — Releases & Feedback

100 % local-first Post-Quantum Passwortmanager für Windows 11, Edge/Chrome & Firefox (MV3) und Android — mit `Argon2id`, `XChaCha20-Poly1305` + `AES-256-GCM`, `ML-KEM-1024 + P-384`, `ML-DSA-87` und `SLH-DSA-256`.

Dieses öffentliche Repository enthält **ausschließlich offizielle Releases, Downloads (`update.json`, SHA-256 Checksummen) und den öffentlichen Issue-Tracker**.

## Download & Installation
- Lade die aktuelle Version unter **[Releases](https://github.com/Tollator/passworttresor-releases/releases/latest)** herunter:
  - **Windows 11 (`win-x64`):** `PasswortTresor-<version>-win-x64.zip` (enthält Desktop-App + `PasswortTresor.NativeHost.exe`)
  - **Browser-Extension (Manifest V3):** `PasswortTresor-Extension-Chromium-<version>.zip` & `PasswortTresor-Extension-Firefox-<version>.zip`
  - **Android:** `PasswortTresor-<version>-android-universal.apk` (kompatibel mit *Obtainium* & integriertem In-App-Updater)
- Installierte Apps prüfen automatisch asynchron auf Updates und verifizieren Downloads zwingend per **FIPS 205 `SLH-DSA-SHA2-256f`** (`update.json.sig`) und **SHA-256**.

## Sicherheit & Datenschutz
- **Kein zentraler Passwort-Server:** Dein Tresor liegt lokal als `.ptvault`-Datei vor (mit 10 lokalen Rolling-Backups) und kann optional über deinen eigenen OneDrive-AppFolder synchronisiert werden.
- **256-Bit-Secret-Key:** Wird beim Einrichten als offline speicherbares Notfall-Kit (inkl. QR-Code) erzeugt und **niemals** in die Cloud übertragen.

## Fehler melden oder Feature vorschlagen
- **Direkt in der App:**
  - Windows 11: Taste **`F11`** drücken oder Button *Feedback (F11)*
  - Android: Screenshot machen (Snackbar), Schütteln (optional), App-Icon lange drücken (*Bug / Idee melden*) oder über *Einstellungen → Feedback*
- **Oder direkt hier auf GitHub:** [Neues Issue erstellen](https://github.com/Tollator/passworttresor-releases/issues/new/choose)
