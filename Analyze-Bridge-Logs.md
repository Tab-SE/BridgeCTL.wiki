BridgeCTL provides a convenient and powerful log viewer for bridge logs.

You can analyze logs from a Bridge container running in local Docker or in a remote Kubernetes cluster. You can even analyze bridge logs for Windows bridge agents.

Capabilities
- Ability for BridgeCtl to zip up bridge logs and download a single zip file.
- Ability to search logs and find terms like "failed to refresh datasource" as listed in this [troubleshooting(https://confluence.internal.salesforce.com/display/cesupport/Searching+Tableau+Bridge+Logs) guide
- Filter logs by job id, bridge client name, data source search field, or other keywords.

![image](https://raw.githubusercontent.com/wiki/Tab-SE/BridgeCTL/assets/logs3.png)
asset
![Alt text](assets/logs3.png)

Future Features:
- Ability to configure bridge agents to upload bridge logs to a custom instance of Splunk
