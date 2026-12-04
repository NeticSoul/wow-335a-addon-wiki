---
title: Widget Hierarchy
type: reference
source_chapters: [9, 29]
created: 2026-04-15
updated: 2026-04-15
tags: [widgets, hierarchy, types, reference]
---

# Widget Hierarchy

All WoW UI elements derive from a common type hierarchy: 33 type names in the 3.3.5a client.

## Type Tree

These are the type names the 3.3.5a client itself uses (`GetObjectType()` / `IsObjectType()`), taken from the client decompilation. Later expansions renamed and split the abstract levels (`UIObject`, `ParentedObject`, `ScriptObject`, `VisibleRegion`, `LayeredRegion`); those names **do not exist** in 3.3.5a, and `IsObjectType("VisibleRegion")` returns `nil`.

```
Object                          (abstract: every scriptable object)
├── Region                      (abstract: anything with a position and size)
│   ├── Texture
│   ├── FontString
│   └── Frame
│       ├── Button
│       │   └── CheckButton
│       ├── ColorSelect
│       ├── Cooldown
│       ├── EditBox
│       ├── GameTooltip
│       ├── MessageFrame
│       ├── Minimap
│       ├── Model
│       │   └── PlayerModel
│       │       ├── DressUpModel
│       │       └── TabardModel
│       ├── MovieFrame
│       ├── QuestPOIFrame       (new in 3.3)
│       ├── ScrollFrame
│       ├── ScrollingMessageFrame
│       ├── SimpleHTML
│       ├── Slider
│       └── StatusBar
├── AnimationGroup
├── Animation
│   ├── Alpha
│   ├── Path
│   ├── Rotation
│   ├── Scale
│   └── Translation
├── ControlPoint                (waypoint of a Path animation)
└── Font                        (font object from CreateFont / <Font>)
```

`WorldFrame` is a unique frame the client creates itself; addons cannot create another one.

## Abstract Types (cannot instantiate)

| Type | Provides |
|------|----------|
| Object | `GetName`, `GetObjectType`, `IsObjectType`, `GetParent` |
| Region | Anchoring (`SetPoint`, `ClearAllPoints`, ...), sizing, `IsProtected`, `CreateAnimationGroup`; `Show`, `Hide`, `SetAlpha`, `IsVisible` on both Texture/FontString and Frame |

Script handlers (`SetScript`, `GetScript`, `HookScript`, `HasScript`) exist only on **Frame** types, **AnimationGroup** and **Animation**. Textures and FontStrings have no scripts.

`Texture` and `FontString` share the draw-layer methods (`GetDrawLayer`, `SetDrawLayer("layer")`, `SetVertexColor`). In 3.3.5a `SetDrawLayer` takes no sublevel argument.

## Concrete Types

| Type | Created Via | Purpose |
|------|------------|---------|
| Frame | `CreateFrame("Frame")` | Base container, event handling |
| Button | `CreateFrame("Button")` | Clickable, text + textures |
| CheckButton | `CreateFrame("CheckButton")` | Toggle button |
| EditBox | `CreateFrame("EditBox")` | Text input field |
| Slider | `CreateFrame("Slider")` | Value slider |
| StatusBar | `CreateFrame("StatusBar")` | Health/mana bars |
| GameTooltip | `CreateFrame("GameTooltip")` | Contextual info popup |
| ScrollFrame | `CreateFrame("ScrollFrame")` | Scroll container |
| ScrollingMessageFrame | `CreateFrame("ScrollingMessageFrame")` | Chat-style auto-fade text |
| MessageFrame | `CreateFrame("MessageFrame")` | Floating message text |
| SimpleHTML | `CreateFrame("SimpleHTML")` | HTML rendering |
| Minimap | *(Blizzard only)* | Minimap widget |
| Model | `CreateFrame("Model")` | 3D model display |
| PlayerModel | `CreateFrame("PlayerModel")` | Character model |
| DressUpModel | `CreateFrame("DressUpModel")` | Equipment preview |
| TabardModel | `CreateFrame("TabardModel")` | Guild tabard designer model |
| QuestPOIFrame | `CreateFrame("QuestPOIFrame")` | Quest objective areas on the world map (new in 3.3) |
| MovieFrame | *(Blizzard only)* | Video playback |
| ColorSelect | `CreateFrame("ColorSelect")` | Color picker |
| Cooldown | `CreateFrame("Cooldown")` | Cooldown sweep animation |
| Texture | `frame:CreateTexture()` | Image/color region |
| FontString | `frame:CreateFontString()` | Text region |
| AnimationGroup | `region:CreateAnimationGroup()` | Animation container |
| Animation | *(via AnimationGroup)* | Base animation |

## See Also
- [Ch 29 — Widget Reference](../chapters/ch29-widget-reference.md)
- [Frames and Widgets](../concepts/frames-and-widgets.md)
- [Frame Templates](../concepts/frame-templates.md)
