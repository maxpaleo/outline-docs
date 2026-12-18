---
title: Edit code files on Mac
description: Open and edit code, configuration, and data files in Outline for macOS, and preview HTML as you work.
---
Outline for macOS lets you open and edit code, configuration, and data files right from your Space sidebar. You can make a quick change to a Python script, update a CSV, or edit and preview an HTML page in the same Space.

## Edit a file

Select a file in the sidebar and start typing. Line numbers run down the left side. For supported formats, the editor highlights syntax, lets you fold sections of code, and marks problems as you type. Use **Edit → Find** to search the open file or **Edit → Replace** to update matching text.

Ordinary code files save automatically. Press **⌘S** to save right away. You can still save a work in progress when the editor marks a syntax error.

Open the file’s **…** menu and choose **Format code** to tidy up HTML, JSON, JavaScript, TypeScript, or CSS. To format these files when you press **⌘S**, turn on **Settings → General → Format on save**. Background autosaves keep your formatting as typed.

<!-- outline:block id="img_cbd0465a-e6a" type="image" version="1" assetId="Attachments/Screenshot 2026-12-18 at 12.23.04 AM.png" src="Attachments/Screenshot 2026-12-18 at 12.23.04 AM.png" alt="Screenshot 2026-12-18 at 12.23.04 AM.png" -->
![Screenshot 2026-12-18 at 12.23.04 AM.png](<Attachments/Screenshot 2026-12-18 at 12.23.04 AM.png>)
<!-- /outline:block -->

## Edit Space configuration

Each Space has a protected configuration file at `.outline/space.json`. To find it, choose **Show Hidden Items** from the **Settings** menu at the bottom of the sidebar. Then open the `.outline` folder and select `space.json`.

Changes to this file stay in a draft until you click **Save changes** or press **⌘S**. Outline checks both the JSON syntax and the Space settings. If a change fails validation, the editor shows what to fix and keeps your draft. The last saved configuration stays in place.

See [Configure a Space with space.json](</docs/v0/advanced/configuration>) for available settings and help with fixing an invalid configuration.

<!-- outline:block id="img_ebf9369d-47f" type="image" version="1" assetId="Attachments/Screenshot 2026-12-18 at 12.21.40 AM.png" src="Attachments/Screenshot 2026-12-18 at 12.21.40 AM.png" alt="Screenshot 2026-12-18 at 12.21.40 AM.png" -->
![Screenshot 2026-12-18 at 12.21.40 AM.png](<Attachments/Screenshot 2026-12-18 at 12.21.40 AM.png>)
<!-- /outline:block -->

## Preview HTML

HTML files open in **Preview**. Select **Source** to edit the HTML, then switch back to **Preview** to see how it looks. For example, change a heading in Source and check the new text in Preview.

Outline shows a static preview. If you see **Omitted content**, Outline skipped something it can’t display in the preview, such as a script or a remote resource. The content is still in the source file.

<!-- outline:block id="tbl_c26f230f-390e-43" type="table" version="2" -->
```outline-config
title: Supported file types
columns:
  - id: file_type
    dataType: text
    inputType: text
  - id: extensions
    dataType: text
    inputType: text
  - id: opens_in
    dataType: text
    inputType: text
```

| File type | Extensions | Opens in |
| --- | --- | --- |
| Markdown notes | `.md`, `.markdown` | Note editor |
| Excalidraw drawings | `.excalidraw` | Drawing editor |
| HTML | `.html`, `.htm` | Preview and Source |
| Plain text | `.txt` | Source editor |
| JavaScript and TypeScript | `.js`, `.ts`, `.jsx`, `.tsx` | Source editor |
| CSS | `.css` | Source editor |
| Python | `.py` | Source editor |
| Shell scripts | `.sh`, `.bash`, `.zsh` | Source editor |
| Rust | `.rs`, `.rust` | Source editor |
| SQL | `.sql` | Source editor |
| JSON and JSON variants | `.json`, `.jsonc`, `.jsonl`, `.ndjson` | Source editor |
| YAML | `.yaml`, `.yml` | Source editor |
| TOML and lockfiles | `.toml`, `.lock` | Source editor |
| XML and GPS tracks | `.xml`, `.gpx` | Source editor |
| Delimited data | `.csv`, `.tsv` | Source editor |
<!-- /outline:block -->

CSV and TSV open as text with inline checks. GPX opens as XML. Lockfiles with an unrecognized format open as plain text.

Source editing supports UTF-8 files up to 256 KiB. You can also open PDFs and supported images from the sidebar to preview them.