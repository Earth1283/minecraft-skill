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

Test the chosen release and its dependencies on a separate server. If replacing a plugin, check how existing data carries over and preserve the files and data needed to roll back. Apply the change with a clean restart, then verify the intended player behavior and the integrations it depends on.
