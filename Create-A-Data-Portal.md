# Create A Data Portal

## Overview
We have compiled MS-Portal's source code into a Docker container to allow others in the scientific community to easily spin up new data portal instances on their local computers, public servers, or the cloud. To be specific, this Docker image contains a preconfigured LAMP stack (Linux **Ubuntu 16.04**, Apache, MySQL, PHP **7.0**) which runs MS-Portal.

## Directions
Run the following commands in docker to get MS-Portal running on any computer running docker:

### Get image off DockerHub
docker pull dbrademan/ms-portal

### Run image and create container
docker run -p 80:80 --name ms_portal dbrademan/ms-portal
Different ports than port 80 can be chosen to allow multiple instances of data portals to be spawned.

### Navigate to MS-Portal by using one of the following addresses
localhost/main.php (Linux/Windows 10. localhost)

127.0.0.1/main.php (Linux/Windows 10. localhost IPv4 address)

192.168.99.100/main.php (Windows 7. virtual machine IPv4 address. This may depend on your virtual machine configuration)