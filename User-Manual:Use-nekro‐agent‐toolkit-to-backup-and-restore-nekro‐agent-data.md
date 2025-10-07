> [!NOTE]
> This feature partly depends on zstd, and it's even better if you have zstd.
> 
> On Windows:`winget install --id=Meta.Zstandard -e`
>
> On RockyOS:`dnf install -y zstd`
>
> This feature relies on the Docker image `ubuntu:latest`. Please run `docker pull ubuntu:latest` before using it.

## Step 0: Get your recovery package
> [!NOTE]
> Please confirm that you have prepared the environment as per the previous article and have the recovery package prepared using the nekro-agent-toolkit.
```bash
[root@www ~]# na-cli -sd ~/srv/nekro_agent
Default data directory set to: /root/srv/nekro_agent
[root@www ~]# na-cli -b ./
Detected default data directory: /root/srv/nekro_agent
Use default directory? This is equivalent to running: nekro-agent-toolkit -b /root/srv/nekro_agent ./
Continue? (y/N): 
```

## Step 1: Check your nekro-agent-toolkit version. If it is lower than 1.4.0, please upgrade.
```bash

[root@www ~]# na-cli -v
nekro-agent-toolkit 1.3.3 # You Should Update it!
[root@www ~]# pipx upgrade nekro-agent-toolkit
upgraded package nekro-agent-toolkit from 1.3.3 to 1.4.0 (location: /root/.local/share/pipx/venvs/nekro-agent-toolkit)
```

## Step 2, Upload your recovery package to the server you want to migrate to.


## Step 3,Execute command to restore and open the service
```bash
[root@www ~]# na-cli -sd ~/na_data
Default data directory set to: /root/na_data
[root@www ~]# na-cli -ri ~/na_backup_1759155204.tar.zstd 
Detected default data directory: /root/na_data
Use default directory? This is equivalent to running: nekro-agent-toolkit -ri /root/na_backup_1759155204.tar.zstd /root/na_data
Continue? (y/N): 

```

> [!NOTE]
> If you encounter a retry dilemma when starting the service while restoring a backup package on the Windows platform, you can refer to the installation section to modify the path to a Unix-compatible path.
