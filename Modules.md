# Module JSON Schema (reference)

Single JSON definition drives module execution. Common fields:

```jsonc
{
  "name": "string", // Unique module name (used in UI)
  "description": "string", // Short help text
  "platform": "linux|windows|all", // Target platform
  "arch": "amd64|386|arm64|...", // Target architecture
  "type": "script|binary|coff", // Execution type
  "entry": "path or command", // Entry point (script path, exe name, etc.)
  "args": [
    // Optional generic args
    { "name": "arg1", "type": "string|int|bool|binary", "default": "" }
  ],

  "script": {
    // For script modules
    "lang": "bash|powershell|python",
    "source": "inline|url|file",
    "body": "..."
  },

  "binary": {
    // For native binaries
    "source": "url or local path",
    "filename": "optional override name",
    "workdir": "optional working directory"
  },

  "coff": {
    // For COFF/BOF modules (powered by praetorian-inc/goffloader)
    "source": "url or local path to .o",
    "export": "function name", // e.g., "main" or "go"
    "args": [{ "name": "pid", "WireType": "INT", "Value": 123 }]
  }
}
```

Notes:

- `type` selects which section is used (`script`, `binary`, or `coff`).
- `coff.args` map to `ResolvedCoffArg` and support `WireType`: `LPSTR`, `LPWSTR`, `INT`, `DWORD`, `QWORD`, `SIZE_T`, `HANDLE`, `PORT`, `UINT`, `BOOL`, `BINARY`.
- `source` can be HTTPS or bundled path.

Minimal COFF example:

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

## Linux BOF Support

On Linux, emp3r0r achieves BOF-like modularity by loading ELF object files (`.o`) directly into memory. This allows for stealthy execution of small, specialized modules without touching disk.

The JSON schema remains similar to COFF modules:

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

## In-Memory Helpers

### System Information (`sysinfo`)
The `sysinfo` command (or `!sysinfo` for agent-side use) provides a comprehensive overview of the target system, including OS details, hardware info, and networking configuration, all collected with minimal overhead.

### Memory-Backed File System (`mem://`)
emp3r0r implements a transparent, memory-backed file system for agent operations.
- **Prefix**: Use the `mem://` prefix to target memory storage (e.g., `put local_file mem://remote_name`).
- **Encryption**: Files are transparently encrypted in memory.
- **Auto-spill**: If memory consumption exceeds limits, files automatically spill to encrypted disk storage.
- **PTY Support**: In-memory ELF execution supports full PTY, enabling interactive shells for tools run entirely from memory.
