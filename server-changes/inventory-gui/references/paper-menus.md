# Stateful Paper menus and dialogs

Use a custom `InventoryHolder` for menus that need Java-owned state and actions. Pair each rendered slot with its action and identify the menu by its holder. Cancel item movement through the view, including clicks and drags, and invoke only supported actions on the menu's slots. Refresh live values while the view is open. Redraw after an action only if that same menu remains open. Defer closing or opening an inventory from a click handler to the next appropriate server tick. [Paper custom inventory holders](https://docs.papermc.io/paper/dev/custom-inventory-holder/)

Build item labels and lore with Adventure, suppress default italics, and hide incidental vanilla tooltips where they compete with the menu text. Use a quiet click sound and reserve glint for a featured option.

Prefer native Paper dialogs for text and numeric input when the server and target clients support them. Minecraft added dialogs in 1.21.6 and Paper added the developer API in 1.21.7. Use labeled inputs, clear save and cancel actions, and expiring one-use callbacks for submissions. Validate the submitted value and current permissions and return to the appropriate scheduler before modifying game state. [Paper Dialog API](https://docs.papermc.io/paper/dev/dialogs/)
