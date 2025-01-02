BridgeCTL also supports batch mode for automation scenarios where you don't want an interactive UI, you just want to build and run bridge containers from the command-line. 

--build  to build the bridge image
--run  to run a new container. Requires the name of a token from tokens.yml
Examples

`bridgectl --build` build bridge image with docker

`bridgectl --run --token t1` start a bridge container in local docker using the most recenly built bridge image.

`bridgectl --remove --token t2` remove a bridge container in local docker



Note that the `bridgectl/config/bridge_settings.yml`, `bridge_tokens.yml` and `app_settings.yml` should be populated before running bridgectl with command-line parameters.
