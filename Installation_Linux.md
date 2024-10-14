[![Community Supported](https://img.shields.io/badge/Support%20Level-Community%20Supported-457387.svg)](https://www.tableau.com/support-levels-it-and-developer-tools)
[![GitHub](https://img.shields.io/badge/license-MIT-brightgreen.svg)](https://raw.githubusercontent.com/Tableau/TabPy/master/LICENSE)
# Installation on RHEL9 and Ubuntu 22.04


## Installation on RHEL9 and Ubuntu 22.04
BridgeCTL should technically work on any Linux distro with Python3.10 or newer and Docker or Podman installed. However, we only test on 
RHEL9 and latest Ubuntu LTS (currently 22.04).


## Prerequisites 
- Python >= 3.10
- Python3-venv
- Podman or Docker


## Install Podman

[Podman](https://docs.podman.io/en/latest/) as a drop-in alternative to Docker available in Ubuntu and RHEL repositories. Podman installation is easier and packages are maintained by Redhat and Ubuntu maintainers. Podman is also fully compatible with Docker and all docker commands are available. However, you can also use Docker if you prefer it, skip to the next section.


### Podman on RHEL9

```bash
sudo dnf -y install podman-docker
``` 


### Podman on Ubuntu 22.04

```bash
sudo apt -y update
sudo apt -y install podman-docker
```


### Podman without root
> Running BridgeCTL as root is not the best idea. We need to allow current user to run Podman containers without root privileges. More details in [Podman github tutorials](https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md)

```bash
sudo usermod --add-subuids 100000-165536 --add-subgids 100000-165536 $USER
``` 


### (Alternatively) Docker on Ubuntu or RHEL9
Follow official Docker Instructions for [Ubuntu](https://docs.docker.com/engine/install/ubuntu) or [RHEL](https://docs.docker.com/engine/install/rhel).


### (Alternatively) Docker without root
> Running BridgeCTL as root is not the best idea. We need to allow current user to run Docker containers without root privileges, by adding user to the docker group

```bash
sudo usermod -a -G docker $USER
newgrp docker
```


## Install Python3.10 or newer

### Python dependencies on RHEL9
RHEL9 comes with Python 3.9.x preinstalled, but Python 3.11.x is available in repository.
```bash
sudo dnf -y install python3.11
```

In RHEL, the python3-venv is bundled in the python3.11 package. No need to install it separately.
> **Note:** Keep in mind that Python 3.9.x is still installed and will be used as alias for python3 command. We need to execute python3.11 explicitly (or change the alias).


### Python dependencies on Ubuntu 22.04
Ubuntu 22.04 comes with Python 3.10 instlled. However, python3-venv is not not bundled with it as in RHEL.
```bash
sudo apt update
sudo apt -y install python3-venv
```


## Install BridgeCTL
BridgeCTL is easy to install. Just download and run the bridgectl_setup.py script using the following two commands:


### Download BridgeCTL:
```bash
curl -OL https://github.com/tab-se/bridgectl/releases/download/setup/bridgectl_setup.py
```


### Install BridgeCTL:
On RHEL9 use the explicit version of python (python3.11 in this case)
```bash
python3.11 bridgectl_setup.py
```

On Ubuntu 22.04 we can use python3 command as it points to python3.10
```bash
python3 bridgectl_setup.py
```

If installation is successful you should see menu bellow, you can head to the [Usage](Usage) section for more detail:
```
starting BridgeCTL
___________     ___.   .__                                
\__    ___/____ \_ |__ |  |   ____ _____   __ __ 
  |    |  \__  \ | __ \|  | _/ __ \\__  \ |  |  \ 
  |    |   / __ \| \_\ \  |_\  ___/ / __ \|  |  /
  |____|  (____  /___  /____/\___  >____  /____/ 
               \/    \/          \/     \/ 

Bridge CTL - A utility to build, run and monitor Tableau Bridge Agents in Containers
BridgeCTL version 2.3.19 is up-to-date

App settings not found. Creating new ...
created new config at /home/ubuntu/bridgectl/config/bridge_settings.yml
? Main Menu (Use arrow keys)
 » Start UI
   Stop UI
   Edit App Settings
   Help ->
   Quit
```
