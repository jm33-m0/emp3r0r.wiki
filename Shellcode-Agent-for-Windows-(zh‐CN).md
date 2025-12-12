# 以 Shellcode 形式生成 `emp3r0r` Agent

`emp3r0r` 支持使用 **[Donut](https://github.com/TheWover/donut)** 框架以 shellcode 格式生成其 agent。请按照以下步骤操作：

## 设置

通过配置 agent 构建选项来准备环境，就像配置常规 agent 一样。

## 生成 Shellcode

- 使用 `windows_executable` 类型运行 `generate` 命令。
- 此 payload 类型会自动处理 shellcode 生成。

```bash
generate --type windows_executable --arch amd64
```

## 输出

运行上述命令后，您将在输出目录 `~/.emp3r0r` 中找到一个后缀为 `.bin` 的文件。

- 此文件包含 `emp3r0r` agent 的 **压缩原始 shellcode**。

## 自定义 Shellcode 加载器

用户需要编写自己的 **shellcode 加载器** 来：

- 下载 agent shellcode。
- 在内存中执行 shellcode。

## 使用方法

将 shellcode 集成到您的自定义加载器中，以满足您的操作需求。
