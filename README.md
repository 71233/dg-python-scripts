# DGpy — DG Python Scripts

A collection of workflow utilities for Autodesk Flame.

[Download the latest release](https://github.com/71233/dg-python-scripts/releases/latest)

[Download the latest common installer (v0.7.0)](https://github.com/71233/dg-python-scripts/releases/tag/installer-v0.7.0)

## Compatibility

- Target: Flame 2025.2 and 2026 releases using CPython 3.11.
- macOS: native smoke test completed for the rebuilt runtime.
- Rocky Linux: the installer supports Linux; native Flame validation is pending.
- Python 3.8 or newer is required for the standalone installer. The installed runtime requires Flame's compatible CPython 3.11.

## Installation

Download the core release ZIP, its matching SHA-256 file, and the [current standalone installer](https://github.com/71233/dg-python-scripts/releases/tag/installer-v0.7.0) into the same directory. Keep the filenames unchanged. The installer verifies the package before installation.

Close Flame before installing a new loader. From the download directory:

```sh
python3 dgpy_install.py --scope user check DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user install DGpy-v4.0.1.zip
```

Restart Flame. DGpy appears in the appropriate menus. Use **User** scope for a personal installation, which does not require changes to the Shared scope. To install for all users, use `--scope shared` with the appropriate permissions.

User takes priority over Shared. Known old DGpy Shared dispatchers can load the new User runtime without modification; coexistence with unknown or relocated legacy hooks needs verification.

## Maintenance

```sh
python3 dgpy_install.py --scope user status
python3 dgpy_install.py --scope user update DGpy-v4.0.2.zip  # example future release
python3 dgpy_install.py --scope user rollback 4.0.1
python3 dgpy_install.py --scope user uninstall --dry-run
python3 dgpy_install.py --scope user uninstall
```

For updates, select a strictly newer release ZIP. The Update item in the DGpy menu selects a local release package and updates only the active installation scope. A changed loader requires a restart. Rollback uses a previously cached compatible package.

Normal uninstall preserves the selected scope's preferences and add-ons. For complete, permanent removal, close Flame and preview the target first:

```sh
python3 dgpy_install.py --scope user uninstall --purge --dry-run
python3 dgpy_install.py --scope user uninstall --purge
```

Use `--scope shared` instead only when intentionally maintaining the Shared installation.

Installer v0.7.0+ also accepts separately distributed compatible add-on ZIPs for check/install/update. To roll back or uninstall an add-on only, specify `--addon ADDON_ID`. The core remains the default target for rollback/uninstall.

## Distribution

This repository contains distribution documentation and release assets, not the development source. The runtime is delivered primarily as CPython bytecode. The installer and minimal entry points remain readable Python. Lucide icon attribution is included in the release ZIP. Studio-specific add-ons are distributed separately.

On Flame 2025, v4.0.1 adapts native menu labels for UI compatibility. Existing custom shortcut assignments from v4.0.0 may need to be assigned again on Flame 2025; Flame 2026 retains its internal shortcut identifiers. Restart Flame after updating the loader.
