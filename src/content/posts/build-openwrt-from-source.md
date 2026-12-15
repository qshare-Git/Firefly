---
title: 从源码自己编译一份 OpenWrt 固件
published: 2026-12-15
draft: false
description: 用 OpenWrt 官方仓库从零编译固件，覆盖环境准备、拉源码、装依赖、menuconfig 配置、多线程编译和刷机前的选择。
tags: [OpenWrt, 编译, 固件, Linux]
---

官方固件是给大多数人准备的通用版本，功能全、体积也大。想给小 Flash 的路由器塞进更多东西，或者加一个官方源里没有的包，就得自己编译一份。OpenWrt 的编译体系已经很成熟，流程固定，照着走一遍不难。这篇按官方仓库的标准流程写，环境是 Ubuntu，Windows 用户放在 WSL 里同样能编。

先说清楚代价。第一次编译要下载几百兆源码、构建交叉编译工具链，家用电脑跑一两个小时很常见。硬盘留够 15G 以上，内存至少 4G，越多越快。这是一次性投入，之后改配置重编，工具链会复用，快很多。

## 几条必须先守住的规矩

这几条官方反复强调，踩了会浪费大量时间：

- **不要用 root 编译**，全程普通用户，命令前不要加 `sudo`。只有装依赖那一步需要 sudo。
- **源码路径不能有空格**，也别带中文。放 `~/openwrt` 最省事。
- **WSL 用户注意**：源码必须放在 WSL 自己的文件系统里（比如 `~/openwrt`），不能放 `/mnt/c/` 下。Windows 文件系统大小写不敏感，编译会报错。
- 网络要稳。源码和依赖包从多个站点下载，断一次就得重来。

## 第一步：装依赖

以 Ubuntu 24.04 为例，这是官方给出依赖命令的版本：

```bash
sudo apt update
sudo apt install build-essential clang flex bison g++ gawk \
gcc-multilib g++-multilib gettext git libncurses-dev libssl-dev \
python3-setuptools rsync swig unzip zlib1g-dev file wget
```

如果你用 Ubuntu 22.04，命令几乎一样，只是把 `libncurses-dev` 换成 `libncurses5-dev`，再多加一个 `python3-distutils`：

```bash
sudo apt install build-essential clang flex bison g++ gawk \
gcc-multilib g++-multilib gettext git libncurses5-dev libssl-dev \
python3-distutils python3-setuptools rsync swig unzip zlib1g-dev file wget
```

版本不同依赖会有出入，编译时若提示缺某个库，按报错去装对应包即可。

## 第二步：拉源码

官方的规范仓库是 `git.openwrt.org`，但官方自己建议改用 GitHub 镜像，因为前者长期存在克隆慢的问题：

```bash
git clone https://github.com/openwrt/openwrt.git
cd openwrt
```

只想要稳定版、不要开发分支的话，切到对应的发布分支。24.10 是当前稳定系列：

```bash
git checkout openwrt-24.10
```

源码默认在 `master`，也就是开发分支，变动频繁。编译固件建议用稳定分支。可以用 `git branch -a` 看有哪些分支和标签，用 `git tag` 看具体版本。

网络慢的话，可以只克隆单一分支加深浅克隆：

```bash
git clone --depth 1 --branch openwrt-24.10 https://github.com/openwrt/openwrt.git
```

## 第三步：更新软件包源

OpenWrt 主仓库只放核心代码，LuCI 界面、各种软件包在独立的 feeds 仓库里。这两条命令拉取包定义、在 `package/feeds/` 下建立软链接：

```bash
./scripts/feeds update -a
./scripts/feeds install -a
```

跳过这步，`make menuconfig` 里会看不到大部分软件包。以后想加新包，重新跑一遍这两条即可。

## 第四步：配置固件

进入图形化配置界面：

```bash
make menuconfig
```

这是整个过程最关键的一步，按顺序设置：

1. **Target System**：芯片平台大类，比如 MediaTek MT7621、Qualcomm Atheros
2. **Subtarget**：同一平台下的细分，按 Flash 大小或架构分组
3. **Target Profile**：你的具体路由器型号

这三项必须与设备对应。型号怎么选，去 OpenWrt 官网的设备页查你的机型，上面会写明对应的 Target 和 Profile。选错了刷进去会变砖。

选完目标，再挑要打进固件的软件包。几个常看的：

- **LuCI → Collections → luci**：Web 管理界面，不选就没有网页后台
- **LuCI → Themes**：界面主题
- **Network → VPN** 下的各类 VPN 组件
- 你需要的额外功能包，比如 adguardhome、mosdns

每个包有三种状态：`y` 编进固件，`m` 编译成独立 ipk 但不进固件，`n` 不编译。按空格键在这几种状态间切换，按 `/` 可以搜索包名。

小 Flash 设备要克制。固件体积超了，编译会直接失败。只装真正用得上的包。

配完选 **Save**，退出。配置会存到源码根目录的 `.config` 文件里。

### 想和官方固件一样

官方下载页每个固件旁边都有个 `config.buildinfo` 文件，那是官方编译时用的配置。直接拿来当起点省事：

```bash
wget https://downloads.openwrt.org/releases/24.10.2/targets/ath79/generic/config.buildinfo -O .config
```

注意把 URL 里的版本号和 target 换成你设备的。这份配置已经选好了 Target 和 Subtarget，但 Target Profile 通常没限定，需要你再进 menuconfig 选一次自己的机型。

## 第五步：编译

先预下载所有源码，再开始编译：

```bash
make download
make -j$(($(nproc)+1))
```

`make download` 不能省。它会提前把全部依赖源码拉下来，跳过这一步直接用多线程编译，几乎必然因为某个包还没下载完而失败。

`-j` 后面的数字是并行任务数。`$(nproc)` 取 CPU 核心数，加一是给系统留余量。4 核 8 线程的机器用 8 到 9 个任务比较合适。

编译过程中屏幕会滚大量日志，正常。中途报错就按错误信息处理，多数是缺依赖或者网络问题。第一次编译耗时较长，耐心等。

如果想重新配置再编，改完 `make menuconfig` 后直接重跑编译命令即可，不用从头清理。

## 第六步：找到固件

编译成功后，固件在 `bin/targets/` 下，具体路径取决于你的 Target 和 Subtarget：

```bash
find bin/targets/ -iname "*-sysupgrade*"
find bin/targets/ -iname "*-factory*"
```

会看到两类文件：

- **sysupgrade**：从已有 OpenWrt 升级时用，保留配置
- **factory**：从原厂固件刷入 OpenWrt 时用，通常在设备首次刷 OpenWrt 时需要

名字里带 `squashfs` 的是标准版本，系统分区只读、可恢复出厂设置；带 `ext4` 的可写分区，能装更多东西但失去恢复能力。新手用 squashfs。

独立的 ipk 包在 `bin/packages/` 下，需要时单独传到路由器安装。

## 刷之前的检查

**务必核对固件文件名里的机型和你的设备一致。** 文件名里包含 target、subtarget 和型号，比如 `openwrt-24.10.2-ath79-generic-tplink_archer-c7-v2-squashfs-sysupgrade.bin`。型号对不上就不要刷。

刷机本身按设备来，多数路由器在 LuCI 的「系统 → 备份/升级」里上传 sysupgrade 文件即可。首次从原厂固件刷入通常要进原厂的恢复模式，具体步骤查你机型的 OpenWrt 设备页。

刷机有风险，会清除配置，先备份。断电可能导致设备无法启动，确保供电稳定。

## 日常维护

源码更新用 `git pull`， feeds 更新用前面那两条 `./scripts/feeds` 命令。开发分支变动很快，稳定分支更新较少但更保守。

改了配置重新编译不需要 `make clean`，直接 `make -j$(($(nproc)+1))` 就行，工具链会复用。只有换目标平台或者排查诡异问题时才需要清理。

整个过程可以浓缩成一条主线：装依赖、拉源码、更新 feeds、menuconfig 选机型和包、预下载、编译、取固件。真正需要动脑的是 menuconfig 里机型和软件包的选择，其余都是固定动作。
