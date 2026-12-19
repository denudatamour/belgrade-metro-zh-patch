# 《贝尔格莱德地铁的孩子们》简体中文补丁

《ベオグラードメトロの子供たち》个人汉化，适用于 Windows 64 位日版 0.2。请自备游戏本体。

**[下载最新补丁 patch.zip](https://github.com/denudatamour/belgrade-metro-zh-patch/releases/latest/download/patch.zip)** · [发布页](https://github.com/denudatamour/belgrade-metro-zh-patch/releases/latest) · [修复日志](CHANGELOG.md)

## 安装与升级

**已安装 v1.0.0 的玩家可以直接覆盖升级，无需还原日版，原存档可继续使用。**

1. 完全退出游戏，解压 `patch.zip`。
2. 把解压得到的 `resources` 文件夹复制到 `CBM.exe` 所在目录。选择合并文件夹并覆盖同名文件，保留目录里的其他文件。
3. 双击原来的 `CBM.exe`，等待出现「汉化安装完成」，点「确定」进入游戏。

复制完成后，补丁文件应位于 `CBM.exe` 同级的 `resources/app/` 下。如果从发布页下载，请选附件 `patch.zip`，跳过 GitHub 自动生成的 Source code 压缩包。

## v1.0.1 修复内容

- **第 4 章地铁战斗、第 5 章洗手台对话**　针对回看有文字、正常播放时正文可能空白的问题，调整了视频播放时的文字显示层级。逐字显示结束后，仍被隐藏的文字会在等待翻页时显示出来。
- **第 8 章火焰特效**　修正了 3 处视频文件名大小写不一致导致的加载失败。从旧存档继续游戏时也会使用正确的文件名。

## 备份与还原

安装时会自动备份原有资源包，文件名以 `app.asar.before-zh-` 开头。多次升级可能留有多份备份。

如需还原，先退出游戏，将 `resources/app` 文件夹和当前的 `resources/app.asar` 移到游戏目录外保存。再将所需备份复制回 `resources`，把副本改名为 `app.asar`。

- 恢复日版 0.2 请选 `app.asar.before-zh-de5f8354.bak`。
- 从 v1.0.0 升级后如需退回该版，请选 `app.asar.before-zh-9b2437d6.bak`。

如果提示资源包与支持的版本不匹配，请先恢复完整的日版 0.2 或 v1.0.0，再重新安装。
