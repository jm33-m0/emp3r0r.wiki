欢迎来到 emp3r0r wiki！

emp3r0r 是一个针对 Linux 系统的后渗透框架。

## 文档

- [入门指南](<Getting-started-(zh‐CN)>)
- [工作流程](<Workflow-(zh‐CN)>) - 如何使用 emp3r0r 的概述。
- [控制台接口](<Console-Interface-(zh‐CN)>) - 命令行界面指南。
- [Linux Stager](<Linux-Stager-(zh‐CN)>) - 使用 stager 进行 payload 投递。
- [监听器](<Listener-(zh‐CN)>) - 设置 HTTP 监听器。
- [Agent 端代理和端口映射](<Agent-Side-Proxy-and-Port-Mapping-(zh‐CN)>)
- [模块](<Modules-(zh‐CN)>) - 模块 JSON 模式与辅助功能。
- [终端 UI](<Terminal-UI-(zh‐CN)>)
- [可自定义传输](<Customizable-Transport-(zh‐CN)>) - 配置参考与传输自定义。

## 特性

- **高级隐蔽性**：设计为隐蔽且难以检测，具有：
    - **共享内存执行**：由 stager 管理的 agent 执行，支持进程恢复。
    - **模块覆盖 (Module Stomping)**：可配置的库覆盖，用于内存中模块执行。
    - **XOR 混淆**：周期性 payload 旋转，在空闲时混淆 stager。
- **模块化**：可扩展的模块系统，支持脚本、原生二进制文件以及 **Linux/Windows BOF**。
- **跳板**：内置代理和端口转发，支持 **P2P mesh 网络**、自定义传输路径和流量整形。
