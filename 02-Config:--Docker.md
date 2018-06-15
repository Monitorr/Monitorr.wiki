# Docker Configuration:


- **Monitorr is available in the "docker" branch and/or on DockerHub here:  https://hub.docker.com/r/monitorr/monitorr/**
- **Please refer to the "Initial Configuration" wiki page for further configuration instructions** after the Docker container is installed:  https://github.com/Monitorr/Monitorr/wiki/01-Config:--Initial-configuration

## **Usage**:

    docker create \
        --name=monitorr \
        --restart=on-failure \
        -v <host path for app data>:/app \
        -e TZ=<timezone> \
        -e PGID=<groupid> \
        -e PUID=<userid> \
        -p 80:80 \
        monitorr/docker-monitorr


## **Parameters**:

* --name - The name of the container - Call it whatever you want.

* --restart=on-failure Container restart mode - Docker attempts to restarts the container if the container returns a non-zero exit code.

* -v /home/monitorr/app:/app - Your preferred app data config path, IE: where you're storing the Monitorr config files.

* -e TZ - Your timezone, IE: America/New_York.

* -e PGID=1001 - Your User group ID

* -e PUID=1001 - Your User ID

## **Docker / NGINX webserver config:**

- If using NGINX as your webserver, below is an example of the config file for your NGINX Monitorr block:

```
location /monitorr
{
		proxy_pass http://10.0.0.11:4078/monitorr;
		add_header X-Frame-Options SAMEORIGIN;
		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```




***

**If you need help, please join us on DISCORD here**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)

_Lasted edited by @seanvree: 14 JUN 2018_