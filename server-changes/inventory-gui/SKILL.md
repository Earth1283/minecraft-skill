---
name: inventory-gui
description: Design, build, or migrate player-facing Minecraft chest menus using zMenu, zHead, Adventure MiniMessage, and PlaceholderAPI.
---

# Design Minecraft chest menus

Read the server's theme colors in `SERVER.md`. If the palette is missing or ambiguous, ask the owner which colors to use. Apply the [shared interface style](../references/interface-style.md) to titles, item names, and navigation.

## Choose the menu tools

Use zMenu for new inventory menus. For custom heads, prefer its native integration with the open-source zHead. Use Adventure components in custom code and MiniMessage in zMenu where supported. Use PlaceholderAPI placeholders wherever they can supply the actual player, server, or menu state. Check that the required expansions are available and the rendered values make sense in-game. [zMenu installation](https://docs.groupez.dev/zmenu/installation), [zMenu placeholders](https://docs.groupez.dev/zmenu/configurations/placeholders)

For an existing DeluxeMenus menu, use the zMenu converter. Review its warnings and manually translate unsupported options. Verify the converted actions, requirements, and opening commands before using it. [DeluxeMenus migration](https://docs.groupez.dev/zmenu/convert-deluxemenus)

## Lay out the choices

Use an item that represents what each option does. In menus with several choices, leave roughly one inventory slot between neighboring options. Keep decoration restrained and use the server palette so the actionable items are easy to pick out.

On a confirmation screen, show only **Yes** and **No** as options. Use the title or item text to make the action being confirmed clear.

Use zMenu pagination for lists that need multiple pages. Use patterns for recurring controls or layouts so their placement and behavior stay consistent across menus. [zMenu getting started](https://github.com/GroupeZ-dev/Documentations/blob/develop/plugins/zmenu/docs/getting-started.md)

Keep Back, pagination, and mode switching in consistent positions across pages. Build lore in this order when each part is useful: a short explanation, highlighted live values, and a separated action hint. Use a semantic vanilla item or zHead icon for the action and a player head for a personal status card.

Artemis uses four rows for focused pages and five for dense ones, with a dark outer ring, accent corners, and centered items separated by empty slots. Its subpages place Back and Switch to Chat at the same relative footer positions. Use the frame only where it helps the content stand out.

## Keep the menu state aligned with the action

Close the menu when the interaction is complete or the player chooses to leave through Escape or an exit option. Let Escape end the interaction. If the player still has work to do in the menu, update the current view in place and preserve their page when it still applies.

Verify in-game that icons and text render as intended, placeholders resolve, pagination works at both ends, and clicks either update the menu or end the interaction as designed.

For stateful Java menus and native text or numeric input, see [Paper menus and dialogs](references/paper-menus.md). When offering a chat mode alongside a chest menu, follow [Chat interface](../chat-interface/SKILL.md).
