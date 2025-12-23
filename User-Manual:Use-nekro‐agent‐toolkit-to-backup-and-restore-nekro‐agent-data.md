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
[root@www ~]# na-cli -ri ~/na_backup_1759155204.tar.zstd # Windows User Use --recovery and manually install nekro-agent service.
Detected default data directory: /root/na_data
Use default directory? This is equivalent to running: nekro-agent-toolkit -ri /root/na_backup_1759155204.tar.zstd /root/na_data
Continue? (y/N): 

```

> [!NOTE]
> If you encounter a retry dilemma when starting the service while restoring a backup package on the Windows platform, you can refer to the installation section to modify the path to a Unix-compatible path.


> [!TIP]
> For advanced Linux and Mac users, you can use the following script and add it to crontab to implement automatic backup.
```bash
cat > /root/scripts/na_backup_safe.sh << 'EOF'
#!/bin/bash

# 设置变量
DATA_DIR="/root/na_data"
BACKUP_DIR="/root/na_backup"
LOG_FILE="/var/log/na_backup.log"
TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
BACKUP_RETENTION=5  # 保留最新的5个备份

# 重要：定义 nekro-agent-toolkit 的完整路径
# 如果不在这些位置，请根据实际安装路径修改
NEKRO_TOOLKIT="/root/.local/bin/nekro-agent-toolkit"

# 尝试找到工具的路径（如果变量中的路径不存在）
find_nekro_toolkit() {
    # 检查预定义路径
    if [ -x "$NEKRO_TOOLKIT" ]; then
        echo "$NEKRO_TOOLKIT"
        return 0
    fi
    
    # 尝试在常见位置查找
    local possible_paths=(
        "/usr/local/bin/nekro-agent-toolkit"
        "/usr/bin/nekro-agent-toolkit"
        "/bin/nekro-agent-toolkit"
        "$HOME/.local/bin/nekro-agent-toolkit"
        "$HOME/bin/nekro-agent-toolkit"
        "/opt/nekro-agent-toolkit"
    )
    
    for path in "${possible_paths[@]}"; do
        if [ -x "$path" ]; then
            echo "$path"
            return 0
        fi
    done
    
    # 尝试在PATH中查找
    local path_in_env=$(which nekro-agent-toolkit 2>/dev/null)
    if [ -n "$path_in_env" ] && [ -x "$path_in_env" ]; then
        echo "$path_in_env"
        return 0
    fi
    
    return 1
}

# 函数：获取文件大小
get_file_size() {
    local file=$1
    if [ -f "$file" ]; then
        du -h "$file" | cut -f1
    else
        echo "N/A"
    fi
}

# 函数：验证备份文件名格式
is_valid_backup_file() {
    local file=$1
    # 检查文件名是否以na_backup_开头，并且包含.tar
    if [[ "$file" =~ ^na_backup_.*\.tar ]]; then
        return 0
    else
        return 1
    fi
}

# 检查目录是否存在
if [ ! -d "$DATA_DIR" ]; then
    echo "[$TIMESTAMP] 错误: 数据目录 $DATA_DIR 不存在" >> "$LOG_FILE"
    exit 1
fi

if [ ! -d "$BACKUP_DIR" ]; then
    mkdir -p "$BACKUP_DIR"
    echo "[$TIMESTAMP] 创建备份目录: $BACKUP_DIR" >> "$LOG_FILE"
fi

# 查找并验证 nekro-agent-toolkit 可执行文件
NEKRO_TOOLKIT_PATH=$(find_nekro_toolkit)
if [ -z "$NEKRO_TOOLKIT_PATH" ]; then
    echo "[$TIMESTAMP] 错误: 未找到 nekro-agent-toolkit 可执行文件" >> "$LOG_FILE"
    echo "[$TIMESTAMP] 请检查工具是否已安装或手动设置 NEKRO_TOOLKIT 变量" >> "$LOG_FILE"
    exit 1
fi

echo "[$TIMESTAMP] 使用工具路径: $NEKRO_TOOLKIT_PATH" >> "$LOG_FILE"

# 执行备份并记录日志
echo "[$TIMESTAMP] 开始执行nekro-agent备份..." >> "$LOG_FILE"
echo "[$TIMESTAMP] 数据目录: $DATA_DIR" >> "$LOG_FILE"
echo "[$TIMESTAMP] 备份目录: $BACKUP_DIR" >> "$LOG_FILE"

# 执行备份命令
"$NEKRO_TOOLKIT_PATH" -b "$DATA_DIR" "$BACKUP_DIR" -y >> "$LOG_FILE" 2>&1

# 检查执行结果
if [ $? -eq 0 ]; then
    echo "[$TIMESTAMP] 备份成功完成" >> "$LOG_FILE"
    
    # 切换到备份目录
    cd "$BACKUP_DIR" || {
        echo "[$TIMESTAMP] 错误: 无法切换到备份目录 $BACKUP_DIR" >> "$LOG_FILE"
        exit 1
    }
    
    # 查找所有有效的备份文件
    valid_backups=()
    while IFS= read -r file; do
        if is_valid_backup_file "$file"; then
            valid_backups+=("$file")
        fi
    done < <(ls -1t na_backup_* 2>/dev/null | head -20)  # 限制最多处理20个文件
    
    # 显示最新备份文件信息
    if [ ${#valid_backups[@]} -gt 0 ]; then
        latest_backup="${valid_backups[0]}"
        backup_size=$(get_file_size "$latest_backup")
        backup_date=$(date -r "$latest_backup" '+%Y-%m-%d %H:%M:%S')
        echo "[$TIMESTAMP] 最新备份: $latest_backup" >> "$LOG_FILE"
        echo "[$TIMESTAMP] 备份大小: $backup_size" >> "$LOG_FILE"
        echo "[$TIMESTAMP] 备份时间: $backup_date" >> "$LOG_FILE"
    else
        echo "[$TIMESTAMP] 警告: 未找到有效的备份文件" >> "$LOG_FILE"
    fi
    
    # 清理旧的备份文件
    echo "[$TIMESTAMP] 开始清理旧备份文件，保留最新的 $BACKUP_RETENTION 个..." >> "$LOG_FILE"
    echo "[$TIMESTAMP] 当前有效备份文件数量: ${#valid_backups[@]}" >> "$LOG_FILE"
    
    if [ ${#valid_backups[@]} -gt $BACKUP_RETENTION ]; then
        # 按修改时间排序，删除最旧的文件
        files_to_delete=$((${#valid_backups[@]} - BACKUP_RETENTION))
        echo "[$TIMESTAMP] 需要删除 $files_to_delete 个旧备份文件" >> "$LOG_FILE"
        
        # 删除最旧的文件（数组的后面部分）
        for ((i=BACKUP_RETENTION; i<${#valid_backups[@]}; i++)); do
            old_file="${valid_backups[$i]}"
            old_size=$(get_file_size "$old_file")
            old_date=$(date -r "$old_file" '+%Y-%m-%d %H:%M:%S')
            echo "[$TIMESTAMP] 删除旧备份: $old_file (大小: $old_size, 日期: $old_date)" >> "$LOG_FILE"
            rm -f "$old_file"
        done
        
        # 显示当前保留的备份文件列表
        echo "[$TIMESTAMP] 清理完成，当前保留的备份文件:" >> "$LOG_FILE"
        for ((i=0; i<BACKUP_RETENTION && i<${#valid_backups[@]}; i++)); do
            file="${valid_backups[$i]}"
            size=$(get_file_size "$file")
            fdate=$(date -r "$file" '+%Y-%m-%d %H:%M:%S')
            echo "[$TIMESTAMP]   - $file (大小: $size, 日期: $fdate)" >> "$LOG_FILE"
        done
    else
        echo "[$TIMESTAMP] 备份文件数量未超过保留限制，无需清理" >> "$LOG_FILE"
    fi
else
    echo "[$TIMESTAMP] 备份执行失败" >> "$LOG_FILE"
    exit 1
fi

echo "----------------------------------------" >> "$LOG_FILE"
EOF

chmod +x /root/scripts/na_backup_safe.sh # 给脚本执行权限

crontab -e

0 2 * * * /root/scripts/na_backup_safe.sh # （每天凌晨2点执行）
```

> [!TIP]
> For Windows users, you can rely on the service.