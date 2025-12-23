> Nekro-Agent-Toolkit is a tool used for installing, updating, and backing up Nekro Agent.

## For User.
- [Use nekro-agent-toolkit to install nekro-agent](https://github.com/greenhandzdl/nekro-agent-toolkit/wiki/User-Manual:Use-nekro%E2%80%90agent%E2%80%90toolkit-to-directly-download-nekro%E2%80%90agent)
- [Use nekro-agent-toolkit to backup and restore your nekro-agent data](https://github.com/greenhandzdl/nekro-agent-toolkit/wiki/User-Manual:Use-nekro%E2%80%90agent%E2%80%90toolkit-to-backup-and-restore-nekro%E2%80%90agent-data)
- [Use the pre-installed nekro-agent-toolkit container to download NekroAgent](https://github.com/greenhandzdl/nekro-agent-toolkit/wiki/User-Manual:Use-nekro%E2%80%90agent%E2%80%90toolkit(docker%E2%80%90in%E2%80%90docker)-to-download-nekro%E2%80%90agent)

## For Chinese User.
> You can use the Docker mirrors .
> 

```yaml

leaflow: https://docker.ama.moe
1ms: https://docker.1ms.run
xuanyuan: https://docker.xuanyuan.me
my image address(clawcloud ❌): https://smwyfknvowek.ap-northeast-1.clawcloudrun.com

# Other Docker images on GitHub
kubesre/docker-registry-mirrors： https://kubesre.xyz

```

```json
// /etc/docker/daemon.json on linux
// ~/.docker on windows
// /c/ProgramData/docker/config/daemon.json on windows
{
  "registry-mirrors": [
    "https://docker.xuanyuan.me",
    "https://docker.1ms.run",
    "https://docker.ama.moe"
  ]
}
```
Or use the following script to automatically switch sources.
```bash
#Linux / Macos
curl -O https://raw.githubusercontent.com/greenhandzdl/nekro-agent-toolkit/refs/heads/main/tools/docker_mirror_setup_release.py
python3 docker_mirror_setup_release.py
# Windows
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/greenhandzdl/nekro-agent-toolkit/refs/heads/main/tools/docker_mirror_setup_release.py" -OutFile "docker_mirror_setup_release.py"
python docker_mirror_setup_release.py
```
## For Windows User.
> OS Requirements: 
> Windows 10 or later
> Windows Server 2019 or later
> WSL support or Hyper-V support

* How to install [Docker](https://learn.microsoft.com/en-us/virtualization/windowscontainers/quick-start/set-up-environment?tabs=dockerce#windows-server-2) on Windows
* How to install [Docker Compose](https://github.com/docker/compose/releases) on Windows

## Encountered a problem?

If you encounter a bug, you can open an issue and provide detailed information about your operating system, script version, and so on.