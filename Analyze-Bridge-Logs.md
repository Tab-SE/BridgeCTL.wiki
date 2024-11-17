BridgeCTL provides a convenient and powerful log viewer for bridge logs.

You can analyze logs from a Bridge container running in local Docker or in a remote Kubernetes cluster. You can even analyze bridge logs for Windows bridge agents.

Capabilities
- Filter logs by severity, log file type, log event type, or any arbitrary text like "failed to refresh datasource".
- Ability for BridgeCtl to zip up bridge logs and download a single zip file.
- Search logs in-place in Docker or Kubernetes.

![BridgeCTL Log Viewer](assets/logs3.png)

Future Features:
- Ability to configure bridge agents to upload bridge logs to a custom instance of Splunk
