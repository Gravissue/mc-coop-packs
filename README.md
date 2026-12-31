# 舍友联机小屋

给宿舍几个人用的 Minecraft 整合包一键下载／启动工具。启动器只有几 MB，首次运行后会自动下载并校验三个整合包与 Java 17，不需要预先安装 Java 或 Forge。

## 舍友怎么用

1. 把收到的 `舍友联机小屋-v1.0.0.zip` 整个解压到一个普通文件夹，不要只拖出里面的程序直接运行。
2. 双击 `舍友联机小屋.exe`。首次打开会生成一个 `Player1234` 形式的昵称，可以改成自己的英文名。
3. 先点选要玩的世界（NightfallCraft / Skillet Man / No Flesh Within Chest），再点“一键启动”。默认安装到 `%LOCALAPPDATA%\RoommateHub`，也可点“更改”换到其他盘。
4. 首次会自动下载约 1.8 GB 的 Java 与整合包，再补全 Minecraft／Forge 依赖；之后按钮变成“启动”，直接进入游戏。下载中断时再次点击会断点续传。
5. 同一时间只下载并启动当前选中的世界，但三个包都会补齐；下次切换到另一个世界无需重复下载组件。

## 注意事项

- 仅支持 64 位 Windows 10/11。首次安装建议至少留 8 GB 空间；内存档可选 4/6/8/12 GB，低内存电脑建议 4 GB，不要超过自己电脑的舒适范围。
- 首次准备时会依次校验并解压，下载期间请勿退出。准备完成后启动的是标准 Forge 客户端；联机时所有人要选择**同一个世界**并保持加载器版本一致，再由其中一人开放局域网或进入同一个服务器。
- 启动失败时界面会弹出简要原因；详细记录位于 `%LOCALAPPDATA%\RoommateHub\logs\launcher.log`，安装目录内 `instances\<世界>` 是各自独立的游戏目录。
- 网络下载使用固定的 SHA-256 校验；镜像只负责传字节，校验不通过会自动重试或切换线路。请保留分发包内的校验值，以便核对启动器是否完整。

## 发布资源

下载地址与四份资源的 SHA-256 见 [v1.0.0 Release](https://github.com/Gravissue/mc-coop-packs/releases/tag/packs-v1.0.0)。Release 中的压缩包由启动器自动取用，无需手动下载。

启动器内置的 Minecraft 启动后端基于 MIT 许可的 [cmd-launcher](https://github.com/telecter/cmd-launcher) 修改，许可文本随发布包附带。
