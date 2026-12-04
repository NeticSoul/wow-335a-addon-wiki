---
title: Addon Communication
type: concept
source_chapters: [11, 30]
created: 2026-12-04
updated: 2026-12-04
tags: [SendAddonMessage, CHAT_MSG_ADDON, comms, chat, server, throttle]
---

# Addon Communication

## Summary

Addons on different clients talk to each other with `SendAddonMessage`, which sends an invisible chat message, and the `CHAT_MSG_ADDON` event, which receives it. The message travels through the server's chat system, so **both** the client and the server impose rules. This page is built from the 3.3.5a client decompilation (`Script_SendAddonMessage`, `ChatFrame.cpp`) and the AzerothCore server (`ChatHandler.cpp`, `worldserver.conf.dist`). Other server cores behave similarly but their limits can differ.

## Sending

```lua
SendAddonMessage("prefix", "message" [, "type"] [, "target"])
```

| Argument | Notes |
|----------|-------|
| `prefix` | Any string identifying your addon. There is no prefix registration in 3.3.5a (`RegisterAddonMessagePrefix` arrived in 4.1); every client receives every prefix sent on a channel it is in. |
| `message` | The payload. |
| `type` | `"PARTY"` (default), `"RAID"`, `"GUILD"`, `"BATTLEGROUND"` or `"WHISPER"`. Case-insensitive. |
| `target` | Player name, required for `"WHISPER"`. |

Client-side behavior (from `Script_SendAddonMessage`):

- The client sends `prefix .. "\t" .. message` as a single chat message in the special addon language (`LANG_ADDON`, `0xFFFFFFFF`).
- `"RAID"` silently falls back to `"PARTY"` when you are not in a raid.
- `"PARTY"` while not in a group does **nothing**: no error, no message.
- `"WHISPER"` with no target raises `SendAddonMessage(): Whisper message missing target player!`.
- Any other type raises `Unknown addon chat type`. That includes **`"OFFICER"`**: officer chat exists in 3.3.5a for `SendChatMessage(msg, "OFFICER")` and the `CHAT_MSG_OFFICER` event, but not for addon messages (the client rejects it, and AzerothCore drops it as an invalid language/type combination).
- If both prefix and message are empty, the call raises the `Usage:` error.
- The client does not check length; the server does (below).

## Server Rules (AzerothCore)

| Rule | Effect | Source |
|------|--------|--------|
| **255-byte limit** on the combined `prefix .. "\t" .. message` | Longer messages are **dropped silently**. The sender gets no error and the receivers get nothing. Keep `#prefix + 1 + #message <= 255`. | `ChatHandler.cpp`: `if (msg.length() > 255 ...) return;` |
| Allowed types | `PARTY`, `RAID`, `GUILD`, `BATTLEGROUND`, `WHISPER` only. | `ChatHandler.cpp`, `LANG_ADDON` switch |
| `PARTY` inside a raid | Delivered only to the sender's own **subgroup** (the 5-player group within the raid), not the whole raid. Use `RAID` to reach everyone. | `ChatHandler.cpp`: `group->BroadcastPacket(..., group->GetMemberGroup(sender))` |
| `AddonChannel` config | If set to `0`, the server discards all addon messages. Default `1`. | `worldserver.conf.dist` |
| Flood protection | About 100 addon messages in the same server second (`ChatFlood.AddonMessageCount = 100`, `ChatFlood.AddonMessageDelay = 1`) mutes the sender for `ChatFlood.MuteTime` (10 s). The mute blocks the player's **normal** chat; addon messages themselves skip the mute check. | `PlayerMisc.cpp` `UpdateSpeakTime` |
| Whisper to the opposite faction | Refused with a "wrong faction" notice unless `AllowTwoSide.Interaction.Chat = 1`. | `ChatHandler.cpp` |
| Whisper level requirement | `ChatLevelReq.Whisper` applies to addon whispers too. | `ChatHandler.cpp` |
| Whisper to an offline player | The server answers with a "player not found" system message, which prints in the sender's chat frame. | `ChatHandler.cpp` |
| Mute on first login, "do not accept whispers" | Do **not** apply to addon messages. | `ChatHandler.cpp` |

## Receiving

```lua
f:RegisterEvent("CHAT_MSG_ADDON")
f:SetScript("OnEvent", function(self, event, prefix, message, channel, sender)
    if prefix ~= "MyAddon" then return end
    -- channel: "PARTY", "RAID", "GUILD", "WHISPER", "BATTLEGROUND" or "UNKNOWN"
end)
```

- The client splits the incoming text at tab characters: the part before the first tab is `prefix`, the rest is `message`. On every **further** tab it restarts writing `message` from the beginning, which garbles the text. **Never put `"\t"` in a prefix or a message.**
- `channel` is the channel name as a string. Whispers arrive as `"WHISPER"`.
- `sender` is the sending character's name (`""` if unknown).
- You receive your own `PARTY`/`RAID`/`GUILD`/`BATTLEGROUND` messages back. Filter on `sender == UnitName("player")` if that matters.

## Practical Rules

1. Keep each message to `255 - #prefix - 1` bytes or less, and split longer data yourself. Libraries such as AceComm-3.0 and ChatThrottleLib do the splitting and pacing for you (see [addon-libraries](addon-libraries.md)).
2. Pace bursts. Staying well under 100 messages per second avoids the flood mute on AzerothCore; other cores and Blizzard's own servers disconnect or throttle at different rates.
3. Use short prefixes: every byte of the prefix is taken from the 255-byte budget.
4. Do not use tabs, and avoid embedded NUL bytes.
5. Treat everything you receive as untrusted input from another player.

## Related Concepts

- [events-system](events-system.md): `CHAT_MSG_ADDON` is a normal event
- [addon-libraries](addon-libraries.md): AceComm-3.0 / ChatThrottleLib
- [slash-commands](slash-commands.md): chat input on the local client
- Reference: [events-catalog](../reference/events-catalog.md), [api-categories](../reference/api-categories.md)
