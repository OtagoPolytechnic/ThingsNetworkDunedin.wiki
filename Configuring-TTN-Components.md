## Requirments
* Ubuntu 14.04/16.04 Server
* [Docker](https://www.docker.com)
* [Docker-Compose](https://github.com/docker/compose)
* [TTN Docker-Compose file](https://github.com/OtagoPolytechnic/ThingsNetworkDunedin/blob/master/ttn_workspace/docker-compose.yml)

This guide will setup the 3 core components (Router, Broker, Handler) required to run TTN locally (for testing/private 
use), we will use docker as a way to manage the 3 components so they can all run on a single machine but behave as if they were running separately, Docker does this with containers you can learn more about Docker [here](https://www.docker.com/what-docker).

## Setup Steps
1. Download and setup Docker on the server by running the setup script [here](https://get.docker.com/) with the following command `curl -sSL https://get.docker.com/ | sh`
2. Download and install Docker-Compose by following the instructions on their GitHub [here](https://github.com/docker/compose/releases)   
***Note you may need to run as root which you can do by running `sudo -i`
The commands to install docker-compose should be similar to this: (This is for version 1.9.0)
```
curl -L https://github.com/docker/compose/releases/download/1.9.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
3. Download a copy of the docker-compose.yml file(linked above), and store it in a folder called `ttn_workspace` or clone this repo.
4. Build the Containers and start up the components by running `docker-compose up`.
5. The log output from each of the 3 components will now be shown in STDOUT.

## Docker-Compose Tips
* To Stop the containers running press `CTRL + C`(Only if the log output is visible) 
* To Stop the containers running run `docker-compose stop`
* To Start the containers without the log visible run `docker-compose up -d`
* To View the last 100 entries in the log with time-stamps and continue to follow the log run `docker-compose logs --tail=100 -f -t`