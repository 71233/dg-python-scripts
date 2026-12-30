# DGpy — DG Python Scripts

Workflow utilities for Autodesk Flame: organize clips and nodes, prepare Batch Groups, edit timelines, and render multiple setups without repetitive manual work.

Autodesk Flame用のワークフローツール集。クリップ整理、Batch構築、タイムライン編集、連続レンダーなど、繰り返しの操作を効率化します。

## Download / ダウンロード

| Package | Download |
| --- | --- |
| DGpy Core | [Latest release](https://github.com/71233/dg-python-scripts/releases/latest) |
| Common installer | [Installer v0.7.0](https://github.com/71233/dg-python-scripts/releases/tag/installer-v0.7.0) |

Download the ZIP, Python installer, and both matching SHA-256 files from **Assets**. The automatically generated GitHub Source code ZIP is not an installable DGpy package.

## Guides / ガイド

| English | 日本語 |
| --- | --- |
| [Install, update, roll back and uninstall](docs/installation.md) | [インストール・更新・削除](docs/ja/installation.md) |
| [Tool reference and workflow examples](docs/tools.md) | [各ツールの使い方・操作例](docs/ja/tools.md) |

## Quick start

Target: Flame 2025.2 and 2026 using compatible CPython 3.11 on macOS and Rocky Linux. The standalone installer requires Python 3.8 or newer. See the installation guide for checksum verification, Linux interpreter selection, and compatibility notes.

For a personal installation, close Flame, open a terminal in the directory containing the verified files, and run (v4.0.1 example):

```sh
python3 dgpy_install.py --scope user check DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user install DGpy-v4.0.1.zip
```

Restart Flame and choose **DGpy > About**. Right-click a selected clip, sequence, or node to find the context tools.

個人で使用する場合は `--scope user` を推奨。共有領域への変更は不要です。詳細は[日本語インストールガイド](docs/ja/installation.md)をご覧ください。

## What's included

- **Organize:** Rename, Color, Go To, Set Start Frame to 1.
- **Batch:** Create Batch Group, Resize All Clips, Open Batch, Save Setup, Batch Render.
- **Schematic:** Align, Snap to Grid, Reset Position, Move shortcuts, Comp CG Clips.
- **Timeline:** sequence render, primary/only-track, cutouts, cutdata, markers, audio tracks, Timewarp marking and Action conform helpers.
- **Management:** About, Check Plugins Used, Preferences, Reload, Update and Delete Archive TOC.

Tools appear in relevant contexts and are subject to selection and version. Some operations edit or delete timeline elements; review the [tool reference](docs/tools.md) and work on a duplicate first.

## Distribution

This repository contains the user documentation and release assets, not the development source. The runtime is distributed primarily as CPython bytecode. The installer and minimal entry points are readable Python. Lucide icon attribution is included in the package. Optional add-ons are separate from Core.

DGpy is a separate workflow toolkit for Autodesk Flame; not an Autodesk product. See the release notes for version-specific changes.
