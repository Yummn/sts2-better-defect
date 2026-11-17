# 更好的故障机器人 / BetterDefect

<!-- MOD-DOWNLOAD-ZH-START -->
## 中文下载与安装（先看这里）

- **更好的故障机器人**：请进入 [发布下载 / Releases](https://github.com/Yummn/sts2-better-defect/releases)，展开 **Assets**，选择对应平台和游戏版本的中文安装包。
- **不要下载** Code → Download ZIP 或 Source code (zip/tar.gz)：那是源码，不含可直接安装的编译产物。
- 手动上传的源码压缩包已撤下，今后只发布安装包、说明和验证资料；项目代码仍保留在仓库。

### 本轮对应安装包

- [手机 v0.113.0](https://github.com/Yummn/sts2-better-defect/releases/download/mobile-v113-pc-v111-20261117/BetterDefect-0.11.67-Android-v113.0.zip)
- [电脑 v0.111.0（尚未实机回归）](https://github.com/Yummn/sts2-better-defect/releases/download/mobile-v113-pc-v111-20261117/BetterDefect-0.11.66-PC-v111.0.zip)

以上只是本轮构建目标，其他游戏版本请查看相应历史发布；不能混装手机和电脑版。旧文档中的版本号、源码附件指引如与本节冲突，以本节及对应Release说明为准。

### 电脑版安装

1. 退出游戏，解压**电脑版安装包**。
2. 将整个 `BetterDefect` 文件夹放到游戏根目录的 `mods` 文件夹中；没有 `mods` 就新建。
3. 重启游戏，在模组列表中启用。不要只把ZIP或源码目录放在游戏根目录。

```text
Slay the Spire 2/mods/BetterDefect/BetterDefect.dll
Slay the Spire 2/mods/BetterDefect/BetterDefect.json
```

手机版请使用对应游戏版本的启动器导入安装包，不要拿电脑版代替；保留原有存档和模组配置。

依赖：需要匹配目标游戏版本的 **RitsuLib 0.6.12**。

GitHub 自动生成的 Source code 链接不能单独删除，因此请认准上面的中文安装包链接。
<!-- MOD-DOWNLOAD-ZH-END -->

> 项目分类：个人项目 / 《杀戮尖塔 2》Mod / 故障机器人扩展 / 持续维护

BetterDefect 是一个面向《杀戮尖塔 2》故障机器人的大型扩展 Mod，主要用于恢复旧卡、增加卡牌改造系统，并补充部分角色与视觉相关功能。

## 主要功能

- 恢复 26 张旧版故障机器人卡牌；
- 为 Darv 增加故障机器人专属 Ancient 卡 `偏差认知*改`；
- 为 CardBeautify 提供旧版故障机器人卡图；
- 提供持久化的 60 点三阶段卡牌改造系统；
- 支持起始打击牌替换为球状闪电；
- 修复 Fission 等部分充能球相关视觉表现；
- 持续适配不同 PC / Android 游戏版本。

动态奖励出率与卡牌禁用功能已经从 BetterDefect 拆分到独立项目：

- [DynamicCardOdds](https://github.com/Yummn/sts2-dynamic-card-odds)

## 下载与安装

1. 打开 [Releases](https://github.com/Yummn/sts2-better-defect/releases)。
2. 下载与自己游戏平台和版本一致的 ZIP。
3. 解压后，将其中的 `BetterDefect` 文件夹完整复制到游戏 `mods/` 目录。

不同游戏版本的 DLL 不可混用。

## 当前兼容版本

当前发布包覆盖：

- Android v0.103.x
- Android v0.110.1
- Android v0.111.0（已实机验证）
- PC v0.107.1

以具体 Release 文件名和说明为准。

## 当前版本

当前 README 整理时的最新版本为 `v0.11.65`。

该版本修复了 v111 消耗接口变动导致的回合中断/无法出牌，并保留弹幕齐射临时集中持续至回合结束的修复。详见 [更新与测试说明](docs/release-v0.11.65.md)。

完整版本变更、兼容性测试和每次实机验证记录请直接查看：

- [GitHub Releases](https://github.com/Yummn/sts2-better-defect/releases)

## 说明

BetterDefect 迭代频率较高，具体卡牌数值、改造规则和兼容状态可能随游戏版本变化。README 只保留当前用户最需要的信息，详细变更统一记录在对应 Release 中。
