# minecraft-skill

An AI agent skill for running a Minecraft server, drawn from five years of server experience. Server owners and admins can also use the workflows directly. Plugin recommendations reflect my experience with their UX and are unsponsored.

## Getting started

Make this repository available to your agent and point it to the [main `SKILL.md`](SKILL.md). Keep the directory structure intact so the agent can follow links to workflows and references. Then ask it to help with a specific server task.

If you already have a `SERVER.md`, share it with your agent. It records the server's intended gameplay, community policies, and plans. If you're starting with rough notes, the vision interview can turn them into that document. An optional `PREFERENCES.md` records how you like to work with the agent. For operational tasks, share the relevant server files, logs, or Spark profile when available.

## Workflows

| Workflow | What it helps you do |
| --- | --- |
| [Server vision](server-grilling/SKILL.md) | Turn rough notes into `SERVER.md` and record policy decisions you still need to make. |
| [Lag triage](server-operations/lag-triage/SKILL.md) | Investigate rubberbanding, timeouts, or slow ticks on Paper or Purpur using player reports, tick metrics, and Spark. |
| [Restore drills](server-operations/restore-drills/SKILL.md) | Verify that a backup can restore a working production mirror on a fresh, isolated server in under 30 minutes. |
| [Plugin selection and deployment](server-changes/plugin-selection/SKILL.md) | Evaluate plugins and test releases. On Paper, stage updates to installed plugins in `plugins/update/` by default and put first-time installs directly in `plugins/`. |
| [Configuration changes](server-changes/configuration-changes/SKILL.md) | Change effective settings, restart cleanly, and verify gameplay. Includes guidance for LuckPerms, AuthMeReReloaded, and Velocity. |
| [Inventory menus](server-changes/inventory-gui/SKILL.md) | Build or migrate chest menus with zMenu, or implement stateful menus and dialogs on Paper. |
| [Chat interfaces](server-changes/chat-interface/SKILL.md) | Build clickable chat menus, command output, maps, and action-bar feedback with Adventure. |

## Credits

The server vision interview draws on Matt Pocock's MIT-licensed [Grilling Skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md).
