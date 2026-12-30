# DGpy tool reference

[Home](../README.md) · [日本語](ja/tools.md) · [Installation](installation.md)

This guide covers Core v4.0.1. The names below are the English labels displayed in Flame. Select the relevant objects, then right-click in the indicated context. Menu visibility depends on eligible objects and host capabilities. Selecting a Reel expands its direct clips for clip-based tools; selecting a Desktop expands its direct Batch Groups for Batch-based tools. A Library or Folder is not recursively expanded. Other tools such as Rename and Color act on the selected objects themselves.

Use duplicate clips, sequences, or Batch setups when trying editing or deletion commands. Check Flame's console and output after any operation, especially partial success or render cancellation.

## Main menu

| Tool | How to use |
| --- | --- |
| About… | Check the loaded DGpy version and installation scope. |
| Check Plugins Used | Inspect OpenFX/Sparks used in the current Desktop's exposed Timeline FX and Batch nodes. Copy the results if needed. It is an inventory, not a license/dependency or compatibility check; nested effects, other libraries and unexposed nodes may be missed. Reading nodes may implicitly open a Batch Group. |
| Delete Archive TOC | Close active archives first. Inspect the confirmation and delete recognized local archive TOC metadata (/opt/Autodesk/archive) only if you intend to remove it. **Permanent deletion**; TOCs may help recover damaged archives. This is not an archive-media deletion tool. |
| Preferences… | Opens the preference window. General, Appearance and Performance are placeholders in this version; there are no editable settings yet. |
| Reload | Refresh the selected installed runtime and registered add-ons. Does not download a release or rescan a changed loader. |
| Update | Select a verified newer local Core ZIP; see [maintenance](installation.md#5-update). |

## Rename

**Context:** Media Panel, Timeline, Batch, Action → **DGpy: Rename**.

Select nameable objects. Enter a Template; Preview shows the resulting name of a representative object, not all targets. Help lists insertable templates. Click a preset to insert it at the cursor. The status line shows the target count. Press Rename or Enter to apply; Cancel or Escape cancels.

Examples (source name `shot_old_temp`, example date 2026-12-30):

| Template | Result |
| --- | --- |
| `{name}_check` | shot_old_temp_check |
| `{date}_{name}` | 20261230_shot_old_temp |
| `{date:%Y-%m-%d}_{name}` | 2026-12-30_shot_old_temp |
| `{name:old,new}` | shot_new_temp |
| `{name:old,new;_temp,}` | shot_new |
| `shot_{index:03d}` | shot_001, shot_002, shot_003 |
| `shot_{index:03d,3,2}` | shot_003, shot_005, shot_007 |
| `shot_{index:03d,7,-2}` | shot_007, shot_005, shot_003 |

Date defaults to YYYYMMDD; custom formats use strftime (e.g. %Y, %y, %m, %d). Index accepts format, start, step (default start=1, step=1). The step can be negative or zero. The order is the order supplied by Flame, not necessarily mouse-click order. With `{name:find,replace;find,replace}`, replacements run left to right; leave the replacement empty to remove text. Use double braces for literal braces, and backslash to escape commas, semicolons and backslashes in replacement pairs. Duplicate/empty names are not forbidden by DGpy; the host may still reject a name.

## Color

**Context:** Media Panel, Timeline, Batch, Action → **DGpy: Color**.

Select supported objects, choose one of the 16 palette swatches to apply a label/schematic color, or **Clear** to remove color coding when supported. Cancel makes no change. This affects organization, not image pixels or color grading. Unsupported objects are skipped, not recursively expanded.

## Media Panel > DGpy: Clip

| Tool | Select / action |
| --- | --- |
| Go To > First Frame / Last Frame | Select clips or reels; move each clip's playhead to its first/last full frame. |
| Go To > In Mark / Out Mark | Move to the corresponding existing mark; clips without the mark are skipped. |
| Go To > Frame… | Enter a relative 1-based frame: 1 is first, -1 is last, -2 is one before last. Zero is invalid. Out-of-range negative offsets are skipped per clip. Marks and timecode are unchanged. |
| Set Start Frame to 1 | Set each selected clip's start frame to 1; does not reset its source or record timecode. |
| Create Batch Group | Make one new Batch Group per selected clip, with copied source, Render node, corresponding duration and available metadata. First segment supplies segment-specific metadata. Source is connected to Render Front; Matte stays unconnected. Original clips are not moved; no render starts. |
| Resize All Clips | Create one new `rsz` Batch with a master Resize (`rsz_master`) and a Mimic-linked Resize/Render branch per clip. Adjust the master, verify propagation and output ranges, then render manually. Original clips remain untouched. |

## Media Panel > DGpy: Sequence

Select clips/sequences or their reels. These actions switch to the Timeline when required.

| Tool | What happens |
| --- | --- |
| Set Top Track as Primary | Set the top video track in the current primary track's version as Primary. |
| Only Primary Track | Keep the current primary video track; delete the other video tracks across versions after confirmation. Audio remains. |
| Only Top Track | Keep the top video track of the primary's version; delete other video tracks across versions after confirmation. Audio remains. |
| Cutout First Frame / Cutout Last Frame | Cut and extract exactly one frame from the selected sequence edge, including audio. Short/unsupported clips are skipped. Verify the result; a partial cut may remain if extraction fails. |
| Add Markers for Cutdata | Copy selected clips to a reel named Cutdata in the first selected clip's Reel Group, adding markers at bottom-track transition record times minus one frame. |
| Create Cutdata from Markers | Select marked clips or the Cutdata reel. Confirm creation of one output per marker; each output is based on the containing segment, keeps top video and removes audio/sequence markers. Only replaces each marked source after verification; failures retain the source/partial work for inspection. |
| Delete All Markers | Delete sequence-level markers after confirmation; not segment markers. |

**Cutdata workflow:** Duplicate your source sequence, choose Add Markers for Cutdata, inspect the generated Cutdata reel and marker positions, then select those marked clips and choose Create Cutdata from Markers. Review each output's start, duration and image content. This tool is intended for the described cut workflow, not arbitrary transition compositing.

## Media Panel > DGpy: Audio

| Tool | What happens |
| --- | --- |
| Lock Audio Tracks / Unlock Audio Tracks | Lock or unlock all audio channels in selected clips/sequences. |
| Keep Audio 1–2 / Keep Audio 3–4 | Keep the specified channel pair and delete other whole tracks after confirmation. Channel numbers follow native track/channel order; a pair that would split a track or is unavailable is skipped. |
| Delete Muted Audio Tracks | Delete tracks marked muted after confirmation. Does not analyze signal silence. |
| Delete All Audio Tracks | Delete all audio tracks after confirmation. Does not delete source files or video tracks. |

## DGpy: Segment

**Context:** Media Panel (selected clips/reels) or Timeline (selected segments). Multiple selections are supported.

| Tool | What happens |
| --- | --- |
| Color Timewarp Segments | Apply DGpy red color coding to segments that have a Timewarp effect. Does not change Timewarp parameters. |
| Fix Action | Clean a recognized imported conform Action, preserving its transform channels and keys while removing unnecessary Action nodes. Creates an Action for eligible segments without one, after confirmation. |
| Adjust Action | Rebuild the recognized Action to normalize source to a Full HD 1920×1080 square-pixel reference before applying the imported transform. The sequence resolution stays unchanged. |
| Toggle CE / LB | Switch an existing recognized normalization stage between CE (fill/crop) and LB (fit/letterbox), without changing unrelated transforms; does not add a new Action. |

These are conform helpers for recognized simple scenes, including linked/unlinked material and Full HD normalization, not general-purpose Action graph optimizers. Multiple Actions or unsupported scene patterns may be skipped. Confirm on a copy and inspect framing, scale, animation, Resize effects and render result. Fix after Adjust may be a deliberate skip.

## Media Panel > DGpy: Batch

| Tool | Select / action |
| --- | --- |
| Open Batch | Select Batch Groups or Desktops; load closed groups while keeping their Media Panel display collapsed. Already-open groups are skipped. |
| Save Setup | Select Batch Groups or Desktops; choose an output folder (project setup path is preferred when known). Creates a time-stamped Desktop folder with native .batch setups and any native sidecars. Media is referenced, not embedded; this is not an archive or media backup. |

## Render commands

**Context:** Media Panel; direct right-click commands.

- **DGpy: Render Sequence:** select clips, sequences or reels; render all effects at Full Resolution in Foreground, in sequence.
- **DGpy: Batch Render:** select Batch Groups or Desktops. Renders each group in Foreground using its existing active Render / Write File nodes, settings and destinations. Groups without active outputs are skipped. An error/refusal stops the remaining queue.
- **DGpy: Render Sequence Reel:** shortcut-only. Renders clips in Sequence-type reels of the current Desktop, not ordinary reels or Batch Groups.

Check output paths, ranges and overwrite/version behavior before launching. There is no extra render confirmation or automatic retry. A render request accepted by Flame is not an independent proof that all expected frames/files completed.

## Batch > DGpy: Node

Select nodes in the Batch schematic.

| Tool | What happens |
| --- | --- |
| Reset Position | Set selected node anchors to (0,0); multiple nodes overlap, intentionally. |
| Snap to Grid | Snap each selected node to a 50-unit schematic grid. |
| Comp CG Clips | Select Clip nodes; create an Action with a Media per selected clip, sorted by natural clip-node name (A1, A2, A10). Connect recognized matte outputs where available. Leave the Background unconnected and existing connections unchanged. Inspect layer order and alpha. |
| Move Up / Move Down / Move Left / Move Right | Shortcut-only; snap then move selected nodes one grid unit in the specified direction. |

These commands change schematic positions or create an Action; they do not change the original source pixels.

## DGpy > Window > Align

Open the persistent panel from the main menu, switch to Batch and select nodes. The panel remains open while you work. Each button uses the currently selected nodes:

1. **Align Vertically (same X):** align on a vertical line.
2. **Align Horizontally (same Y):** align on a horizontal line.
3. **Distribute Horizontally:** equal spacing along X.
4. **Distribute Vertically:** equal spacing along Y.

Alignment needs at least two nodes; distribution needs at least three and a nonzero span. The algorithm uses node anchors, not visual bounding boxes; spacing does not prevent overlaps. Distribution preserves the end anchors. Close the panel with its window close button.

## Keyboard shortcuts

Use Flame's Keyboard Shortcuts editor to assign the DGpy custom actions where available. Render Sequence Reel and Move Up/Down/Left/Right are deliberately hidden from right-click menus. The exact editor grouping/availability depends on the host. Flame 2025 v4.0.1 label compatibility may require reassigning previously configured DGpy shortcuts. Always check the working context and selection before using shortcuts.
