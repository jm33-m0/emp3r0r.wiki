# 模块 JSON 模式 (参考)

单个 JSON 定义驱动模块执行。常用字段：

```jsonc
{
  "name": "string", // 唯一的模块名称 (用于 UI)
  "description": "string", // 短帮助文本
  "platform": "linux|windows|all", // 目标平台
  "arch": "amd64|386|arm64|...", // 目标架构
  "type": "script|binary|coff", // 执行类型
  "entry": "路径或命令", // 入口点 (脚本路径、可执行文件名称等)
  "args": [
    // 可选的通用参数
    { "name": "arg1", "type": "string|int|bool|binary", "default": "" }
  ],

  "script": {
    // 用于脚本模块
    "lang": "bash|powershell|python",
    "source": "inline|url|file",
    "body": "..."
  },

  "binary": {
    // 用于原生二进制文件
    "source": "URL 或本地路径",
    "filename": "可选的覆盖名称",
    "workdir": "可选的工作目录"
  },

  "coff": {
    // 用于 COFF/BOF 模块 (由 praetorian-inc/goffloader 驱动)
    "source": "URL 或本地路径到 .o 文件",
    "export": "导出函数名称", // 例如 "main" 或 "go"
    "args": [{ "name": "pid", "WireType": "INT", "Value": 123 }]
  }
}
```

注意：

- `type` 选择使用的部分 (`script`, `binary`, 或 `coff`)。
- `coff.args` 映射到 `ResolvedCoffArg` 并支持 `WireType`: `LPSTR`, `LPWSTR`, `INT`, `DWORD`, `QWORD`, `SIZE_T`, `HANDLE`, `PORT`, `UINT`, `BOOL`, `BINARY`。
- `source` 可以是 HTTPS 或捆绑路径。

最小 COFF 示例：

```json
{
  "name": "whoami_bof",
  "platform": "windows",
  "arch": "amd64",
  "type": "coff",
  "coff": {
    "source": "https://example.com/whoami.x64.o",
    "export": "main",
    "args": []
  }
}
```

## Linux BOF 支持

在 Linux 上，emp3r0r 通过将 ELF 对象文件 (`.o`) 直接加载到内存中来实现类似于 BOF 的模块化。这允许在不接触磁盘的情况下隐蔽地执行小型专用模块。

JSON 模式与 COFF 模块保持一致：

```json
{
  "name": "linux_bof_module",
  "platform": "linux",
  "arch": "amd64",
  "type": "coff",
  "coff": {
    "source": "local_bof.o",
    "export": "go",
    "args": []
  }
}
```

## 内存辅助功能

### 系统信息 (`sysinfo`)
`sysinfo` 命令 (或者 agent 端的 `!sysinfo`) 提供目标系统的全面概览，包括操作系统详情、硬件信息和网络配置，所有这些都以极小的开销收集。

### 内存支持的文件系统 (`mem://`)
emp3r0r 为 agent 操作实现了一个透明的、由内存支持的文件系统。
- **前缀**：使用 `mem://` 前缀来指定内存存储 (例如 `put local_file mem://remote_name`)。
- **加密**：文件在内存中透明加密。
- **自动溢出**：如果内存消耗超过限制，文件会自动溢出到加密的磁盘存储中。
- **PTY 支持**：内存中的 ELF 执行支持完整的 PTY，允许为完全从内存运行的工具提供交互式 shell。
