# Agent-Side Proxy (Legacy Note)

## v4 Status

Legacy proxy tunnel workflows from earlier versions are no longer available in v4.

## What to use instead

- Use P2P mesh routing (`--p2p`, optional `--direct-c2`) for segmented-network reachability.
- Use `bring2cc` reverse-tunnel workflows when targets cannot reach C2 directly.
- Use `listener` + stager-based internal delivery for lateral movement.

## Transport note

If you need CDN-fronted C2 without websocket bridging, use `--c2-channel-mode plain_http`.
`plain_http` is HTTP/1.1 and can be proxied by CDN/reverse proxies directly (no `--cdn2proxy` requirement).
