# BS 侦探俱乐部 广播推送终端

<p align="center">
  <b>简体中文</b> · <a href="README.en.md">English</a>
</p>

本项目基于 [BS-Zelda-Satellaview-Terminal](https://github.com/kiriqaq/BS-Zelda-Satellaview-Terminal) ，是特定为<strong>《BS侦探俱乐部 \~雪中消失的过去\~》银河战士贴吧社区版本汉化</strong>所制作的第三方辅助工具。功能与原项目基本相同，通过 Python 与 Mesen 模拟器联动，在虚拟时钟走到 18:00 的瞬间把广播数据推进模拟器的 `Satellaview/` 目录，同时开始播放对应的 `.wav` 广播音轨，以此模拟 Satellaview 游戏的实时同步广播功能。

《BS侦探俱乐部 \~雪中消失的过去\~》为纯 SoundLink 游戏，相较于《BS塞尔达传说》不再提供“视频遮罩"与"结算单"等内容，但由于游戏中篇存在游戏内发音场景，仍需要额外的Lua脚本进行捕获。

汉化已正式发布，详见（可能需要BiliBili平台账号）：[发布视频](https://www.bilibili.com/video/BV1NA1uzwErf)、[前篇录像](https://www.bilibili.com/video/BV1v2sG6oE5f/)、[中篇录像](https://www.bilibili.com/video/BV1EisH6sEH9/)、[后篇录像](https://www.bilibili.com/video/BV13QsH65EGH/)

## 使用要求

* **软件环境**：
    * Windows 10 / 11 系统。
    * Python 3.9 或更高版本。
    * [Mesen 模拟器](https://www.mesen.ca/)（本项目的测试版本为 MesenCE-2.2.1 ）。
* **核心 BIOS**：自备日文无DRM版本的 BS-X BIOS 固件，例如 `BS-X BIOS (Japan) [No DRM].sfc`。
* **广播数据**：`bstantei/` 目录（城镇 `0/`、三篇 `1/` `2/` `3/` 与 `wav/`），请自备并放在 Mesen 模拟器根目录（与本程序同级即可）。

## 构建流程

1. **安装依赖**：

   ```bash
   pip install -r requirements.txt
   ```

2. **配置模拟器**：
   * 下载并安装 Mesen，**必须**选择 `Store the data in same folder as the application`，且**路径不要带中文**。
   * 关闭模拟器。

3. **启动程序**：
   * 运行 `python main.py`。
   * 程序会自动识别同目录下的 `Mesen.exe`，识别结果与 BIOS 路径在“显示监视面板 / 高级设置”里各有一行只读输入框（`Mesen` / `BIOS`）。
   * 首次使用必须先创建人物，请跟随流程创建人物并成功进入城镇后，再关闭Mesen窗口，之后即可进行广播数据推送。
   * 选择要推送的篇章：**前篇 / 中篇 / 后篇**。
   * 界面语言默认跟随系统：系统语言为简体/繁体中文时用简体中文，其它语言用 English；也可在“显示监视面板 / 高级设置”右下角手动切换。
   * 点击第 3 步按钮，程序将自行启动 Mesen 模拟器，中篇还会额外启动Lua脚本。时钟走到 **18:00:00** 触发推送并起播音频，正式放送游戏。

4. **注意事项**：
   * **请勿使用含中文的目录**。
   * 请勿在运行中关闭或修改 Lua 脚本。
   * 游玩过程中请勿使用模拟器的快速存档/读档及快进等一切与游戏和广播终端本身无关的功能。

## 许可证

本项目采用 **MIT License** 开源，可以自由使用、修改和分发，但请保留原作者信息。

本项目使用的思源黑体（Source Han Sans）由 Adobe 与 Google 共同开发，采用 [SIL Open Font License 1.1](https://openfontlicense.org) 授权。Copyright © 2014-2021 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'.
