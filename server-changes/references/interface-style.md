# Minecraft interface style

Read theme colors from `SERVER.md` or ask the owner. Assign consistent roles for brand, secondary emphasis, values and actions, progress, muted structure, and alerts across menus, chat, TAB, MOTD, holograms, web maps, and relays. Keep a server motif and a small set of navigation glyphs. Pair symbols with text and check them in the target vanilla client and font. Browse the [EmojiType 26.4 packs](https://github.com/Norbiros/emojitype/tree/26.4/common/src/main/resources/assets/emojitype/emoji_packs) for candidates and use the actual Unicode characters in server messages.

Start with the compact symbols in `minecraft.yaml`. For example, `⏴ Back`, `⏵ Next`, `⌂ Home`, `⇄ Switch mode`, and `⚠ Warning`. The separate arrow pack contains supplementary-plane code points. The enclosed letters and multi-character faces serve different uses. Test spacing and alignment in the specific surface where a glyph will appear. [Minecraft symbols](https://github.com/Norbiros/emojitype/blob/26.4/common/src/main/resources/assets/emojitype/emoji_packs/minecraft.yaml), [Directional arrows](https://github.com/Norbiros/emojitype/blob/26.4/common/src/main/resources/assets/emojitype/emoji_packs/arrows.yaml)

## Gradients

Use static, linear, two-stop gradients on visual anchors such as titles, major announcements, or the highest prestige rank. Keep body text, ordinary lore, and scoreboard values solid. Match endpoint lightness closely so the gradient stays legible on a dark background, and match any framing glyphs to the endpoints they surround. Where a plugin lacks gradient support, interpolate the two colors across the text.

| Use | Treatment |
| --- | --- |
| Quiet chrome or secondary headers | A subtle tint shift (roughly 0–6°) or a fade toward white or silver. |
| Brand and section headings | Neighboring hues (roughly 8–42°). |
| Apex prestige or major dramatic events | Restrained warm-to-cool contrast (roughly 70–127°) with bright, closely matched stops. |

Artemis uses magenta-to-violet branding, lavender secondary text, gold for values and actions, aqua for progress, dusty gray-violet for structure, and rose for danger. The crescent is its shared motif. Use these as an example of assigning roles to a server's own palette.

## Adventure and templates

Use Adventure components throughout new Java presentation code and MiniMessage for configuration. Keep player-facing templates configurable, ship bundled defaults, and honor an empty message as disabled. Reuse the parser and cache static components outside frequent update loops.

Insert player-supplied text and untrusted placeholder values with `Placeholder.unparsed` or literal components. Parse only trusted formatting. Use `Placeholder.component` for composed components and `Placeholder.styling` for trusted interactive styles. Keep click destinations and command arguments under server control and enforce permissions in the action handler. Where integrations require alternate formats, derive plain or legacy output from the same Adventure source and serialize at the boundary. [Adventure dynamic replacements](https://docs.papermc.io/adventure/minimessage/dynamic-replacements/)

Use titles for major world events, boss bars for persistent state, and action bars for rapid personal feedback such as warmups or countdowns. Keep chat for durable messages and interaction. Use short vanilla sound cues where they confirm an action.
