# how to build

## CC (Command and Control)

This program includes a terminal UI, allowing you to navigate through emp3r0r's features and control your targets (agents)

Currently, emp3r0r supports:

- Direct agent to CC connection using HTTP2
- Connection through TOR via external TOR proxy
- Connection through CDN using websocket, no external program needed

### Direct connection

Under `./core`, run `build.py` like this:

```bash
❯ ./build.py cc                                                                                                
CC server address (domain name or ip address): 1.2.3.4                                                         
[!] Generating new certs...                                                                                    
>> creating serial
...
```

`1.2.3.4` should be the actual domain/IP address of your CC server, and it has to be reachable for your agents

To run your CC server: `./emp3r0r`

PS I suggest you have `tmux` installed before using the CC program

### TOR

To use TOR, you have to [set up a hidden service](https://community.torproject.org/onion-services/setup/) first

Note: TOR hidden service doesn't need a public IP address to work, you can just run your service from anywhere

Assuming your hidden service is configured as:

```conf
# /etc/tor/torrc
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 443 127.0.0.1:8000
```
TOR domain name:

```bash
❯ sudo cat /var/lib/tor/hidden_service/hostname
cc.onion
```

When your hidden service is ready, you can build CC program like this:

```bash
❯ ./build.py cc                                                                                                
CC server address (domain name or ip address): cc.onion  
[!] Generating new certs...                                                                                    
>> creating serial
...
```
