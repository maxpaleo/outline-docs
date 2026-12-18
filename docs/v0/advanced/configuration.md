---
title: "Configure a Space with space.json"
description: Understand and edit the advanced settings stored in a Space's configuration file.
updated: 2026-09-01T15:22:41.040Z
---
Every Space contains a `.outline/space.json` file. Outline uses this JSON file to identify the Space and store settings that travel with it.

For common settings, open the Space selector, open the submenu for your current Space, then choose **Space Settings**. Use `space.json` for options that are unavailable in Settings.

## Edit the file on Mac

1. Open the **Settings** menu at the bottom of the sidebar and choose **Show Hidden Items**.
2. Open the `.outline` folder in the sidebar and select `space.json`.
3. Change the settings you need. Click **Save changes** or press **⌘S** to apply them.

Outline checks that the file is valid JSON and that the settings are valid for the Space. If there’s a problem, fix the issues shown in the editor and try saving again. Your edits stay in the draft until you save successfully.

If the saved file changes while you have a draft open, choose **Review disk version** to see the saved file. You can keep your draft for the next save or load the saved version.

## Fix an invalid configuration

If Outline shows a recovery notice for your Space, choose **Edit configuration** to open the file directly. Fix the issues and save. You can also choose **Repair configuration** to restore the last valid configuration when one is available.

If you need to open the file outside Outline, use **Show in Finder** in the recovery notice or in the **Resource discovery** actions menu under **Space Settings**.

For more about the source editor, see [Edit code files on Mac](/docs/v0/notes/edit-code-files).

## Space identity

Outline manages these fields:

- `schemaVersion` identifies the configuration format.
- `id` uniquely identifies the Space.
- `name` stores the Space's original name.
- `label`, when present, provides a custom display name.
- `createdAt` and `updatedAt` record configuration timestamps.

Avoid changing `schemaVersion`, `id`, or the timestamps manually.

## Files

`files.paths` stores rules for exact Space-relative paths. `files.patterns` applies rules to every matching path:

```json
{
  "files": {
    "paths": {
      "Attachments": "hidden",
      "Projects/Plan.md": "visible"
    },
    "patterns": {
      "AGENTS.md": "hidden",
      "**/AGENTS.md": "hidden",
      "**/.git": "excluded",
      "**/TABLE_NOTES": "hidden",
      "**/.unorganized": "hidden"
    }
  }
}
```

- `visible` shows matching content in the sidebar and keeps the rule available in the in-app visibility menu.
- `hidden` removes matching content from the sidebar but keeps it indexed and available to search, links, tabs, and agents.
- `excluded` prevents matching content from being indexed, searched, or used by agents.

Use exact paths for individual files and folders. Patterns support `*` within one path segment, `?` for one character, and `**` as a complete segment spanning multiple folders.

An excluded or hidden parent folder is a boundary for its entire subtree. A visible child does not appear while its parent is hidden. An exact visible rule can override a hidden pattern for the item itself when its parent folders are visible. Excluded rules take precedence over hidden and visible rules.

New Spaces hide `Attachments`, `AGENTS.md`, `.outline`, `TABLE_NOTES`, and `.unorganized` content by default. They exclude common repository metadata such as `.git`, `.obsidian`, and `.DS_Store`. `TABLE_NOTES` and `.unorganized` must remain either `visible` or `hidden` so Outline can continue to manage their content.

For the in-app controls, see [Manage file visibility](/docs/v0/advanced/manage-file-visibility). To hide or unhide one item in the sidebar, see [Hide files and folders from the sidebar](/docs/v0/spaces/hide-files-and-folders-from-the-sidebar).

## Attachments

`attachments.directory` sets the Space-relative folder used for new attachments:

```json
{
  "attachments": {
    "directory": "Media/Uploads"
  }
}
```

Use a folder path relative to the Space. Do not use an absolute path, `..`, glob characters, or a path inside `.outline`. Changing this value does not move existing attachments or add a file visibility rule.

For the in-app controls, see [Choose where attachments are saved](/docs/v0/advanced/choose-where-attachments-are-saved).

## Resource discovery

`discovery` defines groups of files that Chat and Terminal can offer as resource items. Each entry has an `id`, `title`, one or more Space-relative `paths`, optional descriptive `tags`, and an `enabled` setting.

```json
{
  "discovery": [
    {
      "id": "project-briefs",
      "title": "Project briefs",
      "description": "Briefs available in this Space.",
      "tags": ["kind:brief", "scope:space"],
      "enabled": true,
      "paths": ["Projects/**/Brief.md"]
    }
  ]
}
```

Each `id` must be unique. See [Configure resource items](/docs/v0/advanced/configure-resource-items) for the complete resource discovery workflow.

## Providers

`providers` stores portable preferences for resource providers. `providers.codexSkills.enabled` controls whether Codex skills appear as a resource group:

```json
{
  "providers": {
    "codexSkills": {
      "enabled": true
    }
  }
}
```

Provider availability still depends on what is installed on the current device.

## Chat

`chat.storageMode` controls where AI chat transcripts are stored:

- `local` keeps transcripts on the current Mac.
- `space-synced` stores transcripts with the Space when that storage mode is available.

```json
{
  "chat": {
    "storageMode": "local"
  }
}
```

## Agent guide

`agentGuide.managed` controls whether Outline keeps its managed guidance in `AGENTS.md` up to date:

```json
{
  "agentGuide": {
    "managed": true
  }
}
```

Set it to `false` if you want to maintain all agent guidance yourself. See [AGENTS.md](/docs/v0/ai/agents-md) for more about `AGENTS.md`.

## Editor

`editor` stores Space-wide editor preferences:

```json
{
  "editor": {
    "showFrontmatter": true,
    "frontmatterSyntaxTheme": "muted"
  }
}
```

- `showFrontmatter` controls whether YAML frontmatter is shown in the editor.
- `frontmatterSyntaxTheme` accepts `muted` or `default` and controls how that frontmatter is styled.

See [View and edit note frontmatter](/docs/v0/advanced/view-and-edit-note-frontmatter) for more about working with frontmatter.
