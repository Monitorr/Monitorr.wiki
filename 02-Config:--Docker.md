Lasted edited: 08 DEC 17 by @seanvree

**Monitorr is available in the "docker" branch and/or on DockerHub here:  https://hub.docker.com/r/monitorr/monitorr/**


**Usage**:

docker create \

  --name=monitorr \

  --restart=on-failure \

  -v <host path for config:/config \

  -v <host path for logs>:/var/log \

  -e TZ=<timezone> \

  -p 80:80 \

  monitorr/docker-monitorr


**Parameters**:

--name - The name of the container - Call it whatever you want.

--restart=on-failure Container restart mode - Docker attempts to restarts the container if the container returns a non-zero exit code. More info HERE on container restart policies.

-v /home/monitorr/config:/config - Your preferred app data config path, IE: where you're storing the Monitorr config files.

-v /home/monitorr/config/log:/var/log Your preferred app log path, IE: where you're storing the Monitorr, Nginx, and PHP logs.

-e TZ - Your timezone, IE: America/New_York.