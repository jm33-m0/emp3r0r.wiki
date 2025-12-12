# emp3r0r HTTP 监听器：概述与使用场景

emp3r0r 框架提供两种类型的 HTTP 监听器：

1. **普通 HTTP 监听器**：直接提供未加密、未压缩的 payload。
2. **AES+Deflate HTTP 监听器**：对 payload 进行压缩和加密，以增强安全性和效率。

## 功能特点

- **独立监听器程序**：可在任何系统上部署的独立程序 ([core/cmd/listener](https://github.com/jm33-m0/emp3r0r/tree/master/core/cmd/listener))。
- **Listener 模块**：集成在 emp3r0r agent 中的内置 `listener` 模块，用于横向移动。

## 何时使用 HTTP 监听器

### 分阶段 Payload 投递（初始部署）

- **推荐部署方式**：将独立监听器部署在*非 C2 服务器*的系统上，以提高操作安全性。
- **最佳配置**：使用 `http_aes_compressed` 监听器以增强安全性。
- **Stager**：使用 [Linux Stager](<Linux-Stager-(zh‐CN).md>) 下载并执行 payload。
  - stager 源代码位于 [`core/modules/stager/stager.c`](https://github.com/jm33-m0/emp3r0r/blob/master/core/modules/stager/stager.c)。

### 横向移动中的 Payload 投递

- **适用场景**：当 C2 连接较慢且需要快速在内网中部署 agent 时。
- **工作流程**：
  1. 将 emp3r0r agent payload（如可执行文件或共享库）上传到跳板机。
  2. 在跳板机上使用控制台启用 `listener` 模块。
  3. 将 payload 投递到内网其他主机，操作与初始投递过程相同。

## 使用方法

### 独立监听器

如果您使用 `build.sh --install` 安装了 emp3r0r，监听器将以 `emp3r0r-listener` 的形式在您的 PATH 中可用。

```bash
emp3r0r-listener --stager /path/to/agent --port 8080 --key my_secret_key
```

否则，您可以手动编译它：

```bash
cd core/cmd/listener
go build -o listener
./listener --stager /path/to/agent --port 8080 --key my_secret_key
```

> **注意**：独立监听器是初始访问的首选，因为它可以保持您的 C2 基础设施隐藏且短暂。

### Listener 模块

在 emp3r0r 控制台中：

```bash
use listener
set listener http_aes_compressed
set port 8080
set payload /tmp/agent
set compression on
set passphrase my_secret_key
run
```
