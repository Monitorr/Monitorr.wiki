Lasted edited: 03 APR 18 by @jonfinley

**Monitorr is available in the "docker" branch and/or on DockerHub here:  https://hub.docker.com/r/monitorr/monitorr/**


**Usage**:

    docker create \
        --name=monitorr \
        --restart=on-failure \
        -v <host path for app data>:/app \
        -e TZ=<timezone> \
        -e PGID=<groupid> \
        -e PUID=<userid> \
        -p 80:80 \
        monitorr/docker-monitorr


**Parameters**:

--name - The name of the container - Call it whatever you want.

--restart=on-failure Container restart mode - Docker attempts to restarts the container if the container returns a non-zero exit code. More info HERE on container restart policies.

-v /home/monitorr/app:/app - Your preferred app data config path, IE: where you're storing the Monitorr config files.

-e TZ - Your timezone, IE: America/New_York.

-e PGID=1001 - Your User group ID

-e PUID=1001 - Your User ID

**Please refer to the "Initial Configuration" wiki page for further configuration instructions** after the Docker container is installed.  https://github.com/Monitorr/Monitorr/wiki/01-Config:--Initial-configuration