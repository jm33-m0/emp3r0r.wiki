# Agent 端代理与端口映射

## v4 状态

端口映射 / 端口转发相关工作流在 v4 中已移除。

这包括历史上通过模块或命令把 agent 侧端口映射回 C2 侧的流程。

## 建议替代方案

- 对隔离网段可达性，使用 P2P mesh 路由（`--p2p`，可选 `--direct-c2`）。
- 当目标无法直连 C2 时，使用 `bring2cc` 反向隧道工作流。
- 横向移动与内网投递，使用 `listener` + stager。

## 传输说明

如果需要 CDN 前置但不走 websocket 桥接，请使用 `--c2-channel-mode plain_http`。
`plain_http` 基于 HTTP/1.1，可被 CDN/反向代理直接转发，不需要 `--cdn2proxy`。
