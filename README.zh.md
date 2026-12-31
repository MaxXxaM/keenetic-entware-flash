# Keenetic Entware Flash

**一条命令为 Keenetic 路由器准备 Entware USB 闪存盘。**

[English](README.md) | [Русский](README.ru.md)

## 快速开始

插入 USB 闪存盘并执行：

```bash
git clone https://github.com/MaxXxaM/keenetic-entware-flash.git
cd keenetic-entware-flash
sudo ./run.sh
```

脚本会显示可用的 USB 设备：

```
============================================
 Select USB device
============================================

  1) /dev/disk4 — USB DISK 2.0 (15.5 GB)
  2) /dev/disk6 — MassStorageClass (64.9 GB)

  0) Cancel

Select device [1-2]:
```

Docker 镜像会自动下载。如果镜像仓库不可用，将在本地构建。

## 系统要求

所需依赖取决于你运行哪个脚本：

| 脚本 | macOS | Linux |
|------|-------|-------|
| `run.sh`（写入闪存盘） | Docker Desktop | Docker |
| `clone.sh backup` | 内置（`dd`、`diskutil`） | 内置（`dd`、`lsblk`） |
| `clone.sh restore`（自动扩展） | Docker Desktop | `parted`、`e2fsprogs`、`util-linux`、`kpartx`、`gdisk` |
| `clone.sh restore --no-expand` | 内置 | 内置 |
| `check.sh`（quick / full / write） | 内置 | 内置 |
| `check.sh entware`（深度校验） | `e2fsprogs`（无需 Docker） | `e2fsprogs` |

### macOS

```bash
# Docker Desktop —— run.sh 以及带 ext4 扩展的 clone.sh restore 需要它。
# macOS 无法原生调整 ext4 大小，因此由 Linux 辅助容器完成。
brew install --cask docker
# 然后启动一次 Docker Desktop，让守护进程运行

# e2fsprogs —— check.sh entware 与 ext4 完整性检查需要它。
# 提供 e2fsck 和 debugfs。Homebrew 以 keg-only 方式安装（不在 PATH 中）；
# check.sh 会自动从 keg 中找到它们。
brew install e2fsprogs

# ddrescue —— 仅在抢救将坏的盘时需要（见「抢救将坏的盘」）。
brew install ddrescue
```

> Docker Desktop 的文件共享必须允许 `/Users`（默认即如此）。`clone.sh` 会将临时镜像
> 放在 `~/.cache/keenetic-flash`，以便辅助容器挂载它们。

### Linux

```bash
# Debian / Ubuntu（以及大多数路由器主机）
sudo apt install docker.io parted e2fsprogs util-linux kpartx gdisk gddrescue

# 在 Linux 上 Docker 是可选的：当 parted、e2fsprogs、util-linux 和 kpartx 存在时，
# clone.sh 会原生扩展 ext4。Docker 仅作为后备 / 供 run.sh 使用。
```

## 支持的型号

| 架构 | 型号 | `ARCH` |
|---|---|---|
| **MIPSEL**（默认） | Keenetic Ultra, Giga, Viva, Extra, Air, City, Omni, Lite, Start, KN-1010–KN-2310 | `mipsel` |
| **MIPS** | KN-2410, KN-2510, KN-2010, KN-3610 | `mips` |
| **AARCH64** | Keenetic Peak, Titan, Hopper, KN-2710, KN-2810, KN-2910, KN-3510 | `aarch64` |

## 参数

| 变量 | 说明 | 默认值 |
|---|---|---|
| `ARCH` | 架构：`mipsel`、`mips`、`aarch64` | `mipsel` |
| `SWAP_SIZE` | Swap 分区大小（MB） | `1024` |
| `PARTITION_TABLE` | 分区表类型：`mbr` 或 `gpt` | `mbr` |
| `SKIP_ENTWARE` | 跳过 Entware 安装器（`1` 为跳过） | `0` |

## 使用示例

```bash
# 交互式选择 USB 设备
sudo ./run.sh

# 直接指定设备
sudo ./run.sh /dev/disk4          # macOS
sudo ./run.sh /dev/sdb            # Linux

# AArch64（Peak、Titan、Hopper），GPT 分区表，512MB swap
sudo ARCH=aarch64 SWAP_SIZE=512 PARTITION_TABLE=gpt ./run.sh

# 仅分区，不安装 Entware
sudo SKIP_ENTWARE=1 ./run.sh
```

## 直接使用 Docker（Linux）

```bash
docker run --rm -it --privileged \
  -v /dev/sdb:/dev/target \
  ghcr.io/maxxxam/keenetic-entware-flash:main
```

## macOS：手动准备（无需 Docker）

如果您不想安装 Docker，可以直接在 macOS 上准备 USB 闪存盘。

### 前提条件

```bash
brew install e2fsprogs
```

### 步骤

1. 插入 USB 闪存盘并查找其磁盘标识符：

```bash
diskutil list external physical
```

找到您的闪存盘（例如 `/dev/disk4`）。**请仔细核对磁盘编号** — 选错磁盘将会导致数据丢失。

2. 创建包含两个分区的 MBR 分区表（将 `disk4` 替换为您的磁盘）：

```bash
sudo diskutil partitionDisk /dev/disk4 MBRFormat \
  "MS-DOS FAT32" "SWAP" 1024M \
  "MS-DOS FAT32" "OPKG" R
```

这将创建：
- **分区 1** — 1 GB 用于 SWAP
- **分区 2** — 剩余空间用于 Entware 数据

3. 将分区 2 重新格式化为 ext4：

```bash
diskutil unmountDisk /dev/disk4
sudo $(brew --prefix e2fsprogs)/sbin/mkfs.ext4 -O ^metadata_csum -L OPKG -F /dev/disk4s2
```

4. 弹出闪存盘：

```bash
diskutil eject /dev/disk4
```

5. 将 USB 闪存盘插入 Keenetic 路由器，然后按照[写入后的操作](#写入后的操作)部分的步骤操作。

> **注意：** SWAP 分区将由路由器的 init 脚本自动初始化（`mkswap` + `swapon`）。路由器会在启用 OPKG 组件时自动下载 Entware — 需要互联网连接。

### 自定义选项

- **Swap 大小**：将 `1024M` 更改为所需大小（例如 `512M`、`2048M`）
- **使用 GPT 替代 MBR**：将 `MBRFormat` 替换为 `GPTFormat`

## 工作原理

1. `run.sh` 列出 USB 设备并提示选择
2. 拉取预构建的 Docker 镜像（不可用时自动本地构建）
3. macOS 上创建临时磁盘镜像；Linux 上直接挂载设备
4. 容器创建 MBR/GPT 分区表：
   - **分区 1** — SWAP
   - **分区 2** — EXT4（卷标：OPKG），包含 Entware 安装器
5. macOS 上将镜像写入 USB（跳过空块以加快速度）
6. 完成 — 将闪存盘插入路由器

## 写入后的操作

### 第一步：安装 OPKG

1. 将 USB 闪存盘插入 Keenetic 路由器
2. 打开路由器管理界面（通常为 http://192.168.1.1）
3. 进入 **管理** → **常规设置** → **更新和组件选项**
4. 找到并安装 **OPKG 软件包管理器**：
   > 允许安装 OpenWRT 软件包以扩展路由器功能。
   > 社区支持可在 [forum.keenetic.ru](https://forum.keenetic.ru) 获得。Keenetic 官方技术支持不涵盖此类问题。
5. 路由器将重启并自动开始安装 Entware

可以在路由器日志中监控安装进度：
**诊断** → **常规** → **日志** (`/diagnostics/general/log`)

安装完成后，您将看到：
```
[5/5] "Entware" 软件包系统安装完成！
请不要忘记更改密码和端口号！
```

### 第二步：更改密码并配置 SSH

安装完成后，Entware 提供独立的 SSH 访问（Dropbear）：
- **用户名：** `root`
- **密码：** `keenetic`
- **端口：** `222`

连接并立即更改默认密码：

```bash
ssh root@192.168.1.1 -p 222

passwd root
# Changing password for root
# New password:
# Retype password:
# passwd: password for root changed by root
```

更新软件包列表并升级已安装的软件包：

```bash
opkg update
opkg upgrade
```

#### 配置 SSH 端口

安装 Entware 后，您将拥有两个 SSH 服务。建议将 Keenetic 内置 SSH 移至其他端口以避免冲突：

**方法 A：通过 Web 界面**
1. 打开路由器管理界面 → **管理** → **常规设置**
2. 找到 **命令行** 或 **远程访问** 部分
3. 将 SSH 端口从 `22` 更改为 `2222`

**方法 B：通过 Keenetic CLI**
```bash
ssh admin@192.168.1.1 -p 22

(config)> ip ssh
(config-ssh)> port 2222
(config-ssh)> exit
(config)> system configuration save
```

配置完成后，您将拥有两个独立的 SSH 连接：

```bash
# Keenetic CLI（路由器管理）
ssh admin@192.168.1.1 -p 2222

# Entware shell（完整 Linux 环境）
ssh root@192.168.1.1 -p 22
```

> 如需更改 Entware SSH 端口，可编辑 `/opt/etc/config/dropbear.conf`。

### 第三步：启用 SWAP（推荐）

启用 Swap 可以显著提高运行多个 Entware 软件包时的稳定性。如果没有 init 脚本，SWAP **不会自动激活** — 每次路由器重启后 `free -m` 将显示 `Swap: 0`。

自动启动脚本已在写入 USB 时保存到闪存盘。它会自动检测 SWAP 分区（通过查找相邻分区的 OPKG 卷标）并执行 `mkswap` + `swapon`。

通过 SSH 连接 Entware 并执行：

将脚本复制到自动启动目录：

```bash
cp /opt/scripts/S01swap /opt/etc/init.d/S01swap && chmod +x /opt/etc/init.d/S01swap
```

运行 — 脚本将自动查找分区、初始化并激活 SWAP：

```bash
/opt/etc/init.d/S01swap start
```

验证：

```bash
/opt/etc/init.d/S01swap status
```

```bash
free -m
```

`Swap` 行应显示数值（例如 `Swap: 1023 MB`）。

---

<details>
<summary>如果 /opt/scripts/ 中没有该脚本 — 请手动创建</summary>

复制并粘贴以下整条命令（它会创建脚本文件）：

```bash
cat > /opt/etc/init.d/S01swap <<'SWAP'
#!/bin/sh
find_swap() {
    if command -v blkid >/dev/null 2>&1; then
        OPKG=$(blkid -L OPKG 2>/dev/null)
        [ -n "$OPKG" ] && DEV=$(echo "$OPKG" | sed 's/2$/1/') && [ -b "$DEV" ] && echo "$DEV" && return
    fi
    for d in /dev/sda1 /dev/sdb1 /dev/sdc1; do [ -b "$d" ] && echo "$d" && return; done
    return 1
}
case "$1" in
  start)
    DEV=$(find_swap) || { echo "SWAP not found"; exit 1; }
    swapon "$DEV" 2>/dev/null || { mkswap -L SWAP "$DEV" >/dev/null 2>&1; swapon "$DEV"; }
    echo "SWAP started on $DEV"
    ;;
  stop) swapoff -a 2>/dev/null ;;
  restart) "$0" stop; sleep 1; "$0" start ;;
  status) cat /proc/swaps; free -m | grep -i swap ;;
  *) echo "Usage: $0 {start|stop|restart|status}" ;;
esac
SWAP
```

使脚本可执行：

```bash
chmod +x /opt/etc/init.d/S01swap
```

</details>

---

路由器重启后 SWAP 将自动激活。验证：

```bash
free -m
```

```bash
cat /proc/swaps
```

### 第四步：验证

```bash
# 检查 Entware 是否正常工作
opkg update
opkg list-installed

# 检查 swap 是否已激活
free -m
```

更多信息：[help.keenetic.com](https://help.keenetic.com/hc/en/articles/360021888880)

## 本地构建

```bash
# 标准构建
docker build --platform linux/amd64 -t keenetic-entware-flash .

# 在俄罗斯构建（使用可访问的镜像源）
docker build --platform linux/amd64 \
  --build-arg BASE_IMAGE=cr.yandex/mirror/ubuntu:22.04 \
  --build-arg APT_MIRROR=http://mirror.yandex.ru \
  -t keenetic-entware-flash .
```

## USB 克隆（备份 / 恢复）

路由器中的 USB 闪存盘 24/7 全天候运行，可能会磨损。使用 `clone.sh` 创建 USB 闪存盘的完整逐字节备份，并恢复到新的闪存盘。

### 备份（USB → 文件）

```bash
# 交互式选择 USB 设备
sudo ./clone.sh backup

# 直接指定设备
sudo ./clone.sh backup /dev/disk4          # macOS
sudo ./clone.sh backup /dev/sdb            # Linux

# 自定义输出路径
sudo ./clone.sh backup /dev/disk4 ~/backup.img

# 压缩备份（gzip）
sudo ./clone.sh backup --compress
sudo ./clone.sh backup /dev/disk4 --compress
```

默认输出：`~/keenetic-backup-YYYY-MM-DD.img`

### 恢复（文件 → USB）

```bash
# 交互式选择 USB 设备
sudo ./clone.sh restore backup.img

# 直接指定设备
sudo ./clone.sh restore backup.img /dev/disk4

# 恢复原始分区布局，不扩展第 2 个分区
sudo ./clone.sh restore backup.img /dev/disk4 --no-expand
```

- 压缩镜像（`.img.gz`）会自动检测
- 备份和恢复进度会在一行内显示：已完成、总大小、剩余大小和当前速度
- Raw 镜像会精确写入，包括全零块
- 当目标 USB 盘大于镜像时，第 2 个分区（ext4 / OPKG）会自动扩展
- 在 macOS 上，自动扩展 ext4 使用 Docker，因为 macOS 无法原生调整 ext4 大小
- 脚本会检查镜像是否能放入目标磁盘
- 写入前需要用户确认

## USB 健康检查

路由器中的 USB 闪存盘 24/7 运行，最终会损坏。`check.sh` 用于诊断闪存盘健康状况并
校验克隆的 Entware 布局，让你在信任数据之前就能区分将坏的盘和好盘。

```bash
# 列出所有磁盘（无需 sudo）——找到你的设备节点
./check.sh list

# 快速检查：信息、读取探测（开头/中间/结尾）、速度、只读 fsck
sudo ./check.sh quick /dev/disk4        # macOS
sudo ./check.sh quick /dev/sdb          # Linux

# 全盘顺序读取扫描（较慢，可发现任意位置的坏块）
sudo ./check.sh full /dev/disk4

# 校验克隆的 Entware 盘：分区、ext4 fsck、swap、Entware 标记
sudo ./check.sh entware /dev/disk4

# 破坏性写入/校验测试——会清除所有数据，仅用于确认可疑盘
sudo ./check.sh write /dev/disk4
```

### 模式

| 模式 | 作用 |
|------|------|
| `list` | 列出每个磁盘（内置 + USB）。无需 sudo。 |
| `quick`（默认） | 设备信息、开头/中间/结尾的读取探测、顺序读取速度、只读文件系统检查。采样约 12 MiB。 |
| `full` | 包含 `quick` 的全部内容，外加对整个设备的全量顺序读取并显示实时进度（百分比、平均/瞬时速度、ETA）。可发现盘上任意位置的坏块。 |
| `entware` | 校验已恢复的 Keenetic Entware 盘：分区布局、ext4 magic、`e2fsck` 完整性、swap 分区（通过 `SWAP` 卷标识别）以及 Entware 标记（`/opt`、`/bin/opkg`、`/etc/opkg.conf`、`/etc/init.d`）。 |
| `write` | **破坏性。** 用随机模式覆盖前 256 MiB 并校验回读。需要输入 `YES`。仅用于确认盘是否正在损坏。 |

### 深度校验（`entware` 与 `quick` 推荐）

`entware` 和文件系统检查阶段需要 `e2fsprogs` 工具（`e2fsck`、`debugfs`）。在 macOS
上系统不自带，且 Homebrew 以 keg-only 方式安装——`check.sh` 会自动从 Homebrew keg
中解析它们，但你需要先安装：

```bash
brew install e2fsprogs            # macOS
sudo apt install e2fsprogs        # Debian / Ubuntu / Linux 路由器主机
```

没有 `e2fsprogs` 时，`check.sh` 仍能通过磁盘上的 magic 签名识别分区类型，但无法运行
完整性检查或列出文件系统内容。

### 抢救将坏的盘

如果 `full` 或备份以 `Input/output error` 或
`OSError: [Errno 6] Device not configured` 中止，说明盘的控制器正在失效——普通 `dd`
会在第一个坏扇区停止。请使用 `ddrescue`，它会跳过错误、重试，并保留映射表，便于重新
插拔后继续：

```bash
brew install ddrescue                                            # macOS
sudo ddrescue -d -r0 -b 4096 /dev/rdisk4 rescue.img rescue.map   # 快速首遍
sudo ddrescue -d -r3 -R      /dev/rdisk4 rescue.img rescue.map   # 重试坏区
```

然后修复并恢复抢救出的镜像：

```bash
brew install e2fsprogs
sudo ./clone.sh restore rescue.img /dev/diskN
sudo ./check.sh entware /dev/diskN
```

## 故障排除

**"No external USB devices found"** — 请插入 USB 闪存盘后重试。

**"Permission denied"** — 使用 `sudo` 运行：
```bash
sudo ./run.sh
```

**macOS: "Resource busy"** — 脚本会自动卸载磁盘，如果失败请手动执行：
```bash
diskutil unmountDisk /dev/diskN
```

**Docker Hub / GHCR 不可用** — 脚本会自动使用可访问的镜像源在本地构建。

**Entware 安装器下载失败** — 闪存盘仍然可以使用。安装器已作为备用方案嵌入 Docker 镜像中。如果备用方案也失败，路由器会在启用 OPKG 时自行下载 Entware。

### 重启后 Entware SSH 返回 `Connection refused`

如果 Keenetic 网页界面仍然可访问，且启动日志显示 `/opt` 已挂载、`rc.unslung` 已启动，请检查 Dropbear 的 PID 文件。在受影响的 Entware 版本中，`S51dropbear` 会将使用 `/opt/var/run/dropbear.pid` 中 PID 的任何进程视为 Dropbear。重启后，`tsmb-server` 等其他服务可能复用该 PID，导致 `222` 端口未监听。[Entware 问题 #1260](https://github.com/Entware/entware/issues/1260)

登录 Keenetic 网页界面，打开 `/a` 下的 Web CLI，在 **Parse** 选项卡运行下面的命令。它会显示文件中记录的 PID 以及当前使用该 PID 的可执行文件路径。

```text
exec sh -c "read -r pid </opt/var/run/dropbear.pid && echo pid=$pid && /opt/bin/busybox readlink /proc/$pid/exe"
```

如果该路径属于其他服务，请运行下面的命令。它会再次检查 PID，将旧文件保留为 `dropbear.pid.stale-<PID>`，然后启动 Dropbear。请使用 `start`。`stop` 和 `restart` 可能会终止其他服务。

```text
exec sh -c "src=/opt/var/run/dropbear.pid; read -r pid <$src || exit 1; case $pid in ''|*[!0-9]*) exit 1;; esac; exe=$(/opt/bin/busybox readlink /proc/$pid/exe) || exit 1; case $exe in ''|*dropbear*) exit 1;; esac; dst=$src.stale-$pid; [ ! -e $dst ] && [ ! -L $dst ] && /opt/bin/busybox mv $src $dst && /opt/etc/init.d/S51dropbear start"
```

在电脑上使用路由器的 LAN 地址，确认 SSH 命令返回 `0`。如果 SSH 已进入身份验证阶段并显示 `Permission denied`，请使用与 `root` 已授权公钥对应的私钥。

```bash
ssh -p 222 root@192.168.1.1 'id -u'
```

## 许可证

MIT — 详见 [LICENSE](LICENSE)。
