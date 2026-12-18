---
name: plugin-selection
description: Choose and deploy Minecraft plugins, evaluate open-source options, and decide when a mission-critical plugin warrants a rewrite.
---

# Choose and deploy Minecraft plugins

Start with what the server needs and how it must fit the current stack. Inspect the installed plugins and their supported configuration and integrations. Prefer well-regarded open-source plugins. Check the source, maintenance history, known issues, and compatibility with the server, proxy, and dependencies. Explain any closed-source component the operator may be unaware of, especially in a sensitive area.

## Protect sensitive components

Do not monkey-patch authentication, bot protection, or permissions plugins. Use supported configuration and documented integration points. If those cannot meet the requirement, surface the gap and evaluate a compatible alternative. Discuss changes to sensitive plugins with the operator and follow the applicable [configuration workflow](../configuration-changes/SKILL.md). Verify the intended behavior and effective access with ordinary player and staff roles where relevant.

## Decide whether to build

Rewrite an existing plugin only when **both** conditions hold:

- The feature is mission-critical.
- The existing solution cannot integrate closely enough through supported configuration or APIs to meet the server's needs.

Avoid Skript and its ecosystem. Use a maintained plugin or implement the feature in the server's supported plugin API when custom code is warranted.

## Deploy

Test the chosen release and its dependencies on a separate server. If updating or replacing a plugin, check how existing data carries over and preserve the files and data needed to roll back.

- **Update an installed plugin on Paper.** Never overwrite or remove the installed JAR to apply an update. Replacing a JAR while Paper is running can break the loaded plugin. Create `plugins/update/` if needed and place the new JAR there. Paper's built-in updater applies the staged JAR on the next clean restart. Use the configured update directory if `bukkit.yml` overrides `settings.update-folder`. [Paper update guide](https://docs.papermc.io/paper/updating/#step-2-update-plugins), [Bukkit configuration](https://docs.papermc.io/paper/reference/bukkit-configuration/#update-folder)
- **Install a new plugin on Paper.** Put its JAR directly in `plugins/`. Paper's updater requires an existing installed plugin to apply a staged JAR. [Paper installation guide](https://docs.papermc.io/paper/adding-plugins/#installing-plugins)

Apply the change with a clean restart, then verify the intended player behavior and the integrations it depends on.
