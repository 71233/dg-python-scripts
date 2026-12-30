# DGpyのインストール・更新・削除

[トップ](../../README.md) · [English](../installation.md) · [ツールの使い方](tools.md)

## 1. 動作環境

- Flame 2025.2 / 2026（CPython 3.11互換）、macOS / Rocky Linuxを対象。
- 単体インストーラーはPython 3.8以上が必要。追加ライブラリは不要。
- Flame 2025/2026の実機でメニュー表示を確認済み。Linuxのインストーラー経路も検証済みだが、全機能・全ショートカットの全環境での動作を保証するものではない。

## 2. ファイルのダウンロード

公式GitHubのReleaseページの **Assets** から次の4ファイルを同じフォルダへ保存する（v4.0.1の例）。

| 配布ページ | ファイル |
| --- | --- |
| [DGpy Core 最新版](https://github.com/71233/dg-python-scripts/releases/latest) | DGpy-v4.0.1.zip / DGpy-v4.0.1.zip.sha256 |
| [共通インストーラー v0.7.0](https://github.com/71233/dg-python-scripts/releases/tag/installer-v0.7.0) | dgpy_install.py / dgpy_install.py.sha256 |

GitHubが自動生成するSource code (zip/tar.gz)はインストール用ではない。ファイル名は変えず、Core ZIPは解凍しない。実際に取得したバージョンに合わせて以下のコマンドのファイル名を置き換える。

MacのTerminalまたはLinuxのシェルを開き、ダウンロード先に移動する。Downloadsに保存した場合：

```sh
cd ~/Downloads
python3 --version
```

Pythonが3.8未満の場合はシステムPythonを置き換えず、利用可能な3.8以上のPythonをフルパスで指定する（Flame同梱Pythonは `/opt/Autodesk/python/<インストール済みバージョン>/bin/` にある場合がある）。実際のパス・バージョンを確認すること。インストーラーとFlame内Pythonのバージョンは同一である必要はない。

### SHA-256照合

インストーラーを実行する前に、両ファイルの整合性を確認する。

macOS：
```sh
shasum -a 256 -c dgpy_install.py.sha256
shasum -a 256 -c DGpy-v4.0.1.zip.sha256
```

Rocky Linux：
```sh
sha256sum -c dgpy_install.py.sha256
sha256sum -c DGpy-v4.0.1.zip.sha256
```

どちらもOKであること。不一致の場合は実行せず、公式Releaseから再ダウンロードする。SHA-256はファイルの整合性確認であって配布元の認証を代替するものではない。

## 3. インストール先を選ぶ

| スコープ | 対象 | 保存先 |
| --- | --- | --- |
| User（推奨） | 現在のOSユーザーのみ | Mac: `~/Library/Preferences/Autodesk/flame` / Linux: `~/flame` |
| Shared | マシン共通（個別User版がある場合を除く） | `/opt/Autodesk/shared` |

User版がShared版より優先される（バージョンの大小は無関係）。Userだけのインストールで共有領域への変更は不要。Sharedは管理権限を持つ担当者が使用する。プロジェクト単位のインストールは非対応。

## 4. 初回インストール

Flameの作業を保存して終了し、次の順に実行する。checkは書き込みを行わない。

```sh
python3 dgpy_install.py --scope user check DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user install DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user status
```

Sharedへ入れる場合だけ、すべてのコマンドを `--scope shared` に変更する。

Flameを起動して **DGpy > About** を開き、ロード中のバージョンとスコープを確認する。まず検証用クリップで [Rename](tools.md#rename) などを試す。

## 5. アップデート

新しいバージョンのCore ZIPとSHA-256を取得し、手順2で照合する。共通インストーラーも更新されていれば取得する。Updateはインストール済みのスコープへの新しいバージョンのみ対応。

**Flameから：**

1. DGpy > Aboutで現在のロード版・スコープを確認。
2. **DGpy > Update** を選択し、照合済みZIPを指定（隣にSHA-256ファイルが必要）。
3. ローダーに変更がなければ自動Reload、変更があれば案内に従ってFlameを再起動。
4. Aboutで新しいバージョンを確認。

自動ダウンロードではない。ロード中のCoreのスコープだけが更新される。別配布アドオンの更新は別途行う。

**ターミナルから：** Flameを終了し、次を実行する（v4.0.0からv4.0.1に更新する例。v4.0.1を利用中なら、次の正式版を待ち、取得したZIP名に置き換える）。

```sh
python3 dgpy_install.py --scope user check DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user update DGpy-v4.0.1.zip
python3 dgpy_install.py --scope user status
```

Flameを再起動してAboutを確認。ローダーが変わらない更新ならDGpy > Reloadでも読み直せる。新規・更新されたローダーは再起動が必要。Sharedを更新してもUser版は優先されたまま。

## 6. 以前のバージョンに戻す（Rollback）

Flameを終了し、statusでキャッシュ済みパッケージを確認して、互換性のある以前のバージョンを指定する。例：新しい版から4.0.1へ戻す。

```sh
python3 dgpy_install.py --scope user status
python3 dgpy_install.py --scope user rollback 4.0.1
```

未キャッシュなら、該当する旧版ZIPを公式配布元から取得・照合し、`install <ZIP> --allow-downgrade` を使用する。古い非互換ローダーへのダウングレードは拒否される。再起動してAboutで確認する。

## 7. アンインストール

Flameを終了し、インストール時のスコープを明示する。先にdry-runで対象を確認する。

```sh
python3 dgpy_install.py --scope user uninstall --dry-run
python3 dgpy_install.py --scope user uninstall
```

通常削除では検証済みCoreとローダーを削除し、設定・アドオン・他のFlameファイルを残す。改変／未検証ファイルが残ることがある。User版を削除すると、再起動後にShared版が表示される場合がある。

**完全削除（設定・アドオン・キャッシュも削除）**：残したい設定をバックアップしてから実施する。元に戻せないので、必ずdry-runの削除対象を確認する。

```sh
python3 dgpy_install.py --scope user uninstall --purge --dry-run
python3 dgpy_install.py --scope user uninstall --purge
```

他スコープやFlameの親ディレクトリ、無関係なPython Hookは削除しない。Shared purgeで個別User設定を削除することはない。不完全・改変インストールで拒否された場合は、該当する信頼済みパッケージを復元してから再試行する。Flameディレクトリ全体を手動削除しない。

## 8. 別配布のアドオン

互換性のあるアドオンZIPは共通インストーラーv0.7.0以降で、使用するCoreと同じスコープにインストールする。check/install/updateはアドオンZIPを直接指定する。statusで登録状況を確認できる。アドオン単体のRollbackは `rollback <version> --addon <id>`、削除確認は `uninstall --addon <id> --dry-run`。--addonを省略するとCoreが対象になる。アドオン変更後はReloadする。

## トラブル時

| 状況 | 確認すること |
| --- | --- |
| DGpyが表示されない | 再起動、Flameバージョン、status、Flame Consoleのロードエラーを確認。 |
| Aboutが古いバージョン | User/Sharedそれぞれstatusを確認。User優先。ローダー変更後は再起動。 |
| 2025のメニュー名・ショートカットが変わった | v4.0.1の互換処理による。古いショートカットは再割当が必要な場合がある。 |
| SHA/manifestエラー | ZIPとsidecarを照合し直す。検証を回避しない。 |
| 権限／旧Hookのエラー | 対象スコープと権限を確認。未知の旧版Hookは管理者と確認し、無関係なHookを上書きしない。 |
| Updateできない | 対象スコープにCoreがあるか、新しいバージョンか確認。中断時はstatusを調べ信頼済みの対応版を再インストール。 |
| 一部の機能が出ない | 対象オブジェクトとコンテキストを確認。ショートカット専用機能あり。[ツール一覧](tools.md)を参照。 |

不具合報告にはDGpy Aboutのバージョン・スコープ、Flame版、OS、実行した操作、期待結果・実際の結果・エラーを記録する。認証情報、案件素材や非公開パスは含めない。
