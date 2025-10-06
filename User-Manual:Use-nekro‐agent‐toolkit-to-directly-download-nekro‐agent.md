If you have a brand new server, you can use the nekro-agent-toolkit as instructed below and quickly deploy nekro-agent.

> [!CAUTION]
> When you are asked to enter the administrator account password to obtain higher privileges, you should check if the failure is due to network issues.If there is a network issue, please do not continue the operation and make sure your network is working well before trying again.

> [!WARNING]
> ### NekroAgent installation instructions： 
> 
>   [快速开始#基本配置](/docs/02_quick_start/quickstart.html#基本配置)
> 
>   [NapCat登陆并修改默认密码](/docs/02_quick_start/config/protocol.html)
>
>   [NekroAgent相关项配置](/docs/02_quick_start/config/system.html)

> [!NOTE]
> This script has a default permission of 0o777. If you have prepared user namespace remapping, you can manually change it to the desired permission after installation.

# For Linux users, you can refer to do it this way

> [!NOTE]
> This tutorial uses RockyOS 9 as an example. If you are using a different system, you just need to switch to the corresponding version.
> 
> If you are a Mac user, you can also roughly refer to the operations of Linux users, but replace the package manager with `Homebrew` and Docker with `Orbstack` (Orbstack is good, it integrates Docker and Docker Compose).

## Step 1, prepare the environment

* Download pipx
```bash
sudo dnf update -y
sudo dnf install -y python3 python3-pip
pipx ensurepath
pip install pipx
```

* Download Docker

> [Refer to the RockyOS documentation](https://docs.rockylinux.org/9/gemstones/containers/docker/)

```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl --now enable docker

# For Non-root User to use docker.
# Add the current user
sudo usermod -a -G docker $(whoami)
# Add a specific user
sudo usermod -a -G docker custom-user
```

* Download nekro-agent-toolkit
```bash
pipx install nekro-agent-toolkit
# (Optional) Use na-cli
echo "alias na-cli='nekro-agent-toolkit'" >> ~/.bashrc 

# For Upgrade.
pipx upgrade nekro-agent-toolkit
```

## Step2:Download the nekro-agent through the nekro-agent-toolkit
```bash
nekro-agent-toolkit -sd ~/srv/nekro-agent
nekro-agent-toolkit -i
```

## Step3:Finished

# For Windows users, you can refer to do it this way

> [!WARNING]
> If your computer does not meet the requirements of CPU: 64-bit CPU, and must support virtualization technology (such as Intel VT or AMD-V), please use a virtual machine to install Linux and follow the Linux user's operation guide above.
>
> On Windows, there is no need for elevated privileges. If you do not have `sudo`, please do not elevate privileges, as it will cause ugly errors.


## Step 1, prepare the environment

* Download pipx
```bash
winget install  Python.Python.3.11

# pip换源:https://mirrors.tuna.tsinghua.edu.cn/help/pypi/
pip install pipx
python -m pipx ensurepath
```

* Download docker compose
```bash
winget install --id=Docker.DockerDesktop -e

# docker换源(后面路径里面改文件): dir ~\.docker\daemon.json

# Optional
winget install --id=Docker.DockerCompose -e
```
> [!NOTE]
> You should run the Docker Desktop application, because the function of Docker Desktop is similar to a daemon.

* Download nekro-agent-toolkit(`v1.4.1` above)
```bash
pipx install nekro-agent-toolkit

# (Optional) Use na-cli
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
$myProfile = $PROFILE.CurrentUserCurrentHost
if (!(Test-Path (Split-Path $myProfile))) {
    New-Item -Path (Split-Path $myProfile) -ItemType Directory -Force
}
Add-Content -Path $myProfile -Value "Set-Alias na-cli nekro-agent-toolkit"
. $myProfile # Or open a new terminal

# For Upgrade.
pipx upgrade nekro-agent-toolkit
```

## Step2:Download the nekro-agent through the nekro-agent-toolkit
```bash
nekro-agent-toolkit -sd $HOME/Desktop/NekroAgent # The Windows policy is strange, ~ is the current directory.
nekro-agent-toolkit -i # Due to certain reasons, he will fall into a retry loop at the docker compose up -d stage.
```

> [!CAUTION]
> Due to the settings in the upstream docker compose file and the file conversion issue between Windows and Unix, you need to manually modify the following content in the setting file to make the docker compose up -d work normally. Here, I take the with-napcat version as an example:
```yaml
services:
  # PostgreSQL 服务
  nekro_postgres:
    image: postgres:14
    container_name: ${INSTANCE_NAME:-}nekro_postgres
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DATABASE}
    volumes:
      - nekro_postgres_data:/var/lib/postgresql/data
    networks:
      - nekro_network
    restart: unless-stopped

  # Qdrant 服务
  nekro_qdrant:
    image: qdrant/qdrant
    container_name: ${INSTANCE_NAME:-}nekro_qdrant
    environment:
      - QDRANT__SERVICE__API_KEY=${QDRANT_API_KEY:-}
    volumes:
      - nekro_qdrant_data:/qdrant/storage
    networks:
      - nekro_network
    restart: unless-stopped

  # 主服务 - 修复卷挂载
  nekro_agent:
    image: kromiose/nekro-agent:latest
    container_name: ${INSTANCE_NAME:-}nekro_agent
    environment:
      - NEKRO_INSTANCE_NAME=${INSTANCE_NAME:-}nekro_agent
      - NEKRO_DATA_DIR=/app/data  # Revision 1:改为容器内固定路径
      - NEKRO_EXPOSE_PORT=${NEKRO_EXPOSE_PORT:-8021}
      - NEKRO_POSTGRES_HOST=${POSTGRES_HOST}
      - NEKRO_POSTGRES_PORT=5432
      - NEKRO_POSTGRES_USER=${POSTGRES_USER}
      - NEKRO_POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - NEKRO_POSTGRES_DATABASE=${POSTGRES_DATABASE}
      - NEKRO_RUN_IN_DOCKER=true
      - NEKRO_ADMIN_PASSWORD=${NEKRO_ADMIN_PASSWORD:-}
      - ONEBOT_ACCESS_TOKEN=${ONEBOT_ACCESS_TOKEN:-}
      - NEKRO_QDRANT_URL=${QDRANT_URL}
      - NEKRO_QDRANT_API_KEY=${QDRANT_API_KEY:-}
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ${NEKRO_DATA_DIR}:/app/data:rw  # Revision 2:修复挂载格式
    depends_on:
      - nekro_postgres
      - nekro_qdrant
    ports:
      - "${NEKRO_EXPOSE_PORT:-8021}:8021"
    networks:
      - nekro_network
    restart: unless-stopped

  # Napcat 服务 - 修复卷挂载
  nekro_napcat:
    image: mlikiowa/napcat-docker
    container_name: ${INSTANCE_NAME:-}nekro_napcat
    ports:
      - "${NAPCAT_EXPOSE_PORT:-6099}:6099"
    volumes:
      - ${NEKRO_DATA_DIR}:/app/nekro_agent_data:rw
      - ${NEKRO_DATA_DIR}/napcat_data/QQ:/app/.config/QQ:rw
      - ${NEKRO_DATA_DIR}/napcat_data/napcat:/app/napcat/config:rw
    networks:
      - nekro_network
    restart: unless-stopped

volumes:
  nekro_postgres_data:
    name: ${INSTANCE_NAME:-}nekro_postgres_data
  nekro_qdrant_data:
    name: ${INSTANCE_NAME:-}nekro_qdrant_data

networks:
  nekro_network:
    name: ${INSTANCE_NAME:-}nekro_network
    driver: bridge
```

> [!NOTE]
> The backup does not back up the docker compose file, so when you need to redeploy on the Windows platform, you need to manually modify and continue the script installation at this step.

## Step3:Finished
![Effect image](https://github.com/user-attachments/assets/fb630416-b68c-48bd-af8b-e725c6fe37a5)


