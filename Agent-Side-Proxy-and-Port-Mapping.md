# Socks5 Proxy Server

## How it works

You can launch a SOCKS5 proxy server on the agent side with randomly generated username and password, then map its port back to the Control Center (CC). Suppose your CC can be reached via the IP address `1.2.3.4`, the resulting proxy configuration URL would be:

`socks5://username:password@1.2.3.4:port`

You can then use this proxy to access network resources on the agent side.

## How to use it

1. Type `use run_proxy`.
2. Set the `port` you want (e.g., `8080`).
3. (Optional) Set `bind_addr` to bind to a specific interface (default `127.0.0.1`).
4. Type `run`.
5. The proxy server requires authentication. The username is the `ShadowsocksLocalSocksPort` and the password is the `Password` defined in your `emp3r0r.json` config file (or `RuntimeConfig`).
6. Now, you can use the proxy with the URL format: `socks5://username:password@1.2.3.4:8080`.

If DNS over HTTPS (DoH) is enabled, the SOCKS5 server on the agent side will use it to resolve domain names.

---

## TCP/UDP Port Forwarding/Mapping

### Map Agent-Side Port to C2 Side

To map a port from the agent side to the C2 side:

1. Type `use port_fwd`.
2. Set the protocol to `tcp` or `udp` (Note: `udp` is currently not supported for reverse port mapping).
3. Set the destination address in the format `ip:port`.
4. Specify a port that emp3r0r listens to on the localhost.
5. (Optional) Set `bind_addr` to bind to a specific interface (default `127.0.0.1`).

### Map C2-Side Port to Agent Side

To reverse the direction of port mapping (from C2 to agent):

1. Type `set switch reverse` to change the direction.
2. Configure other necessary options as required.
