# 舍友联机小屋 · PCL 便携版

给宿舍朋友用的 Minecraft 三整合包一键安装分发。**只有一个约 2.5 MB 的轻量 zip**；真正的 PCL 2.13.1.1 是启动器和游戏下载/安装器，首次点击自动获取约 1.75 GiB 的整合包、Forge、Minecraft 资源与便携 Java 21。

## 下载

[**下载 RoommateHub-PCL-v1.0.0.zip**](https://github.com/Gravissue/mc-coop-packs/releases/download/packs-v1.0.0/RoommateHub-PCL-v1.0.0.zip) · [SHA256SUMS.txt](https://github.com/Gravissue/mc-coop-packs/releases/download/packs-v1.0.0/SHA256SUMS.txt)

外层 zip：2,599,345 字节，SHA-256 `f03216980c6eda7590e36614f914bb889717f899b805e6fcb0e9f28cc764ecd4`。

## 怎么用

1. 完整解压到一个目录，至少留 8 GB 空闲（装完后约 4.5～5 GB）。
2. 双击任意一个 `启动游戏-*.bat`，或者双击 `一键安装并启动.bat` 选 1 / 2 / 3。首次会自动下载、校验、解压全部三个整合包，然后 PCL 自己补全 Forge、依赖库和资源，最后重新打开 PCL 并选中你点的整合包。
3. 第一次用 PCL，在界面左侧选【离线登录】，填英文/数字/下划线昵称，再点击【启动游戏】。详细说明都在 zip 内的 `使用说明.txt`。

## 包含的三个包

| 实例 | Minecraft / Forge | 模组数 | 归档 SHA-256 |
|---|---|---:|---|
| NightfallCraft - The Casket of Reveries | 1.20.1 / Forge 47.4.4 | 199 | `e45a475d203b2e8f87330fea43c047283216e1c850943080bfa847594ad70725` |
| Skillet Man | 1.20.1 / Forge 47.4.0 | 96 | `bb912e67d374088f9f11cba90b62c81966d95ca74593d84be089893f659c3bb3` |
| No Flesh Within Chest 1.0.2-DIM | 1.19.2 / Forge 43.3.5 | 174 | `b7ab01d66fdf6846fd62fa31f895f6e93ab102d9f6cb3c9510bd899e8bed7c16` |

三个归档已补齐所需模组，并剔除了原个人的存档、日志、缓存、令牌、硬件指纹与带密码的配置。首次运行时还下载 `runtime21.zip`（Java 21.0.3 Microsoft，SHA-256 `e9c52c91afc9fcfeb502e47c142cc76a14e7f60a6dca3a644e4de60d100e6f21`）。

## 为什么是 PCL 2.13.1.1

- 随包 PCL 是本机官方安装文件的原始字节，SHA-256 `109f1208504299a11a7aadc5ac78307467d8be1e73dd33bd00d4789afce6b1e1`，未改一字节，也没有关闭或替代它的下载器。它自己下载 Forge 安装器/处理器/依赖库、Minecraft 客户端与资源。
- 更新的 PCL 2.99.2.0 实测报错不再提供 MC 下载功能，所以包内关闭自动更新，请勿升级到 2.99+。
- 随包便携 Java 21 通过 PCL 自身的版本级设置固定，避开它自动误选系统 Java 25 导致 NFWC 崩溃的问题；移动整个目录后，脚本会自动迁移固定路径。

## 实测

最终 zip 原样解压到空目录，原版 PCL 自动补全三个实例（199 / 96 / 174 个 jar），第二次运行直接复用全部安装并用约 3 秒切换版本。PCL 自己启动三包到完整初始化（日志 `Sound engine started` / `Game took … seconds to start`），统一使用随包 Java 21：Nightfall 65.058 s、Skillet 36.447 s、NFWC 44.947 s。最终 zip 又被匿名下载并与本地 SHA-256 核对一致。

PCL 是龙腾猫跃/成都瓜皮龙科技有限公司的作品；本项目只做资源整理、下载脚本和原样分发。
