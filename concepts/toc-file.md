---
title: TOC File
type: concept
source_chapters: [8]
created: 2026-04-15
updated: 2026-12-04
tags: [toc, metadata, directives, addon]
---

# TOC File

The Table of Contents file (`MyAddon.toc`) must match the addon directory name (`Interface\AddOns\MyAddon\MyAddon.toc`). It declares metadata and lists files to load.

## Directives

These are the directives the 3.3.5a client (build 12340) actually parses (`LoadAddOnInfo` in the client decompilation). Directive names are case-insensitive. Anything else that starts with `##` is ignored unless it is a metadata key (see below).

| Directive | Purpose |
|-----------|---------|
| `## Interface:` | API version. Must be `30300` to load without "Load out of date AddOns" (see below). |
| `## Title:` | Display name in the addon list. Defaults to the folder name. |
| `## Notes:` | Description tooltip. |
| `## Author:` | Author name. |
| `## Version:` | Version string. |
| `## X-<Anything>:` | Custom metadata, readable with `GetAddOnMetadata(addon, "X-Anything")`. |
| `## Dependencies:` | Required addons. The client matches any directive that **starts with** `Dep` or `RequiredDep` (`Dependencies`, `Deps`, `RequiredDeps`, ...). If a required dependency cannot load, this addon does not load. |
| `## OptionalDeps:` | Optional addons loaded **before** this one if present. Matches anything starting with `OptionalDep`. An optional dependency that is `LoadOnDemand` **is loaded** by this. |
| `## SavedVariables:` | Account-wide persistent globals (comma or space separated). |
| `## SavedVariablesPerCharacter:` | Per-character persistent globals. |
| `## LoadOnDemand:` | `1` = skip at login; load via `LoadAddOn()`. |
| `## LoadWith:` | Comma-separated addon names. When any of them finishes loading, this (normally LoD) addon is loaded right after it. Note the spelling: **`LoadWith`**, not `LoadsWith`. |
| `## LoadManagers:` | Comma-separated addon names (e.g. `AddonLoader`). At login the client loads the first manager it can; if one loads, this addon is treated as LoadOnDemand and left for the manager to load. Note the spelling: **`LoadManagers`** (plural). |
| `## DefaultState:` | `enabled` or `disabled`: the initial enable state before the user changes it. |
| `## Revision:` | Numeric revision (used with Blizzard addon signing). |
| `## Secure:` | Boolean. Used for Blizzard-signed addons; has no effect on third-party addons. |

## Localization

Only metadata keys (`Title`, `Notes`, `Author`, `Version`, `X-*`) can be localized. Append the locale code: `## Title-deDE:`, `## Notes-esES:`, `## X-Website-frFR:`. The client keeps a localized line only if the locale matches the running client, and stores it under the base key, so `GetAddOnMetadata(addon, "Title")` returns the localized title.

## Interface Version

The client compares `## Interface:` against its own version, 30300:

| Value | Result |
|-------|--------|
| `30300` | Loads normally. |
| Any other value of `20000` or more | **Out of date**. Loads only if "Load out of date AddOns" is ticked (CVar `checkAddonVersion` = 0). |
| Below `20000` (or missing) | **Incompatible**. Never loads. |

## File List Rules

- Every line that does not start with `#` is a file path relative to the addon folder.
- Lines starting with a single `#` are comments.
- A UTF-8 byte-order mark at the start of the file is skipped; trailing spaces on a file line are trimmed.
- Use backslashes in subfolder paths: `Locales\enUS.lua`. Forward slashes do not resolve for files on disk.
- The TOC is read when you log in to your account, **not** on `/reload`. After changing directives (`SavedVariables`, dependencies, `LoadOnDemand`, ...), return to the login screen (or restart the client); a `/reload` keeps the old values.

## Example

```
## Interface: 30300
## Title: BagBuddy
## Notes: Filter your inventory by name or rarity
## Author: Iriel, Cladhaire
## Version: 1.0
## SavedVariables: BagBuddyDB
## OptionalDeps: LibStub, Ace3
BagBuddy.xml
BagBuddy.lua
Locales\enUS.lua
Locales\esES.lua
```

## See Also

- [Ch 8 — Anatomy of an Addon](../chapters/ch08-anatomy-of-addon.md)
- [Addon Structure](addon-structure.md)
- [Saved Variables](saved-variables.md)
- [Addon Loading Lifecycle](addon-loading-lifecycle.md)
