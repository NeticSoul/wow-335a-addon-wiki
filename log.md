# Log

Chronological record of wiki operations.

## [2026-04-15] init | Wiki scaffolding created

- Created SCHEMA.md with wiki conventions and workflows
- Created overview.md, log.md
- Source: 34 chapters, ~2M chars total from "World of Warcraft Programming" (3.3.5a)
- Wiki directory structure: chapters/, concepts/, entities/, reference/

## [2026-04-15] ingest | All 34 chapter summaries created

- Created ch01–ch34 in wiki/chapters/
- Each page: YAML frontmatter, overview, key concepts table, code examples, connections
- Part I (Ch 1–7): Lua + XML fundamentals
- Part II (Ch 8–13): Addon creation (BagBuddy tutorial)
- Part III (Ch 14–26): Advanced techniques (CombatTracker + specialized topics)
- Part IV (Ch 27–30): Reference (API, widgets, events)
- Part V (Ch 31–34): Appendices (best practices, libraries, VCS, resources)

## [2026-04-15] synthesize | 18 concept pages created

- Cross-cutting topic pages in wiki/concepts/
- lua-language, xml-layout, addon-structure, toc-file, saved-variables
- frames-and-widgets, frame-templates, wow-api, events-system, secure-execution
- unit-ids, combat-log, function-hooking, slash-commands, key-bindings
- tooltips, graphics-and-textures, addon-libraries

## [2026-04-15] reference | 3 reference summary pages created

- wiki/reference/api-categories.md — all 60+ API categories from Ch 28
- wiki/reference/widget-hierarchy.md — complete type tree from Ch 29
- wiki/reference/events-catalog.md — 400+ events organized by domain from Ch 30

## [2026-04-15] entities | 4 entity pages created

- BagBuddy (Part II tutorial addon)
- CombatTracker (Part III tutorial addon)
- CombatStatus (secure template demo)
- SquareUnitFrames (raid frame addon)

## [2026-04-15] index | Master index built

- wiki/index.md — complete catalog of all 62 wiki pages
- Organized by: chapters, concepts, reference, entities
- Statistics: 34 chapters + 18 concepts + 3 reference + 4 entities + 3 meta = 62 pages

## [2026-04-17] enrich | Deep rewrite of core concept cluster

Source: `private/mcp/chapters_text/` raw MCP extracts only (no cross-contamination).
Pattern applied: Summary / Detailed Explanation / Examples / Common Bugs / Related Concepts.

Rewritten (deep expansion, 3–6× original length):
- `concepts/events-system.md` — dispatch contract, table-dispatch idiom, lifecycle/query event tables, UNIT_* filtering, BAG_UPDATE quirk, cost model
- `concepts/secure-execution.md` — trusted vs tainted, protected frames, full SecureActionButton type table, modified-attribute grammar, 9 SecureHandler templates, restricted environment, frame handles, state drivers
- `concepts/saved-variables.md` — 11-step load timeline, serialization rules, LoD, merge-defaults init, schema migration, PLAYER_LOGOUT
- `concepts/combat-log.md` — 8 base args, full prefix/suffix matrix, special events, spell-school bitmask, unit flags masks, CombatLog_Object_IsA, GUID format, threat API
- `concepts/frames-and-widgets.md` — widget type hierarchy, parenting/anchoring/layering three-tier model, draw layers, widget cheat sheet, textures/font strings, $parent/parentKey, /framestack
- `concepts/frame-templates.md` — virtual declaration, inheritance, script chaining, font definitions, Blizzard template catalog, copy-vs-inherit strategy
- `concepts/function-hooking.md` — four mechanisms compared, pre/post hook patterns, capture/release, SetScript vs HookScript, hooksecurefunc, hook chain, hooking alternatives
- `concepts/tooltips.md` — anatomy, owner/anchor lifecycle, Set* methods, OnTooltipSet* async, scanner pattern, localization via GlobalStrings, custom tooltip creation

New concept pages:
- `concepts/addon-loading-lifecycle.md` — authoritative lifecycle event ordering; load/login/reload/logout timeline
- `concepts/onupdate-throttling.md` — OnUpdate semantics, Delay/Throttle/Repeat patterns, performance rules, throttle choice heuristic

Index updated to reflect 20 concept pages (was 18); total 64 wiki pages.

## [2026-12-04] audit | Verified against 3.3.5a client decompilation and AzerothCore

Sources: wowdecomp (C++ decompilation of Wow.exe build 12340) and AzerothCore server source. Every API name, widget method and event in the wiki was checked against the client's API index; behavioral claims were checked by reading the implementations. Where the book and the code disagree, the code wins (SCHEMA conventions updated accordingly).

Corrected:
- `concepts/combat-log.md` — timestamp is client-computed, not server-provided; environment types are uppercase; `amountMissed` only for RESIST/BLOCK/ABSORB; `_INTERRUPT`/`_DISPEL_FAILED` carry no `auraType`; GUID layout and type codes; NPC GUID instability (AzerothCore); added full 50-name sub-event list incl. `UNIT_DISSIPATES`, `DAMAGE_AURA_BROKEN`
- `concepts/events-system.md` — `UNIT_POWER`, `UNIT_HEALTH_FREQUENT`, `RegisterUnitEvent` do not exist in 3.3.5a; `VARIABLES_LOADED` tracks server account data, not SavedVariables; event count
- `concepts/addon-loading-lifecycle.md` — `LoadWith`/`LoadManagers` spelling; dependency cycles load rather than being refused; third-party SavedVariables are tainted from the start; TOC re-read at account login; `VARIABLES_LOADED` meaning
- `concepts/saved-variables.md` — exact serializer behavior (no header, `Name = nil`, `.bak`, cycles, functions, frames, NaN/inf, number precision); file deletion when declarations are removed
- `concepts/secure-execution.md` — exact list of combat-protected methods (SetAlpha is not protected); `issecurevariable` returns; Lua 5.1 `setfenv` not `_ENV`
- `concepts/frames-and-widgets.md` — `SetToplevel` casing; no `PARENT` strata; no `CreateTexture` sublayer; anchor cycles raise errors; `QuestPOIFrame`/`WorldFrame`
- `concepts/function-hooking.md` — secure hooks run in registration order; hook errors are pcall-isolated; `HookScript` on an empty slot is replaced by a later `SetScript`
- `concepts/tooltips.md` — `SetSocketedItem`; `OnTooltipSetFramestack` does not exist; added `OnTooltipAddMoney`
- `concepts/toc-file.md` — rewritten from the client's TOC parser (all directives, interface-version rule, file-line rules)
- `reference/widget-hierarchy.md` — 3.3.5a type names (`Object`, `Region`); added `TabardModel`, `QuestPOIFrame`
- `reference/api-categories.md` — replaced post-3.3.5a functions with real equivalents
- `chapters/ch08`, `ch29`, `ch30`, `ch31` — directive names, widget type names, `GROUP_ROSTER_UPDATE`, nonexistent API in example

New page:
- `concepts/addon-communication.md` — `SendAddonMessage` / `CHAT_MSG_ADDON` from client code plus AzerothCore limits (255-byte cap, flood mute, no OFFICER, PARTY-in-raid subgroup)

Index updated: 21 concept pages, 65 total.
