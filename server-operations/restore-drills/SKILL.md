---
name: restore-drills
description: Prove Minecraft production recovery by restoring a backup on a fresh server and verifying a working 1:1 mirror in under 30 minutes.
---

# Drill a production restore

Use a fresh server you control and the backup and recovery instructions you would have during a real incident. Keep the drill isolated from live players, production databases, and external integrations. Restore each dependency into the drill environment or give it a drill-specific endpoint.

1. Start the timer with an empty restore target. Include retrieving the backup, restoring it, starting services, and verifying the result.
2. Recreate production as of the backup's recovery point. Restore the runtime and server versions, worlds and dimensions, player and plugin data, configuration, and backing services the server depends on. Use the documented procedure and record any missing prerequisites or steps you had to reconstruct.
3. Verify the mirror from a player's perspective. Confirm the server starts, relevant plugins load, a test player can join, and representative worlds, player state, permissions, and critical gameplay are present and working. For a network, check its proxy and backend flows too. Record the backup used, elapsed time, checks performed, and any differences from production.
4. Pass only if the verified 1:1 mirror is ready in **under 30 minutes**. A missing component, a failed verification, or a time of 30 minutes or more is a failed drill. Fix the issue, update the recovery documentation with what changed, and run the drill again from a fresh target. Repeat until it passes.
