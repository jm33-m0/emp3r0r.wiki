# Generating `emp3r0r` Agent in Shellcode Form

`emp3r0r` supports generating its agent in shellcode format using the **[[Donut](https://github.com/TheWover/donut)](https://github.com/TheWover/donut)** framework. Follow these steps:

1. **Setup**:  
   Prepare your environment by configuring the agent build options as you would for a regular agent.

2. **Generate Shellcode**:  
   - Use the `gen_agent` command.  
   - Adjust any required configurable options.  
   - Execute the `run` command.

3. **Output**:  
   After running the above, you'll find a file with a `.bin` suffix in your output directory.  
   - This file contains the **compressed raw shellcode** for the `emp3r0r` agent.

4. **Custom Shellcode Loader**:  
   Users need to write their **own shellcode loaders** to:
   - Download the agent shellcode.  
   - Execute the shellcode in memory.  

5. **Usage**:  
   Integrate the shellcode into your custom loader to suit your operational needs.