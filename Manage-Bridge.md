Manage bridge page shows the local docker bridge containers and provides commands to view metadata about these bridge containers and perform common administrative tasks.

## Bridge Container Details
Press the details button to show metadata about the running container including the name of the image used, the drivers installed, resource utilization, and how long the container has been running. 

## Bridge logs
Press the Logs button to view the stdout docker logs for the container which provides a summary of refresh jobs recently run in the bridge agent container.

## Remove container
This will stop and remove the local bridge docker container then call the tableau cloud api to unregister the bridge agent.

## Bridge Client Configuration