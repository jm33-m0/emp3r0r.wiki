# Customizable Transport

emp3r0r allows users to customize transport paths and infrastructure details to better blend in with legitimate traffic. These settings are applied during the initial agent generation or via the `generate` command.

### Traffic Shaping and Path Customization

While focused on simplicity and performance, emp3r0r supports basic traffic shaping and path customization:

- **Custom Paths**:
  - `C2Prefix`: Custom WebRoot for the C2 server (replaces the default `api`).
  - `CheckInPath`: Custom path for agent check-ins (replaces `checkin`).
  - `MsgPath`: Custom path for message communication (replaces `msg`).
- **User-Agent**: Set a custom HTTP `User-Agent` string for all agent-to-C2 communications.
- **Traffic Shaping**:
  - **Jitter**: Randomized delay added to check-in intervals to break predictable connection patterns.
  - **Padding**: Configurable randomized data padding (`PaddingMin` and `PaddingMax`) added to messages to obscure payload sizes.
- **Custom Headers**: Add arbitrary HTTP headers to all agent requests.

These features, combined with **JA3 fingerprinting evasion** (via uTLS), allow agents to stay undetected in environments with basic traffic analysis.

## Global Encryption

All C2 traffic is transparently encrypted using **AES-GCM** with a global Pre-Shared Key (PSK). This ensures confidentiality and integrity regardless of the underlying transport (HTTP2, KCP, etc.).

## Configuration Reference

Below is a reference of configuration keys used by the emp3r0r agent. These are typically managed automatically by the builder, but knowing them helps with manual customization.

### Core Connections

| Key                | Description                                                         |
| :----------------- | :------------------------------------------------------------------ |
| `CCAddress`        | Address of the C2 server (agent side).                              |
| `CCHost`           | Hostname of the C2 server.                                          |
| `CCPort`           | C2 service port (TLS enabled).                                      |
| `C2ChannelMode`    | C2 channel wrapper mode (`h2conn` or `plain_http`).                 |
| `CCTimeout`        | Timeout in milliseconds before re-connecting to C2.                 |
| `C2TransportProxy` | Proxy for C2 transport (e.g., `socks5://1.2.3.4:1080`).             |
| `CDNProxy`         | Websocket proxy for CDN-based transport (used with websocket flow). |
| `DoHServer`        | DNS over HTTPS server for name resolution.                          |

> [!TIP]
> `plain_http` uses HTTP/1.1 and can be proxied by CDN/reverse proxies directly. In that mode, websocket bridging (`--cdn2proxy`) is not required.

### Stealth & Evasion

| Key                    | Description                                               |
| :--------------------- | :-------------------------------------------------------- |
| `PreflightURL`         | URL for Conditional C2 check (Hybrid Mode).               |
| `PreflightMethod`      | HTTP method for Conditional C2 check (e.g., POST).        |
| `PreflightHeaders`     | Custom headers for the Conditional C2 request.            |
| `PreflightIntervalMin` | Minimum beacon interval (seconds) in Hybrid Mode.         |
| `PreflightIntervalMax` | Maximum beacon interval (seconds) in Hybrid Mode.         |
| `Jitter`               | Percent jitter for check-in intervals.                    |
| `PaddingMin`           | Minimum randomized data padding for messages.             |
| `PaddingMax`           | Maximum randomized data padding for messages.             |
| `ModulePath`           | Path to the system library to stomp for module execution. |
| `IsRunByStager`        | Boolean indicating if the agent is managed by a stager.   |

### Customizable Transport

| Key           | Description                                        |
| :------------ | :------------------------------------------------- |
| `C2Prefix`    | Custom WebRoot for the C2 server (replaces `api`). |
| `CheckInPath` | Custom check-in path (replaces `checkin`).         |
| `MsgPath`     | Custom message path (replaces `msg`).              |
| `UserAgent`   | Custom HTTP User-Agent string.                     |
| `C2Headers`   | Map of custom HTTP headers to include in requests. |

### Services & Ports

| Key                         | Description                                                |
| :-------------------------- | :--------------------------------------------------------- |
| `AgentSocksServerPort`      | Port for the agent-side SOCKS5 proxy server.               |
| `AgentSocksTimeout`         | Timeout for the agent-side SOCKS5 server (0 to disable).   |
| `StagerHTTPListenerPort`    | Port for the stager HTTP server.                           |
| `Password`                  | Password for Shadowsocks, SOCKS5, and SSH servers.         |
| `ShadowsocksLocalSocksPort` | SOCKS5 port for Shadowsocks.                               |
| `ShadowsocksServerPort`     | Server port for Shadowsocks proxy.                         |
| `KCPServerPort`             | Server port for KCP.                                       |
| `KCPClientPort`             | Client port for KCP.                                       |
| `UseKCP`                    | Boolean to enable KCP for Shadowsocks transport.           |
| `SSHDShellPort`             | Port for the interactive SSH shell.                        |
| `MeshGossipPort`            | UDP/TCP port for the gossip (memberlist) discovery engine. |

### Mesh Network (P2P)

| Key                        | Description                                                                                                                         |
| :------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| `IsP2PEnabled`             | Boolean to enable the P2P mesh stack.                                                                                               |
| `IsDirectC2Enabled`        | Boolean to enable Gateway mode (P2P + direct C2 access + preflight).                                                                |
| `InitialPeers`             | List of initial gossip bootstrap peers (e.g., `["1.2.3.4:7946"]`).                                                                  |
| `P2PTransport`             | Mesh hop transport name. Resolved at runtime from the transport registry. Default: `mtls` (camouflage mTLS). Also available: `kcp`. |
| `CamouflageCertOrg`        | Org name embedded in the ephemeral mTLS certificate (mtls transport only).                                                          |
| `CamouflageCertCN`         | CN embedded in the ephemeral mTLS certificate (mtls transport only).                                                                |
| `EnableNCSI`               | Boolean to enable NCSI connectivity checking.                                                                                       |
| `Bring2CCReverseProxyPort` | Port used for the Bring2CC reverse proxy.                                                                                           |

> [!NOTE]
> The mesh hop transport is **pluggable**. New transports can be registered via `transport.RegisterTransport()` in an `init()` function without changing any agent mesh logic. Use `transport.AllTransportNames()` to list registered transports at runtime.

### Authentication & Identity

| Key             | Description                                           |
| :-------------- | :---------------------------------------------------- |
| `CAPEM`         | CA certificate from the server.                       |
| `CAFingerprint` | CA certificate fingerprint.                           |
| `AgentUUID`     | Unique identifier (UUID) of the agent.                |
| `AgentUUIDSig`  | Agent UUID signed by the CA.                          |
| `AgentTag`      | Human-readable tag derived from the UUID.             |
| `SSHHostKey`    | SSH private key used by the remote forwarding server. |
