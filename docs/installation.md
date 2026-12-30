# Installing and maintaining DGpy

[Home](../README.md) · [日本語](ja/installation.md) · [Tool reference](tools.md)

## 1. Requirements

| Component | Requirement |
| --- | --- |
| Flame runtime | Flame 2025.2 / 2026 with compatible CPython 3.11 |
| OS | macOS or Rocky Linux |
| Standalone installer | Python 3.8 or later; no extra Python packages required |
| Privileges | User installation needs no Shared changes; Shared installation needs write permission to the Shared directory |

Flame 2025 and 2026 menu display has been checked in native Flame. The Linux installer path has also been tested; not every function or shortcut has been verified on every platform/version. Earlier Flame releases or later incompatible Python ABIs are not supported by this package.

## 2. Download

From the official GitHub Release pages, save these four files in one folder. Keep the original filenames.

| Source | Assets (example: Core 4.0.1, Installer 0.7.0) |
| --- | --- |
| [Latest Core release](https://github.com/71233/dg-python-scripts/releases/latest) | `DGpy-v4.0.1.zip` and `DGpy-v4.0.1.zip.sha256` |
| [Common installer](https://github.com/71233/dg-python-scripts/releases/tag/installer-v0.7.0) | `dgpy_install.py` and `dgpy_install.py.sha256` |

Do not use the automatically generated Source code (zip) / (tar.gz) assets. Do not extract the DGpy package. The examples below use the named release; substitute the exact version you downloaded.

Open Terminal (macOS) or a shell (Linux) in that directory. For example, if all four files are in Downloads:

```sh
cd ~/Downloads
python3 --version
```

If your system Python is older than 3.8 (some Rocky installations use an older system Python), use an available compatible Python executable instead of `python3`. Flame may supply one under `/opt/Autodesk/python/<installed-version>/bin/`. Verify the executable's version; do not replace the system Python. The installer interpreter and Flame runtime interpreter do not need to be the same.

### Verify both downloads before execution

macOS:

```sh
shasum -a 256 -c dgpy_install.py.sha256
shasum -a 256 -c DGpy-v4.0.1.zip.sha256
```

Rocky Linux:

```sh
sha256sum -c dgpy_install.py.sha256
sha256sum -c DGpy-v4.0.1.zip.sha256
```

Both checks must report OK. If not, stop and download the exact matching files again. Checksums establish file integrity, not publisher identity; obtain them from the official repository. Check the installer version:

```sh
python3 dgpy_install.py --version
```

## 3. Choose an installation scope

| Scope | Who can use it | Directory |
| --- | --- | --- |
| User (recommended) | Your current OS account | macOS: `~/Library/Preferences/Autodesk/flame`; Linux: `~/flame` |
| Shared | All accounts on the workstation, unless they have their own User installation | `/opt/Autodesk/shared` |

User takes priority over Shared **regardless of version**. Installing DGpy for User never requires installing it for Shared first. Project-specific installation is not supported. The installer does not grant permissions, run sudo, or change the other scope.

## 4. Install

Save your Flame work and close Flame. Run the check command first; it validates the package and destination without installing.

```sh
python3 dgpy_install.py --scope user check DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user install DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user status
```

Use `--scope shared` instead of `--scope user` in **all** commands only if you intentionally want a Shared installation and have the necessary permissions.

Start Flame and choose **DGpy > About** to confirm the loaded version and scope. The functions are in the main or relevant right-click menus. Try [Rename](tools.md#rename) on a disposable clip first.

## 5. Update

Download the newer Core ZIP and its corresponding SHA-256 file. Also obtain the current common installer if it has changed. Verify the downloads as in step 2. Updates require an installed scope and a strictly newer Core version.

### Inside Flame

1. Choose **DGpy > About** and confirm the currently loaded scope.
2. Choose **DGpy > Update**, select the downloaded Core ZIP (the sidecar must be beside it).
3. Read Flame's result. If the loader is unchanged, DGpy reloads the runtime. If instructed to restart, save work and restart Flame.
4. Check **About** again.

Update always targets the active Core scope. It does not download automatically or update separate add-ons.

### From a terminal

Close Flame first. The example below updates v4.0.0 to v4.0.1. If you already have v4.0.1, wait for a newer version and replace the ZIP filename with the version you downloaded.

```sh
python3 dgpy_install.py --scope user check DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user update DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user status
```

Start Flame again. After installations with an unchanged hook, **DGpy > Reload** can refresh the installed runtime without a restart; new or changed hooks require restarting Flame. Close and reopen modeless panels if they need refreshing. Updating Shared will not override an existing User runtime.

## 6. Roll back to an earlier version

The installer retains verified packages in the selected scope. Close Flame, inspect status, then choose a compatible previously cached version. Example: return from a later release to v4.0.1.

```sh
python3 dgpy_install.py --scope user status
python3 dgpy_install.py --scope user rollback 4.0.1
```

If the desired package is not cached, download and verify the older compatible package, then use `install <ZIP> --allow-downgrade` in the intended scope. Restart and check About. Direct downgrades to old, incompatible loader protocols are refused.

## 7. Uninstall

Close Flame. Preview removal before proceeding; explicitly select the same scope you installed.

```sh
python3 dgpy_install.py --scope user uninstall --dry-run
python3 dgpy_install.py --scope user uninstall
```

Normal uninstall removes the verified Core installation and its hook, leaving preferences, add-ons, and unrelated Flame files alone. Unverified modified files may be retained. If there is a Shared installation, it may become visible again when you restart Flame.

For complete removal from the chosen scope, including settings, add-ons, and cached releases, use **purge**. This is **permanent**. Back up any settings you want to keep, preview, and review the listed paths carefully.

```sh
python3 dgpy_install.py --scope user uninstall --purge --dry-run
python3 dgpy_install.py --scope user uninstall --purge
```

Neither operation deletes the parent Flame directories, other scopes or unrelated Python hooks. Shared purge does not remove individual User preferences. If the installer refuses to remove an incomplete/modified active installation, restore it using the matching trusted package before retrying. Do not manually delete broad Flame directories.

## 8. Optional add-ons

Compatible separately distributed add-on ZIPs use the same common installer v0.7.0+ and must be installed in the same scope as the intended Core. Check/install/update accept the add-on ZIP directly. Status lists active add-ons; `rollback <version> --addon <id>` and `uninstall --addon <id> --dry-run` target only the specified add-on. Without `--addon`, rollback/uninstall target Core. Do not install untrusted add-ons. Reload DGpy after changing an add-on.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No DGpy menu | Restart Flame; confirm supported version, installer status for the intended scope and that Flame can access its Python hook location. See Flame's console for DGpy load errors. |
| Installed version differs from About | Run status with both `--scope user` and `--scope shared`. User takes priority. Restart after hook changes. |
| Menu label or shortcut changed | v4.0.1 adapts Flame 2025 menu labels. Reassign old custom shortcuts in Flame if necessary; 2026 keeps internal shortcut identifiers. |
| Checksum / manifest error | Keep original filenames; download matching ZIP and sidecar again. Do not bypass validation. |
| Permission or legacy-hook error | Verify the target scope and authorized account. Unknown or relocated legacy hooks may need administrator review; do not overwrite unrelated hooks. |
| Update rejected | Ensure active installation exists, downloaded version is newer, and package/sidecar match. If an update was interrupted, inspect status and reinstall the appropriate trusted package. |
| A particular tool is missing | Select a supported object in the documented context. Some commands are shortcut-only; see the [tool reference](tools.md). |

When reporting a problem, include DGpy About version/scope, Flame version, OS, exact command or menu, expected behavior, and sanitized error text. Never include credentials, project media, or private paths in a public report.
