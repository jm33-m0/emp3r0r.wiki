# emp3r0r HTTP Listener: Overview and Use Cases

The emp3r0r framework provides two types of HTTP listeners:

1. **Plain HTTP Listener**: Serves the payload without encryption or compression.
2. **AES+Deflate HTTP Listener**: Compresses and encrypts the payload for added security and efficiency.

## Features

- **Standalone Listener**: A standalone program ([core/cmd/listener](https://github.com/jm33-m0/emp3r0r/tree/master/core/cmd/listener)) deployable on any system.
- **Listener Module**: A built-in `listener` module integrated into the emp3r0r agent for pivoting.

## When to Use the HTTP Listener

### Staged Payload Delivery (Initial Deployment)

- **Recommended Deployment**: Use the standalone listener on a system _other than the C2 server_ for better operational security.
- **Optimal Configuration**: Employ the `http_aes_compressed` listener for enhanced security.
- **Stager**: Use the [Linux Stager](Linux-Stager.md) to download and execute the payload.
  - The stager source code is located in [`core/modules/stager/stager.c`](https://github.com/jm33-m0/emp3r0r/blob/master/core/modules/stager/stager.c).

### Payload Delivery During Lateral Movement

- **Use Case**: Ideal when C2 connection is slow, and rapid deployment of agents is critical.
- **Workflow**:
  1. Upload the emp3r0r agent payload (e.g., executable or shared library) to a foothold machine.
  2. Activate the `listener` module on the foothold machine using the console.
  3. Deliver the payload to other hosts within the internal network, mirroring the initial delivery process.

## Usage

### Standalone Listener

If you installed emp3r0r using `build.sh --install`, the listener is available as `emp3r0r-listener` in your PATH.

```bash
emp3r0r-listener --stager /path/to/agent --port 8080 --key my_secret_key
```

Otherwise, you can compile it manually:

```bash
cd core/cmd/listener
go build -o listener
./listener --stager /path/to/agent --port 8080 --key my_secret_key
```

> **Note**: The standalone listener is preferred for initial access as it keeps your C2 infrastructure hidden and ephemeral.

### Listener Module

From the emp3r0r console:

```bash
use listener
set listener http_aes_compressed
set port 8080
set payload /tmp/agent
set compression on
set passphrase my_secret_key
run
```
