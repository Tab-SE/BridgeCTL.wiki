
![image](https://github.com/user-attachments/assets/4e62e056-7996-45a6-a02e-d1caaf356af2)

![image](https://github.com/user-attachments/assets/a6cb1de7-57fb-415d-a6f9-f9ab7d55918f)

# Building Bridge Images with BridgeCTL

BridgeCTL simplifies the process of building Tableau Bridge container images by automating several key steps, including driver installation, security configuration, and Bridge software installation.

## Overview

BridgeCTL automates the following aspects of the image building process:
- Downloads and installs the latest Tableau Bridge RPM
- Configures container security and user permissions
- Manages UNC path mappings
- Integrates database drivers through the Driver Caddy framework

## Prerequisites

Before building a Bridge image, ensure you have:
- BridgeCTL installed on your system
- Docker installed and running
- Internet access to download Bridge software and drivers
- Sufficient permissions to build Docker images


