<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="green-hell-crafting-helper" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/green-hell-crafting-helper/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/green-hell-crafting-helper?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Green%20Hell-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/greenhell/mods/145"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **简体中文**

在《Green Hell》（绿色地狱）里，没制作过的配方是看不到的。Steam 上很多差评都说，光是为了知道制作台上该放什么，
就得在第二块屏幕上开着维基或 YouTube。

Crafting Helper 在游戏里加入了一本**配方书**：

| | |
|---|---|
| **K** | 打开 / 关闭配方书（随时可用：走路时或打开背包时）。 |
| **搜索** | 输入物品**或材料**：输入“石头”就能找到所有用到石头的配方。 |
| **现在能做** | 只显示你现在用背包里的东西（以及手上拿着的）能做的，以及能做几次（`可做 x3`）。 |
| **材料** | 每种材料显示 `已有 / 需要`。如果某种材料本身也有配方，点击 **配方** 即可跳转。**可用于制作** 列表显示某个物品的用途。 |
| **放上制作台** | 一键把所有材料放上制作台，包括你扛着的重物，比如长木棍。然后只需按 **制作**。 |
| **固定到屏幕** | 最多固定 5 个配方。它们会留在屏幕上，实时显示 `已有 / 需要`，集齐时会提示你，**Shift+K** 可隐藏 / 显示。 |
| **建造** | 建筑（庇护所、火堆、架子……）及其所需材料。 |

- 未解锁的配方（还没找到的图纸）会标记为**未解锁**。
- **提示：**缺少的材料如果现在就能用身上的东西做出来，会标记为**现在能做**。捡到的东西让你能制作从没做过的物品时，会弹出提示（「新：现在可以制作 ... [K]」）。
- 使用游戏自己的物品名称和图标，因此跟随游戏语言。模组自己的文字也有简体中文。
- Esc 先清空搜索，再关闭配方书。配方书打开时，按键不会触发游戏操作。

## 安装
**最简单：** 下载 `GreenHellCraftingHelper-<版本>-with-BepInEx.zip`，解压到 Green Hell 文件夹（`GH.exe` 旁边）。
里面包含 BepInEx 和本模组。启动游戏后按 **K**。

**手动：**
1. 安装 **BepInEx 5**（x64）：从 [BepInEx 发布页](https://github.com/BepInEx/BepInEx/releases) 下载
   `BepInEx_win_x64_5.4.23.x.zip`，解压到 Green Hell 文件夹（`GH.exe` 旁边）。启动一次游戏再退出。
2. 把 `GreenHellCraftingHelper` 文件夹复制到 `Green Hell\BepInEx\plugins\`。
3. 启动游戏后按 **K**。

## 设置
`Green Hell\BepInEx\config\immortalsouul.greenhell.craftinghelper.cfg`（首次启动后生成）：
- `OpenRecipeBook`：快捷键（默认 `K`）。
- `ShowAllRecipes`：`true` 显示游戏中的所有配方；`false` 只显示笔记本里已有的配方（不剧透）。
- `Scale`：界面缩放（`0` = 自动）。
- `ShowBackpackHint`：打开背包时显示的小提示“[K] 配方书”。
- `TogglePinnedRecipes`：隐藏 / 显示固定配方的按键（默认 `Shift+K`）。
- `NotifyPinnedReady`：固定配方的材料集齐时的提示。
- `NotifyNewCraftable`：捡到的东西让你能制作从没做过的物品时的提示。
- `CheckForUpdates`：每次启动游戏时向 GitHub 查询一次最新版本号。设为 `false` 可关闭。
- `SendErrorReports`：模组出错时会发送一份简短报告（错误文本、模组和游戏版本，不含个人数据），以便修复。设为 `false` 即可关闭。

## 兼容性
- 已在 Green Hell **v2.9.5**（build 114117）生存模式中测试：单人和合作（房主 + 一位好友）。
- 不修改游戏文件，也不碰你的存档。固定的配方保存在配置文件中。
- 合作：房主和安装了模组的好友都能使用（每个人有自己的配方书和制作台）。没有安装模组的玩家不受影响。

## 更新记录
见[英文页面](README.md#changes)。

## 卸载
删除 `BepInEx\plugins\GreenHellCraftingHelper`。

## 致谢
- 模组由 Claude（Anthropic 的 AI）为 [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull) 制作，由其发布。
- BepInEx 和 HarmonyX 由 BepInEx 团队开发。
- Green Hell 由 Creepy Jar 开发。

## 许可
© 2026 ImmortalSouull。保留所有权利——本模组**不是开源的**。它只发布在 GitHub 和 [Nexus Mods](https://www.nexusmods.com/greenhell/mods/145)。你可以游玩、在视频和直播中展示（注明模组名、作者 ImmortalSouull 以及下载页面并附链接），也可以加入 Nexus Collections。重新上传、修改版本、翻译和复用代码需要我的许可——Discord：**immortal_souul**。完整条款：[LICENSE](LICENSE)；第三方部分：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
