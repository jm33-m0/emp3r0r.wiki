# Introduction

This feature functions similarly to the "teamserver" found in other C2 frameworks, though with some limitations.

- A single client can create only one SSH port forwarding session.
- Due to the nature of the SSH protocol, this feature only works when the C2 service is running on TCP ports.

---

## How to Use

### Server Setup

1. **Prepare a Public Server**: Set up a server with public-facing access.
2. **Install emp3r0r**: Install emp3r0r on the server and initialize the configuration by running:

   ```bash
   emp3r0r
   ```

   This will generate certificates and complete the necessary setup.
3. **Start SSH Relay**: Once configuration is complete, start the SSH relay service on a desired port (e.g., 12345) using:

   ```bash
   emp3r0r -relay_server 12345
   ```

### Client Setup

1. **Install emp3r0r**: Install emp3r0r on the client machine.
2. **Copy Configuration Files**: Copy the `~/.emp3r0r` directory from the server to the local machine.
3. **Connect to Relay Server**: Use the following command to connect to the relay server and forward traffic to the C2 service:

   ```bash
   emp3r0r -connect_relay server_addr:12345 -relayed_port 54321
   ```

   Here, `54321` refers to the C2 service port or any other TCP port that forwards traffic to the emp3r0r C2 service (e.g., the Shadowsocks port).
4. **Wait for the Agent**: Once connected, wait for the agent to come online.
