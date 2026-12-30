# DGpy 各ツールの使い方

[トップ](../../README.md) · [English](../tools.md) · [インストールガイド](installation.md)

Core v4.0.1のガイド。各ツールは選択内容・Flameバージョンに応じて表示される。Media Panelでは該当Clip/Sequence/Reelなどを選択して右クリック、Batch/ActionではSchematicのNodeを選択して右クリックする。Clipを対象とする機能はReel直下のClipも対象、Batchを対象とする機能はDesktop直下のBatch Groupも対象。Library/Folderを再帰的に展開する機能ではない。RenameやColorは対象そのものに作用する。

削除や編集を伴う機能はまず複製素材で試し、操作後の内容とFlame Consoleを確認する。

## メインメニュー DGpy

| ツール | 使い方 |
| --- | --- |
| About… | ロード中のDGpyのバージョンとスコープを確認する。 |
| Check Plugins Used | 現在のDesktopの公開されたTimeline FX/Batchノードに含まれるOpenFX/Sparksを一覧化してコピーできる。すべての依存関係やライセンス確認ではなく、内部FX・別Library等は含まれない場合がある。Node取得時にBatchが開く場合がある。 |
| Delete Archive TOC | アーカイブを閉じた状態で実行。確認後、認識できるローカルArchive TOCメタデータ（/opt/Autodesk/archive）を**完全削除**する。破損アーカイブの復旧にTOCが役立つ場合があるため慎重に使用する。アーカイブ素材の削除機能ではない。 |
| Preferences… | 設定画面（General / Appearance / Performance）。現バージョンは枠組みのみで変更可能な設定はまだない。 |
| Reload | インストール済みランタイムとアドオンを読み直す。ダウンロードや新規ローダーの反映ではない。 |
| Update | 照合済みの新Core ZIPを指定してロード中スコープを更新。[更新手順](installation.md#5-アップデート)。 |

## Rename

**Media Panel / Timeline / Batch / Action → DGpy: Rename**

名前を持つオブジェクトを選択し、Templateにルールを入力する。Previewには代表1件の新しい名前、ステータスには対象数が表示される。Helpを開いてテンプレートをクリックするとカーソル位置に挿入できる。RenameまたはEnterで実行、CancelまたはEscでキャンセル。

元の名前が `shot_old_temp`、日付が2026-12-30の場合：

| Template | 結果 |
| --- | --- |
| `{name}_check` | shot_old_temp_check |
| `{date}_{name}` | 20261230_shot_old_temp |
| `{date:%Y-%m-%d}_{name}` | 2026-12-30_shot_old_temp |
| `{name:old,new}` | shot_new_temp |
| `{name:old,new;_temp,}` | shot_new |
| `shot_{index:03d}` | shot_001、shot_002、shot_003 |
| `shot_{index:03d,3,2}` | shot_003、shot_005、shot_007 |
| `shot_{index:03d,7,-2}` | shot_007、shot_005、shot_003 |

日付は標準YYYYMMDD、%Y/%y/%m/%dなどstrftime指定が可能。indexの指定は「書式,開始値,増分」、標準は1開始・1増加、負数増分や0も指定可能。順序はFlameが返す選択順（クリックした順とは限らない）。置換は左から順に適用、置換先を空にすると削除。波括弧は二重にすると文字として扱われ、置換内のカンマ・セミコロン・バックスラッシュはバックスラッシュでエスケープする。空や重複をDGpy側では禁止しないが、Flameが拒否することはある。

## Color

**Media Panel / Timeline / Batch / Action → DGpy: Color**

選択対象に16色のパレットから色を適用する。Clearで対応するカラー情報を解除、Cancelで中止する。画像・グレーディングの色は変えず、整理用の色やSchematicカラーのみ変更する。対応しない対象はスキップ。

## Media Panel > DGpy: Clip

| ツール | 操作・結果 |
| --- | --- |
| Go To > First Frame / Last Frame | 選択Clip/Reelの各クリップの先頭／末尾フレームへ移動。 |
| Go To > In Mark / Out Mark | 各クリップの既存In/Outマークへ移動。未設定はスキップ。 |
| Go To > Frame… | 相対フレームを入力。1=先頭、-1=末尾、-2=末尾の1つ前。0は無効。負数が範囲外なら該当Clipをスキップ。マークやTCは変更しない。 |
| Set Start Frame to 1 | ClipのStart Frameを1に設定。元のSource/Record TCをリセットする機能ではない。 |
| Create Batch Group | 各Clipから新規Batch Groupを作成。素材コピー、Renderノード、尺・利用可能なメタデータ（Segment情報は先頭）を設定。Front接続、Matteは未接続。元素材を移動せずレンダーは自動開始しない。 |
| Resize All Clips | 新規rsz Batchに素材ごとのResize/Renderを作り、rsz_masterにMimic Linkする。masterを調整し全素材への反映・出力範囲を確認してからレンダーする。元素材は変更しない。 |

## Media Panel > DGpy: Sequence

Clip/SequenceまたはReelを選択する。必要な操作はTimelineに切り替えて実行する。

| ツール | 操作・結果 |
| --- | --- |
| Set Top Track as Primary | 現PrimaryのVersion内で最上位Video TrackをPrimaryに指定。 |
| Only Primary Track | 現Primaryのみ残し、他Versionを含む他のVideo Trackを確認後削除。Audioは維持。 |
| Only Top Track | 現PrimaryのVersion内の最上位Video Trackのみ残し、他のVideo Trackを確認後削除。Audioは維持。 |
| Cutout First Frame / Cutout Last Frame | 先頭／末尾の1FをCutしてExtract（Audio含む）。短尺・非対応はスキップ。Extractに失敗した場合は途中のCutが残る場合があるので結果確認が必要。 |
| Add Markers for Cutdata | 選択Clipを最初に選択されたClipのReel Group内のCutdata Reelへコピー。最下位Video TrackのトランジションRecord時刻マイナス1Fにマーカーを付ける。 |
| Create Cutdata from Markers | Cutdata Reelのマーカー付きClipまたはReelを選択。マーカーごとに対象Segment由来のClipを生成、最上位Videoを残しAudioとSequenceマーカーを削除。各出力の検証後に対象元Clipを置き換える。失敗時は元Clip/途中結果を残す。 |
| Delete All Markers | 確認後、Sequenceレベルの全マーカーを削除。Segmentマーカーは対象外。 |

**Cutdataの流れ**：コピーしたSequenceを選択 → Add Markers for Cutdata → Cutdata Reelのマーカー位置を確認 → 対象ClipまたはReelを選択 → Create Cutdata from Markers → 各出力の開始位置・尺・画像内容を確認する。

## Media Panel > DGpy: Audio

| ツール | 操作・結果 |
| --- | --- |
| Lock Audio Tracks / Unlock Audio Tracks | 選択Clip/Sequence内のAudio Channelを全てロック／解除。 |
| Keep Audio 1–2 / Keep Audio 3–4 | 指定チャンネルペアを残し、確認後ほかのトラックを削除。チャンネル番号はFlameのトラック・チャンネル順。該当ペアが存在しない／トラックを分割する必要がある場合はスキップ。 |
| Delete Muted Audio Tracks | Mute状態のトラックを確認後削除。音声信号の無音判定ではない。 |
| Delete All Audio Tracks | 確認後、Audio Trackを全削除。ソースファイルやVideo Trackは削除しない。 |

## DGpy: Segment

**Media PanelのClip/Reel選択、またはTimelineの選択Segment**に対する処理。

| ツール | 操作・結果 |
| --- | --- |
| Color Timewarp Segments | Timewarpを持つSegmentにDGpyの赤を適用。Timewarp処理自体は変更しない。 |
| Fix Action | 認識できるImport ConformのActionを整理。既存TransformやKeyを維持し不要なActionNodeを削除する。Actionのない対応Segmentには確認後追加する。 |
| Adjust Action | 素材をFull HD（1920×1080・正方画素）基準に正規化してから取り込んだTransformを適用する構成に整える。Sequence解像度は変えない。 |
| Toggle CE / LB | 既存の認識可能な正規化ステージのCE（画面を埋めてクロップ）／LB（全体を収めるレターボックス）を切替。Action追加や無関係なTransform変更は行わない。 |

Action系はLinked/Unlinkedの認識可能な単純Conform構成に限定される。任意のActionグラフを整理するツールではない。複数Actionや未対応構成はスキップする場合がある。コピーで位置・スケール・アニメーション・Resize TLFX・レンダー結果を確認する。Adjust後のFixは仕様によりスキップされる場合がある。

## Media Panel > DGpy: Batch

| ツール | 操作・結果 |
| --- | --- |
| Open Batch | Batch GroupまたはDesktopを選択。閉じたBatch Groupを開くがMedia Panelで折りたたまれた表示を維持する。 |
| Save Setup | Batch GroupまたはDesktopを選択し保存先フォルダを指定。初期選択は可能な場合プロジェクトのSetupフォルダ。Desktop名と時刻のサブフォルダへネイティブ.batchと付随ファイルを保存する。素材の埋め込みはなくアーカイブ作成ではない。 |

## レンダー（Media Panel直下）

- **DGpy: Render Sequence**：選択Clip/Sequence/Reelの全FXをForeground・Full Resolutionで順次レンダー。
- **DGpy: Batch Render**：選択Batch Group/Desktopの有効なRender/Write FileをForegroundで順次レンダー。出力ノードなしはスキップ、失敗や拒否で後続を停止。既存の出力設定は変更しない。
- **DGpy: Render Sequence Reel**：ショートカット専用。現DesktopのSequenceタイプReel内のClipをレンダーする。

追加のレンダー確認はないので、実行前に出力範囲・パス・上書き／バージョン設定を確認する。Flameのリクエスト受理は全フレーム出力完了の保証ではない。

## Batch > DGpy: Node

Batch Schematicで対象Nodeを選択する。

| ツール | 操作・結果 |
| --- | --- |
| Reset Position | 全選択Nodeのアンカーを(0,0)に移動。複数Nodeは重なる。 |
| Snap to Grid | 50単位のグリッドにNodeを揃える。 |
| Comp CG Clips | Clip Nodeを選択して実行すると自然な名前順（A1、A2、A10）に1つずつMediaを接続したActionを作成。認識できるMatte出力は接続、Backgroundは未接続。既存の接続や素材を変更しない。レイヤー順・Alphaを確認する。 |
| Move Up / Move Down / Move Left / Move Right | ショートカット専用。グリッドに合わせ、指定方向に50単位移動。 |

## DGpy > Window > Align

メインメニューからAlignパネルを開き、Batchで対象Nodeを選択する。パネルは閉じるまで常駐し、ボタンを押すたび現在の選択に作用する。左から：

1. Align Vertically (same X)：縦一列に揃える。
2. Align Horizontally (same Y)：横一列に揃える。
3. Distribute Horizontally：横方向に等間隔配置する。
4. Distribute Vertically：縦方向に等間隔配置する。

整列は2個以上、等間隔は3個以上かつ位置に幅が必要。Nodeのアンカー位置を基準にするため実際の外形や重なりを考慮した配置ではない。等間隔は両端のアンカー位置を維持する。

## ショートカット設定

FlameのKeyboard ShortcutsエディタでDGpyのカスタムアクションを割り当てる。Render Sequence ReelとMove U/D/L/Rはメニューには表示しない。ホストによって表示分類・割当可否が異なる。2025のv4.0.1ではメニュー名互換修正のため既存のDGpyショートカットを再割当する必要がある場合がある。実行前には対象コンテキストと選択を確認する。
