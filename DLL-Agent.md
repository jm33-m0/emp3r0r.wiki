# DLL Agent

From version [v1.49.0](https://github.com/jm33-m0/emp3r0r/releases/tag/v1.49.0), emp3r0r supports DLL agent and Linux shared object agent. This is a new type of agent that can be loaded into a target process, and it's more stealthy than the traditional agent.

When generating a DLL agent, you need to set `payload_type` to `windows_dll` and `run` it normally. You will get a DLL file to deliver to the target machine. The DLL agent can be loaded into a target process using `rundll32` or `regsvr32`, and it will connect back to the C2 server.

The DLL will be huge, you can pack it with `upx` or use your stager to compress it before delivery.
