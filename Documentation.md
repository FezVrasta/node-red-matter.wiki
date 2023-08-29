## FAQ

- **The pairing process with my controller (Apple Home, Google Home, Alexa, etc) is failing. What can I do?**

  You can try deleting the `~/.node-red/node-red-matter` folder and restart Node-RED to start from scratch, this helped in the past. You can also start Node-RED with `NODE_RED_MATTER_LOG_LEVEL` set to `0` to enable the debug logging in the CLI, it should display something useful to debug your issue.

