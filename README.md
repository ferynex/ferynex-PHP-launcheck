# FeryNex PHP LaunchCheck

**Analyze your PHP project before you launch it.**

FeryNex PHP LaunchCheck is a desktop diagnostic tool designed to help developers inspect PHP projects, identify common issues, and evaluate project readiness before deployment.

It combines PHP environment detection, Composer validation, framework recognition, syntax checking, and static code analysis in one desktop application.

---

## ✨ Features

### PHP Environment
- Automatically detect PHP CLI from PATH.
- Discover PHP installations from XAMPP and Laragon.
- Manually select a PHP executable.
- Inspect PHP version and installed extensions.
- Check required PHP extensions against Composer metadata.

### Project Diagnostics
- Validate `composer.json`.
- Check `composer.lock` and `vendor/autoload.php`.
- Detect common Laravel, Symfony, and WordPress project structures.
- Inspect conventional application entry points.
- Compare `.env.example` and `.env` key names.
- Identify missing or inconsistent project configuration.

### Static Code Analysis
- PHP syntax validation using PHP CLI.
- AST-based PHP code inspection using PHP-Parser.
- Detect selected potentially dangerous code patterns.
- Inspect function and class declarations.
- Identify function calls and include statements.
- Report selected structural and compatibility issues.

**Safety:** PHP project scripts are not executed during analysis. Syntax checks use PHP's lint mode.

### Reports
- Export diagnostic reports as JSON.
- Export readable TXT reports.
- Generate HTML reports.
- Review findings and recommendations.

### Optional Online Reports
- Optionally publish a sanitized diagnostic summary.
- Requires user confirmation.
- Public reports can be viewed by anyone who has the report link.

---

## 📊 Health Score

LaunchCheck calculates a heuristic health score based on diagnostic findings.

Scoring rules:

| Finding | Score Deduction |
|---|---:|
| FAIL | 15 points |
| WARN | 5 points |
| PASS | 0 points |

The score is intended as a quick diagnostic indicator.

**Important:** A high score does not guarantee application security, compatibility, or successful deployment.

---

## 💻 System Requirements

### Prebuilt Applications
- Windows 10/11 (64-bit)
- Linux (64-bit)

PHP CLI is required for PHP-specific diagnostic checks.

### Running from Source
- Python 3.10+
- PHP CLI
- Project dependencies

---

## 🚀 Installation

Download the latest release from the GitHub Releases section.

Available distributions:

- Windows Installer (`.exe`)
- Linux Debian Package (`.deb`)
- Linux AppImage (`.AppImage`)

Choose the appropriate package for your operating system.

---

## 🛠️ Run from Source

Create and activate a virtual environment:

```powershell
py -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```powershell
py -m pip install -r requirements.txt
```

Start the application:

```powershell
py main.py
```

Alternatively, use:

```powershell
run.bat
```

---

## 🧪 Run Tests

```powershell
py -m unittest discover -s tests -v
```

---

## 📦 Build from Source

Install PyInstaller:

```powershell
py -m pip install pyinstaller
```

Build the Windows application:

```powershell
py -m PyInstaller --noconfirm --clean --windowed --onedir --name FeryNexPHPLaunchCheck --collect-all PySide6 --add-data "vendor;vendor" --icon icon.png main.py
```

The application is generated inside:

```text
dist/FeryNexPHPLaunchCheck/
```

The `vendor` directory containing PHP-Parser must also be included in the packaged application.

For Linux builds, use the Linux-specific PyInstaller build configuration.

---

## 🌐 Online API

LaunchCheck includes a FastAPI server implementation.

### Run Locally

Install server dependencies:

```powershell
py -m pip install -r requirements-server.txt
```

Start the API:

```powershell
py -m uvicorn server.app:app --host 127.0.0.1 --port 8000
```

Health endpoint:

```text
http://127.0.0.1:8000/health
```

For local testing, configure the desktop application's API address to:

```text
http://127.0.0.1:8000
```

### Public Deployment

A public deployment requires:

- A VPS or compatible ASGI hosting provider.
- HTTPS configuration.
- Persistent database storage.
- Reverse proxy configuration.
- Persistent rate limiting.
- Monitoring and backups.
- Abuse reporting and data retention policies.

The suggested API domain is not automatically configured or hosted.

---

## 🔒 Privacy & Security

LaunchCheck is designed to inspect PHP projects without executing their application code.

When publishing an online report:

- Publication is optional.
- User confirmation is required.
- Only an allow-listed diagnostic summary is transmitted.
- Source code is not uploaded.
- Absolute project paths are not transmitted.
- Filenames and detailed error messages are not transmitted.
- `.env` values are not transmitted.

Public reports are accessible to anyone who has their link.

---

## ⚠️ Limitations

LaunchCheck is an early-stage diagnostic tool, not a complete PHP security scanner.

Current limitations include:

- Database connectivity is not tested.
- Framework detection relies on recognizable project signatures.
- Composer dependencies are not installed or updated.
- PHP syntax validation does not guarantee runtime correctness.
- Static code analysis cannot detect every vulnerability.
- The health score is heuristic and should not be treated as a security rating.
- Common dependency and cache directories, including `vendor`, `node_modules`, `.git`, and `storage`, are excluded from project scanning.

---

## 🗺️ Project Status

| Version | Status |
|---|---|
| v1.0.0 | Released |
| v1.1.0 | Released |
| v1.2.0 | Planned |

Development is ongoing. Features and diagnostic capabilities may change between releases.

---

## 👨‍💻 Developer

**FeryNex**

Created and maintained by FeryNex.

---

## 📄 License

See the repository's LICENSE file for licensing information.
