If you have a brand new server, you can use the nekro-agent-toolkit as instructed below and quickly deploy nekro-agent.

> [!CAUTION]
> When you are asked to enter the administrator account password to obtain higher privileges, you should check if the failure is due to network issues.If there is a network issue, please do not continue the operation and make sure your network is working well before trying again.

> [!WARNING]
> ### NekroAgent installation instructions： 
> 
>   [快速开始#基本配置](https://doc.nekro.ai/docs/02_quick_start/quickstart.html#基本配置)
> 
>   [NapCat登陆并修改默认密码](https://doc.nekro.ai/docs/02_quick_start/config/protocol.html)
>
>   [NekroAgent相关项配置](https://doc.nekro.ai/docs/02_quick_start/config/system.html)

> [!NOTE]
> This script has a default permission of 0o777. If you have prepared user namespace remapping, you can manually change it to the desired permission after installation.

# For Linux And Mac users, you can refer to do it this way

> [!NOTE]
> This tutorial uses RockyOS 9 as an example. If you are using a different system, you just need to switch to the corresponding version.
> 
> If you are a Mac user, you can also roughly refer to the operations of Linux users, but replace the package manager with `Homebrew` and Docker with `Orbstack` (Orbstack is good, it integrates Docker and Docker Compose).

## Step 1, prepare the environment

* Download pipx
```bash
sudo dnf update -y
sudo dnf install -y python3 python3-pip
pip3 install pipx
pipx ensurepath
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
>
> The above command can only run normally on Windows non-server versions; you can refer to the **HOME** interface introduction to install the corresponding **Python** and **Docker** software.

* Download nekro-agent-toolkit(`v1.4.19` above)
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
nekro-agent-toolkit -i <data> --dry-run
cd <data>

vim <data>/.env # Modify the file directory to make it compatible
```

> [!CAUTION]
> Due to the file conversion issue between Windows and Unix, you need to manually modify the following content in the `.env` file to make the `docker compose up -d` work normally.At this step, the script will kindly ask if your .env is ready, please set it up after the script initializes .env. Here, I take my `.env` as an example:
```yaml
# .env
# 数据目录(旧，你需要改成兼容的）
NEKRO_DATA_DIR=C:\Users\Administrator\Desktop\na

# 数据目录
NEKRO_DATA_DIR=/c/Users/Administrator/Desktop/na

# If your data directory is on another disk, you can mount the other disk to the C drive and then perform directory conversion.
```


> [!NOTE]
> The backup does not back up the docker compose file, so when you need to redeploy on the Windows platform, you need to manually modify and continue the script installation at this step.

```bash
source .env

docker compose pull
docker pull kromiose/nekro-agent-sandbox
docker compose up --env-file .env -d

```

## Step3:Finished
![Effect image](https://github.com/user-attachments/assets/fb630416-b68c-48bd-af8b-e725c6fe37a5)


