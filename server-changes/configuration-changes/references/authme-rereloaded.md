# AuthMeReReloaded defaults

Use these settings when configuring AuthMeReReloaded. Match the paths and units against the installed build's generated configuration. [AuthMeReReloaded configuration](https://github.com/HaHaWTH/AuthMeReReloaded/blob/master/docs/config.md)

| Setting | Value |
| --- | --- |
| `settings.restrictions.SaveQuitLocation` | Always set to `true`. |
| `settings.restrictions.teleportUnAuthedToSpawn` | Always set to `true`. |
| `settings.sessions.timeout` | Set to `240` minutes. Preserve the existing choice of whether to enable remembered sessions. |
| `settings.restrictions.ProtectInventoryBeforeLogIn` | Enable only when compatible ProtocolLib is already installed and loaded and the installed build uses it for this feature. Otherwise leave inventory protection disabled. Install ProtocolLib for this feature only at the operator's explicit request. |

Save quit locations and enable pre-login spawn teleport together. On an offline-mode server, the login plugin must keep a returning player's private location hidden until authentication succeeds. The saved quit location lets the authenticated player resume where they left off. Check for a post-login forced-spawn setting that would override the return location. [AuthMe spawn handling](https://github.com/AuthMe/AuthMeReloaded/wiki/Spawn-Handling)

Tell the admin that the change affects pre-login spawn, return to the saved position, and the remembered session duration. Apply it with a clean restart. On a test server, use a controlled account with a saved location away from spawn and no active remembered session. Verify it appears at spawn before login and returns to its saved position after login. If inventory protection is enabled, verify the test inventory is hidden before login and restored afterward.
