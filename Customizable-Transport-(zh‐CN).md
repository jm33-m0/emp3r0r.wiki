# 可自定义传输 (Customizable Transport)

emp3r0r 允许用户自定义传输路径和基础设施详情，以便更好地融入合法流量。这些设置在初始 agent 生成期间或通过 `generate` 命令应用。

### 流量整形与路径自定义

虽然侧重于简单性和性能，但 emp3r0r 支持基础的流量整形和路径自定义：

- **自定义路径**：
  - `C2Prefix`：C2 服务器的自定义 WebRoot (替换默认的 `api`)。
  - `CheckInPath`：agent 签到的自定义路径 (替换 `checkin`)。
  - `MsgPath`：消息通信的自定义路径 (替换 `msg`)。
- **User-Agent**：为所有 agent 到 C2 的通信设置自定义 HTTP `User-Agent` 字符串。
- **流量整形**：
  - **抖动 (Jitter)**：在签到间隔中添加随机延迟，以打破可预测的连接模式。
  - **填充 (Padding)**：向消息添加可配置的随机数据填充 (`PaddingMin` 和 `PaddingMax`)，以模糊 payload 大小。
- **自定义标头**：为所有 agent 请求添加任意 HTTP 标头。

这些功能结合 **JA3 指纹识别规避** (通过 uTLS)，使 agent 在具有基础流量分析的环境中保持不被发现。

## 全局加密 (Global Encryption)

所有 C2 流量都使用 **AES-GCM** 和全局预共享密钥 (PSK) 进行透明加密。这确保了无论底层传输方式（HTTP2、KCP 等）如何，都能保证机密性和完整性。

## 配置参考 (Configuration Reference)

以下是 emp3r0r agent 使用的配置键参考。这些通常由生成器自动管理，但了解它们有助于手动自定义。

### 核心连接 (Core Connections)

| 键                 | 描述                                                       |
| :----------------- | :--------------------------------------------------------- |
| `CCAddress`        | C2 服务器地址 (agent 端)。                                 |
| `CCHost`           | C2 服务器主机名。                                          |
| `CCPort`           | C2 服务端口 (启用 TLS)。                                   |
| `C2ChannelMode`    | C2 通道包装模式（`h2conn` 或 `plain_http`）。              |
| `CCTimeout`        | 重新连接 C2 前的等待时间 (毫秒)。                          |
| `C2TransportProxy` | C2 传输代理 (例如 `socks5://1.2.3.4:1080`)。               |
| `CDNProxy`         | 用于基于 CDN 传输的 Websocket 代理（websocket 流程使用）。 |
| `DoHServer`        | 用于域名解析的 DNS over HTTPS 服务器。                     |

> [!TIP]
> `plain_http` 基于 HTTP/1.1，可直接经由 CDN/反向代理转发。该模式下不需要 websocket 桥接（`--cdn2proxy`）。

### 隐蔽与规避 (Stealth & Evasion)

| 键                     | 描述                                   |
| :--------------------- | :------------------------------------- |
| `PreflightURL`         | 用于条件 C2 检查的 URL (混合模式)。    |
| `PreflightMethod`      | 条件 C2 检查的 HTTP 方法 (例如 POST)。 |
| `PreflightHeaders`     | 条件 C2 请求的自定义标头。             |
| `PreflightIntervalMin` | 混合模式下的最小信标间隔 (秒)。        |
| `PreflightIntervalMax` | 混合模式下的最大信标间隔 (秒)。        |
| `Jitter`               | 签到间隔的抖动百分比。                 |
| `PaddingMin`           | 消息的最小随机数据填充。               |
| `PaddingMax`           | 消息的最大随机数据填充。               |
| `ModulePath`           | 用于模块执行的系统库覆盖路径。         |
| `IsRunByStager`        | 指示 agent 是否由 stager 管理。        |

### 可自定义传输 (Customizable Transport)

| 键            | 描述                                   |
| :------------ | :------------------------------------- |
| `C2Prefix`    | C2 服务器自定义 WebRoot (替换 `api`)。 |
| `CheckInPath` | 自定义签到路径 (替换 `checkin`)。      |
| `MsgPath`     | 自定义消息路径 (替换 `msg`)。          |
| `UserAgent`   | 自定义 HTTP User-Agent 字符串。        |
| `C2Headers`   | 在请求中包含的自定义 HTTP 标头映射。   |

### 服务与端口 (Services & Ports)

| 键                          | 描述                                               |
| :-------------------------- | :------------------------------------------------- |
| `AgentSocksServerPort`      | agent 端 SOCKS5 代理服务器端口。                   |
| `AgentSocksTimeout`         | agent 端 SOCKS5 服务器超时 (0 为禁用)。            |
| `StagerHTTPListenerPort`    | stager HTTP 服务器端口。                           |
| `Password`                  | Shadowsocks、SOCKS5 和 SSH 服务器的密码。          |
| `ShadowsocksLocalSocksPort` | Shadowsocks 的 SOCKS5 端口。                       |
| `ShadowsocksServerPort`     | Shadowsocks 代理的服务端口。                       |
| `KCPServerPort`             | KCP 服务端口。                                     |
| `KCPClientPort`             | KCP 客户端端口。                                   |
| `UseKCP`                    | 是否在 Shadowsocks 传输中启用 KCP。                |
| `SSHDShellPort`             | 交互式 SSH shell 端口。                            |
| `MeshGossipPort`            | 用于 gossip (memberlist) 发现引擎的 UDP/TCP 端口。 |

### Mesh 网络 (P2P)

| 键                         | 描述                                                                                    |
| :------------------------- | :-------------------------------------------------------------------------------------- |
| `IsP2PEnabled`             | 是否启用 P2P mesh 栈。                                                                  |
| `IsDirectC2Enabled`        | 是否启用网关模式 (P2P + 直接 C2 访问 + 预检)。                                          |
| `InitialPeers`             | 初始 gossip 引导节点列表 (例如 `["1.2.3.4:7946"]`)。                                    |
| `P2PTransport`             | Mesh 跳转传输名称，由传输注册表在运行时解析。默认：`mtls`（伪装 mTLS）。也支持：`kcp`。 |
| `CamouflageCertOrg`        | 嵌入临时 mTLS 证书的组织名称（仅 mtls 传输）。                                          |
| `CamouflageCertCN`         | 嵌入临时 mTLS 证书的 CN（仅 mtls 传输）。                                               |
| `EnableNCSI`               | 是否启用 NCSI 连接检查。                                                                |
| `Bring2CCReverseProxyPort` | 用于 Bring2CC 反向代理的端口。                                                          |

> [!NOTE]
> Mesh 跳转传输是**插件化**的。可通过在 `init()` 函数中调用 `transport.RegisterTransport()` 注册新传输，无需修改任何 mesh 逻辑。运行时用 `transport.AllTransportNames()` 列出所有已注册传输。

### 身份验证与标识 (Authentication & Identity)

| 键              | 描述                            |
| :-------------- | :------------------------------ |
| `CAPEM`         | 来自服务器的 CA 证书。          |
| `CAFingerprint` | CA 证书指纹。                   |
| `AgentUUID`     | agent 的唯一标识符 (UUID)。     |
| `AgentUUIDSig`  | 由 CA 签名的 Agent UUID。       |
| `AgentTag`      | 从 UUID 派生的人类可读标签。    |
| `SSHHostKey`    | 远程转发服务器使用的 SSH 私钥。 |
