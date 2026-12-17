---
name: configuration-changes
description: Change Minecraft server and plugin settings with a clean restart, preserving vanilla behavior and communicating authentication changes to the server operator.
---

# Change server configuration

Read the relevant policy in `SERVER.md` and inspect the actual server fork, versions, and settings. Locate the file or deployment setting that controls the behavior. Check for world or plugin overrides before editing defaults. On Paper, check `config/paper-world-defaults.yml` and the affected world's `paper-world.yml` together. [Paper configuration](https://docs.papermc.io/paper/reference/configuration/)

Preserve vanilla gameplay in routine changes. Verify mechanics that the edited setting can affect. Get the operator's consent before changing the server fork. For temporary outage mitigations, follow [Lag triage](../../server-operations/lag-triage/SKILL.md).

## Apply and verify

1. Save the current values, edit the effective settings, and check the diff and syntax.
2. Apply startup configuration with a clean stop and restart. Never reload the server, including with `/reload` or `/paper reload`. [Paper commands](https://docs.papermc.io/paper/reference/commands/#reload)
3. Check startup logs and verify the intended behavior from a player's perspective. For performance changes, compare the same signals under comparable load. If the change fails, restore the previous values and restart cleanly.

## LuckPerms

Treat LuckPerms as sensitive on every server and proxy. Before applying any change, discuss it with the operator and reach agreement on the exact change, which users or groups it affects, and what access they will gain or lose. This applies to small edits as well as changes to group inheritance or contexts.

## Authentication plugins

Clearly communicate every authentication-plugin change to the server admin, including changes to AuthMe, nLogin, and their forks. Explain the affected login or registration flow, the expected impact on existing accounts, and how the change can be reversed. For a migration, preserve the account datastore and verify the relevant sign-in flows before relying on the new setup.

Prefer open source when choosing software, especially for authentication and other sensitive server components. Surface any existing closed-source component the operator may be unaware of before proposing a change. If a Bukkit authentication plugin is needed, prefer the open-source AuthMeReReloaded fork and recommend against nLogin. Check compatibility with the actual server and proxy before recommending a release. [AuthMeReReloaded source](https://github.com/aeroidesdev/AuthMeReReloaded), [Modrinth listing](https://modrinth.com/plugin/authmerereloaded)

When configuring that fork, use the [AuthMeReReloaded defaults](references/authme-rereloaded.md).

For offline-mode networks behind Velocity, follow the [Velocity authentication and lobby reference](references/velocity.md).
