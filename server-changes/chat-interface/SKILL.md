---
name: chat-interface
description: Design in-game Minecraft text interfaces with Adventure, including clickable chat menus, maps, progress meters, and command output.
---

# Design in-game chat interfaces

Use the [shared interface style](../references/interface-style.md). Treat the chat interface as a complete way to navigate and use the feature.

## Keep GUI and chat in sync

When both modes exist, render their labels, destinations, hints, and action rules from the same menu definitions. Keep the public command owned by the mode router and use internal commands or inventory IDs for individual chest views. Let players switch modes on their current page and persist the choice per player. If the chest view cannot open, show the chat view.

Artemis builds its chat menus from the actionable and informational items in its zMenu files. It maps the name to a button, lore to a hover tooltip, inventory actions to navigation, and configured links to URL clicks. Informational cards can open a detail view with Back. Label actions that open a chest GUI. Skip inventory decoration when rendering the chat view. Use two short choices on a line for dense pages if the labels fit at supported chat widths.

## Pick the form that suits the information

- For command output, use a brief header with labeled values or bullets. Use hover for optional detail such as metric definitions, and label clickable actions.
- For interactive maps, measure glyph advance in the target font and choose a consistent width for every cell. Artemis uses six-pixel cells in its target vanilla font and omits narrow letters. Put coordinates, ownership, relation, and contested state in hover details where relevant.
- For transient personal progress, use the action bar. Artemis uses a six-dot meter with filled and muted empty dots and a short time label.

Verify mode switching, return navigation, link and command actions, permissions, hover details, and layout at narrow chat widths on the target client.
