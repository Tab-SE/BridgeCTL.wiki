BridgeCTL also supports automation scenarios where you don't want an interactive UI, you just want to build and run bridge containers from the command-line. You can build bridge images, run bridge container, and remove bridge containers.

## Examples
- Build bridge image with docker

  `bridgectl --build`  


- Start a bridge container in local docker using the most recenly built bridge image.

  `bridgectl --run --token t1` 


- Remove a bridge container in local docker

  `bridgectl --remove --token t2` 



Note that the `bridgectl/config/bridge_settings.yml`, `bridge_tokens.yml` and `app_settings.yml` should be populated before running bridgectl with command-line parameters.

When running the `bridgectl` with any parameters, the above commands will be executed directly. When started without parameters, the bridgectl interactive command-line wizard will provide a menu of options like "Start UI", etc.

