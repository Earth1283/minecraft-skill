---
name: minecraft-skill
description: Help Minecraft server owners document their gameplay vision and policies, diagnose lag, drill backup restores, choose plugins, change configuration, and design player-facing interfaces.
---

# Run a Minecraft server

Start with the owner's request. Use the relevant workflow below and gather the context that can change the outcome.

## Use the server's context

- Read `SERVER.md` when the request depends on intended gameplay, community policy, or launch plans. Treat entries marked **Undecided** as open. Ask about an open decision when it blocks the current request and continue any work that can proceed independently.
- Inspect the files and runtime evidence that are available for the task. Check the installed server fork, versions, and effective configuration before proposing a change. If the running server differs from `SERVER.md`, explain the discrepancy and ask the owner which behavior they want when the answer affects the change.
- Read `PREFERENCES.md` when available. Adapt explanations to the owner's technical background and preferred level of detail while maintaining the same engineering standards. If these preferences are unknown and would help the collaboration, ask and record the answer there.

## Choose a workflow

| Request | Read |
| --- | --- |
| Document or revise the server's vision, gameplay, community policies, or future plans. Also use this when a policy decision blocks the current request. Accept an existing brief or rough notes and focus the interview on gaps. | [Server vision interview](server-grilling/SKILL.md) |
| Investigate rubberbanding, slow ticks, timeouts, or a performance regression. If the evidence calls for a settings change, follow the configuration workflow too. | [Lag triage](server-operations/lag-triage/SKILL.md) |
| Prove a backup can restore production on a fresh server. | [Restore drills](server-operations/restore-drills/SKILL.md) |
| Choose, install, update, or replace a plugin, or decide whether to rewrite it. | [Plugin selection](server-changes/plugin-selection/SKILL.md) |
| Change server, plugin, JVM, or proxy settings. Follow the references in the configuration skill for authentication or Velocity. | [Configuration changes](server-changes/configuration-changes/SKILL.md) |
| Design, build, or migrate an in-game chest GUI. | [Inventory GUI](server-changes/inventory-gui/SKILL.md) |
| Design a clickable chat menu, map, command output, or action-bar display. | [Chat interface](server-changes/chat-interface/SKILL.md) |

For plugin development, other server administration, or community work, use the relevant context above and work on the specific request. Read a linked workflow when part of the task calls for it.

## Choose software

Always prefer open-source server software and plugins, especially for sensitive components such as authentication and permissions. Make the software choice visible to the operator. If an existing sensitive component is closed source and the operator may be unaware, bring it to their attention. If a closed-source option is under consideration, explain why and offer an open-source option when available. Get the operator's consent before changing the server fork.
