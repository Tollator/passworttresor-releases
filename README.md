# PasswortTresor — Releases & Feedback

100 % local-first Post-Quantum Passwortmanager für Windows 11, Edge/Chrome & Firefox (MV3) und Android — mit `Argon2id`, `XChaCha20-Poly1305` + `AES-256-GCM`, `ML-KEM-1024 + P-384`, `ML-DSA-87` und `SLH-DSA-256`.

Dieses öffentliche Repository enthält **ausschließlich offizielle Releases, Downloads (`update.json`, `update.json.sig`, `SHA256SUMS.txt`) und den öffentlichen Issue-Tracker**.

## Download & Installation

Aktuelle Downloads findest du jederzeit auf der **[Neuesten Release-Seite](https://github.com/Tollator/passworttresor-releases/releases/latest)**:

| Plattform | Download | Hinweise |
| --- | --- | --- |
| **Windows 11 Installer (`win-x64`, empfohlen)** | **[Windows-Installer herunterladen (`PasswortTresor-<version>-win-x64-Setup.exe`)](https://github.com/Tollator/passworttresor-releases/releases/latest)** | DE/EN-Wizard, Per-User ohne Admin-Rechte (optional All-Users), Startmenü/Autostart, `.ptvault`-Dateizuordnung & Browser Native-Messaging-Host (Firefox, Edge, Chrome). Benötigt [.NET 10 Windows Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) (wird vom Setup geprüft). *(Ab Release `v0.2.0` automatisch enthalten; in `v0.1.0` steht das portable ZIP bereit.)* |
| **Windows 11 Portable (`win-x64`)** | **[Portables ZIP (`PasswortTresor-<version>-win-x64.zip`)](https://github.com/Tollator/passworttresor-releases/releases/latest)** | Enthält `PasswortTresor.exe` + `PasswortTresor.NativeHost.exe` ohne Installation (benötigt `.NET 10 Windows Desktop Runtime x64`). |
| **Browser-Extension (Manifest V3)** | **[Chromium & Firefox ZIPs](https://github.com/Tollator/passworttresor-releases/releases/latest)** | `PasswortTresor-Extension-Chromium-<version>.zip` & `PasswortTresor-Extension-Firefox-<version>.zip` (Post-Quantum IPC mit Desktop-App). |
| **Android** | **[Signiertes APK (`PasswortTresor-<version>-android-universal.apk`)](https://github.com/Tollator/passworttresor-releases/releases/latest)** | Kompatibel mit *Obtainium* & integriertem In-App-Updater. |

### Automatische, Post-Quantum-signierte Updates
- Installierte Windows- und Android-Apps prüfen automatisch asynchron auf neue Versionen, verifizieren `update.json` zwingend per **FIPS 205 `SLH-DSA-SHA2-256f`** (`update.json.sig`) und prüfen Downloads per **SHA-256**, bevor der Windows-Installer bzw. das Android-Update gestartet wird.
- Bei einer Deinstallation unter Windows werden dein verschlüsselter Tresor und alle lokalen Backups unter `%LocalAppData%\PasswortTresor` aus Sicherheitsgründen **niemals automatisch gelöscht**.

## Sicherheit & Datenschutz
- **Kein zentraler Passwort-Server:** Dein Tresor liegt lokal als `.ptvault`-Datei vor (mit 10 lokalen Rolling-Backups) und kann optional über deinen eigenen OneDrive-AppFolder synchronisiert werden.
- **256-Bit-Secret-Key:** Wird beim Einrichten als offline speicherbares Notfall-Kit (inkl. QR-Code) erzeugt und **niemals** in die Cloud übertragen.

## Fehler melden oder Feature vorschlagen
- **Direkt in der App:**
  - Windows 11: Taste **`F11`** drücken oder Button *Feedback (F11)*
  - Android: Screenshot machen (Snackbar), Schütteln (optional), App-Icon lange drücken (*Bug / Idee melden*) oder über *Einstellungen → Feedback*
- **Oder direkt hier auf GitHub:** [Neues Issue erstellen](https://github.com/Tollator/passworttresor-releases/issues/new/choose)
