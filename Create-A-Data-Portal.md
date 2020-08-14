# Create An Instance of Argonaut

## Overview
We have compiled Argonaut's source code into a Docker container to allow others in the scientific community to easily spin up new data portal instances on their local computers, public servers, or the cloud. To be specific, this Docker image contains a preconfigured LAMP stack (Linux **Ubuntu 16.04**, Apache, MySQL, PHP **7.0**) which contains all the code required to run Argonaut.

## Directions
You can watch our video tutorial on YouTube for step-by-step instructions for how to set up the Argonaut Docker image on AWS here:
[https://www.youtube.com/watch?v=awFLzy0XwXo](https://www.youtube.com/watch?v=awFLzy0XwXo).

*or*

On a PC with the Docker client or Docker toolbox installed:

### Get image off DockerHub
`docker pull coongroup/argonaut:v2.0`

### Run image and create container
`docker run -p 80:80 --name argonaut coongroup/argonaut:v2.0`

Different ports than port 80 can be chosen to allow multiple instances of data portals to be spawned.

### Navigate to Argonaut by using one of the following addresses.

If you are hosting 
#### Locally hosted addresses
localhost (Linux/Windows 10. localhost)

127.0.0.1 (Linux/Windows 10. localhost IPv4 address)

192.168.99.100 (Windows 7. virtual machine IPv4 address. This may depend on your virtual machine configuration)


### Access PhpMyAdmin for database administration

Navigate to the PhpMyAdmin client in your web browser. The first part of the URL, again, depends on your Docker configuration.
`localhost/phpmyadmin`

Default username: `docker_user`
Default password: `2ZLy.evYa[qu=$-6`

These account credentials can easily be update via console commands inside the Docker container.


