# FeryNex PHP LaunchCheck

A Windows desktop diagnostic tool for PHP projects. It checks the local PHP CLI, PHP extensions required by `composer.json`, Composer project files, common entry points, `.env` key-name consistency, framework signatures and PHP syntax without executing project scripts.

## Current implementation

- Local PHP executable discovery (PATH, XAMPP, Laragon, or manual selection).
- PHP version and extension discovery.
- `composer.json` JSON validation, `composer.lock` and `vendor/autoload.php` checks.
- Required `ext-*` checks from Composer metadata.
- Basic Laravel, Symfony and WordPress signature detection.
- Conventional entry point checks.
- `.env.example` vs `.env` key-name comparison. Values are not logged or sent.
- PHP syntax lint using `php -n -l`; project PHP files are not executed.
- Local JSON, TXT and HTML report export.
- Optional publication of an allow-listed summary to a LaunchCheck API.
- Public FastAPI server implementation in `server/app.py`.

The health score is a simple heuristic (15 points per FAIL and 5 per WARN). It is not a guarantee that an application is secure or will run correctly.

## Requirements

- Windows 10/11 x64
- Python 3.10+
- PHP CLI for PHP checks

## Run from source

```powershell
py -m venv .venv
.venv\Scripts\activate
py -m pip install -r requirements.txt
py main.py
```

Or run `run.bat`.

## Run tests

```powershell
py -m unittest discover -s tests -v
```

## Build Windows executable

```powershell
py -m pip install pyinstaller
py -m PyInstaller --noconfirm --clean --windowed --name FeryNexPHPLaunchCheck --collect-all PySide6 main.py
```

Then compile `installer/launchcheck.iss` with Inno Setup. The installer script expects PyInstaller output in `dist/FeryNexPHPLaunchCheck/`.

## Start the public API locally

```powershell
py -m pip install -r requirements-server.txt
py -m uvicorn server.app:app --host 127.0.0.1 --port 8000
```

Health endpoint: `http://127.0.0.1:8000/health`

For local testing, set the desktop app API URL to `http://127.0.0.1:8000`.

## Deploying publicly

Deploy the FastAPI app behind HTTPS on a VPS or managed hosting that supports Python ASGI apps. Configure persistent storage for `LAUNCHCHECK_DB_PATH`. Use a reverse proxy (for example, Caddy or Nginx) with TLS and set the desktop API URL to your actual domain, such as `https://launchcheck.ferynex.com`.

The domain in the desktop app is only a suggested address. It will not work until DNS, hosting, HTTPS and the API deployment have been configured.

The included server has a basic in-memory per-IP rate limit. For a real public service, add persistent rate limiting, monitoring, backups, abuse reporting, retention/deletion policy and operational security before announcing it publicly.

## Public report privacy

Publishing is opt-in and requires a confirmation dialog. The client sends only a sanitized summary: project label (generic by default), PHP version, aggregate counts and category totals. It does **not** send source code, absolute paths, filenames, detailed errors, `.env` values or local project paths. Public reports are visible to anyone who has the link.

## Important limitations

- This is an early 1.0 foundation, not a complete PHP compatibility or security scanner.
- Database connectivity is not tested yet. The tool does not read database passwords from project files.
- Framework recognition uses simple signatures and may not identify customized or less common installations.
- Composer dependencies are not installed or updated by LaunchCheck.
- PHP files are linted, not executed. This avoids running untrusted project code.
- The scan intentionally excludes common dependency/cache directories such as `vendor`, `node_modules`, `.git` and `storage`.
