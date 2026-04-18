Welcome to the emp3r0r wiki!

emp3r0r is a post-exploitation framework for Linux systems.

This wiki tracks the **v4** runtime and command behavior.

## Documentation

- [Getting Started](https://github.com/jm33-m0/emp3r0r/wiki/Getting-started)
- [Workflow](https://github.com/jm33-m0/emp3r0r/wiki/Workflow) - Overview of how to use emp3r0r.
- [Console Interface](https://github.com/jm33-m0/emp3r0r/wiki/Console-Interface) - Guide to the command-line interface.
- [Linux Stager](https://github.com/jm33-m0/emp3r0r/wiki/Linux-Stager) - Using the stager for payload delivery.
- [Listener](https://github.com/jm33-m0/emp3r0r/wiki/Listener) - Setting up HTTP listeners.
- [Modules](https://github.com/jm33-m0/emp3r0r/wiki/Modules) - JSON schema and in-memory features.
- [Terminal UI](https://github.com/jm33-m0/emp3r0r/wiki/Terminal-UI)
- [Customizable Transport](https://github.com/jm33-m0/emp3r0r/wiki/Customizable-Transport) - Configuration reference and transport customization.

## Features

- **Advanced Stealth**: Designed to be stealthy and hard to detect, featuring:
  - **Shared Memory Execution**: Stager-managed agent execution with process resumption.
  - **Module Stomping**: Configurable library stomping for in-memory module execution.
  - **XOR Obfuscation**: Periodic payload rotation to obfuscate the stager while idle.
- **Modules**: Extensible module system exposed as literal root commands (`<module_name> --flags`) with Cobra completion.
- **Zero-trust C2 Core**: Strict TOFU identity pinning, fail-closed route validation, replay protection, and single-session admission.
- **Pivoting**: **P2P mesh networking** (pluggable hop transport: default `mtls`, optional `kcp`) plus reverse-tunnel workflows for isolated networks.
