# Agent-Side Proxy and Port Mapping

## v4 Status

Port mapping / port forwarding workflows have been removed in v4.

This includes historical module- and command-level flows for mapping agent ports back to the C2 side.

## What to use instead

- Use P2P mesh routing (`--p2p`, optional `--direct-c2`) for segmented-network reachability.
- Use `bring2cc` reverse-tunnel workflows when targets cannot reach C2 directly.
- Use `listener` + stager-based internal delivery for lateral movement.

## Transport note

If you need CDN-fronted C2 without websocket bridging, use `--c2-channel-mode plain_http`.
`plain_http` is HTTP/1.1 and can be proxied by CDN/reverse proxies directly (no `--cdn2proxy` requirement).
