Coming Soon

## Limitations
- You can either use OpenID Connect for sign in or no sign in at all. There are plans to eventually also add local authentication, but that is low priority (since ProxyAuth is a thing).
- In Anti-Tamper mode, only websockets can be used for the clients with Anti-Tamper enabled.
- As an intentional design choice, users on the default share settings, or all users on shares without Anti-Tamper, cannot use websockets and must instead rely on the polling or SSE options.
- The player that created the share must use WebSockets.
- If you want to offer a hosted service for MusicPlayer, currently only my store is supported for ownership check. Implementing your own solution is fairly easy however.
