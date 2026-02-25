Welcome to the emp3r0r wiki!

emp3r0r is a post-exploitation framework for Linux systems.

## Documentation

-   [Getting Started](https://github.com/jm33-m0/emp3r0r/wiki/Getting-started)
-   [Workflow](https://github.com/jm33-m0/emp3r0r/wiki/Workflow) - Overview of how to use emp3r0r.
-   [Console Interface](https://github.com/jm33-m0/emp3r0r/wiki/Console-Interface) - Guide to the command-line interface.
-   [Linux Stager](https://github.com/jm33-m0/emp3r0r/wiki/Linux-Stager) - Using the stager for payload delivery.
-   [Listener](https://github.com/jm33-m0/emp3r0r/wiki/Listener) - Setting up HTTP listeners.
-   [Agent Side Proxy and Port Mapping](https://github.com/jm33-m0/emp3r0r/wiki/Agent-Side-Proxy-and-Port-Mapping)
-   [Modules](https://github.com/jm33-m0/emp3r0r/wiki/Modules) - JSON schema and in-memory features.
-   [Terminal UI](https://github.com/jm33-m0/emp3r0r/wiki/Terminal-UI)
-   [Customizable Transport](https://github.com/jm33-m0/emp3r0r/wiki/Customizable-Transport) - Configuration reference and transport customization.

## Features

-   **Advanced Stealth**: Designed to be stealthy and hard to detect, featuring:
    -   **Shared Memory Execution**: Stager-managed agent execution with process resumption.
    -   **Module Stomping**: Configurable library stomping for in-memory module execution.
    -   **XOR Obfuscation**: Periodic payload rotation to obfuscate the stager while idle.
-   **Modules**: Extensible module system supporting scripts, native binaries, and **Linux/Windows BOFs**.
-   **Pivoting**: Built-in proxy and port forwarding with **P2P mesh network** (pluggable transport: default `mtls`, also `kcp`), customizable transport paths, and traffic shaping.

