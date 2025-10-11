>  If you have your own server or host, it is recommended to use scripts to install directly.
> ```bash
> [root@www ~]# du -sh data/* #You might need this much storage, but if you need more to store the update data of the later docker and chat records, etc. (data/docker-data), as well as the plugins and logs of the entity (data/nekro-agent).
> 6.3G    data/docker-data
> 2.7M    data/nekro-agent
> ```

> [!CAUTION]
> It is not recommended to use this container, as there may be some issues on non-Linux systems. (Note: This is a Docker in Docker container issue, and I am unable to resolve it.)

## Step 0, you need to install `Docker`.(`OrbStack` or `Docker Desktop`)

## Step 1, pull down the image for use
```zsh
docker run -d \
  --privileged \
  --restart unless-stopped \
  -e DOCKER_TLS_CERTDIR="" \
  --name nekro-agent-toolkit \
  -v /lib/modules:/lib/modules:ro \
  -v ./data/nekro-agent:/app/nekro-agent \
  -v ./data/docker-data:/var/lib/docker \
  -p 8021:8021 -p 6099:6099 \
  greenhandzdl/nekro-agent-toolkit:v1.5.0 # This one can be replaced with a mirror site, for example. docker.ama.moe/greenhandzdl/nekro-agent-toolkit:v1.5.0
```

## Step two, enter the image to install or restore.
```zsh
docker exec -it $(docker ps | awk '$2 ~ "greenhandzdl/nekro-agent-toolkit" {print $1}') /bin/bash # Enter the container

nekro-agent-toolkit -i # Install NekroAgent
nekro-agent-toolkit -ri ./nekro-agent/na_xxx.tar # Quickly install NekroAgent using the recovery file you placed in the ./data/nekro-agent directory.
```

