## FAQ

- **The pairing process with my controller (Apple Home, Google Home, Alexa, etc) is failing. What can I do?**

  This can happen for many reasons:
  
  - Uou can try deleting the Matter server node from Node-RED and create a new one, this will let you start from scratch.  
  - Make sure your router supports IPv6 and has it enabled.
  - If possible, try to pair a "real" Matter device to sort out any issues with your environment.
  - You can also start Node-RED with `NODE_RED_MATTER_LOG_LEVEL` set to `0` to enable the debug logging in the CLI, it should display something useful to debug your issue. Feel free to open an issue on this repository with the full logs.

