# Offline-mode networks behind Velocity

## Authentication and access

Use the AuthMe Velocity integration. Follow the instructions for the installed AuthMeReReloaded release. Check which proxy and backend components that release calls for before editing either side. Keep offline-mode backends accessible only through the intended proxy, using the network controls in Velocity's security guidance. [AuthMeReReloaded Velocity support](https://github.com/HaHaWTH/AuthMeReReloaded/blob/master/vc-support.md), [Velocity security](https://docs.papermc.io/velocity/security/)

Use LuckPerms on Velocity and enforce role-based access control on the proxy. Give each group only the permissions it needs, especially for proxy admin commands and staff-only routes. Verify permissions with an ordinary player account and with the relevant staff role. Check backend permissions separately for backend commands and gameplay. [LuckPerms installation](https://luckperms.net/wiki/Installation)

Always deny Velocity's `/server` command to the LuckPerms `default` group and every non-admin role. Velocity grants `velocity.command.server` by default, so set an explicit denial and check effective permissions for non-admin players, including inherited or direct grants. Limit any exception to an operator-approved admin role. If a plugin supplies a replacement `/server` command, verify that it also denies non-admins. Use a separate lobby selector or queue command for ordinary players. [Velocity built-in commands](https://docs.papermc.io/velocity/built-in-commands/#server), [LuckPerms permission behavior](https://luckperms.net/wiki/Usage)

## Lobbies and restarts

Register the lobby servers in `velocity.toml`. Put them in the `try` list in the operator's preferred connection and fallback order. Verify the first join and fallback when the preferred lobby is unavailable. [Velocity setup](https://docs.papermc.io/velocity/getting-started/)

When a gameplay backend is restarting, prefer ajQueue to hold players in an available lobby or waiting server until the backend can accept them. Verify the server selector uses the queue and that login restrictions still apply to transfers. Check the flow on a test network for an unauthenticated join, a successful login, and a queued transfer once the backend is back. [ajQueue](https://modrinth.com/plugin/ajqueue), [ajQueue server selector setup](https://wiki.ajg0702.us/ajQueue/setup/replacing-server-command/)
