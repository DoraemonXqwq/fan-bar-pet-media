# 梵 · 吧台桌宠 · 媒体素材（.pak 拆包）

主仓库：**[fan-bar-pet](https://github.com/DoraemonXqwq/fan-bar-pet)**（桌宠程序 + 语音 + 贴图）

这个仓库放的是**另一个容器** `PUKEY_GODDESS_SHOT_TRICK-Windows.pak`（565 MB）里拆出来的散文件——
`.uasset/.ubulk` 装在 `.ucas/.utoc` 里，而 **PNG / SVG / MP4 / 字体 / 本地化** 都在 `.pak` 里，之前一直没拆。

![缩略图](缩略图/梵_敬酒_A套.jpg)

## 内容

| 目录 | 数量 | 大小 | 说明 |
| --- | --- | --- | --- |
| `梵_动作视频/` | 54 | 67 MB | 敬酒 A/B/C、喝酒、待机 A/B/C、应答、提议、结算、呕吐、洗牌、胜利、鞠躬… |
| `事件过场/` | 14 | 109 MB | 预渲染过场（开门、厕所楼梯、痛苦、标题、噗叽）、事件、特写原画 |
| `玩家技能视频/` | 14 | 74 MB | 抛硬币、锤子、冰锥、打火机、兴奋剂、祈祷、吐血、双手、噗叽之吻… |
| `片头LOGO/` | 3 | 211 MB | 片头 OP（英/日/简中，1080p 大文件） |
| `游戏图片/` | 3 | — | 游戏鼠标指针 PNG |
| `字体/` | 47 | 123 MB | TTF / .ufont（含 NotoSerifSC 等） |
| `本地化/` | 49 | 87 MB | `.locres` 文本资源 |
| `Engine_编辑器素材/` | 771 | 2 MB | UE 编辑器图标（PNG/SVG），**不是游戏内容** |
| `缩略图/` | 85 | 1 MB | 每个视频的抽帧缩略图 |
| `视频索引.csv` | — | — | 中文名 / 时长 / 分辨率 / 大小 / 游戏内原路径 |
| `index.html` | — | — | 缩略图墙，点开本地看 |

## 重要：视频都是绿幕

游戏里的角色动画是 **2560×1440 绿幕（chroma key）视频**，靠材质 `MI_Boot_Fam_ChromaKey` 实时抠像合成到 3D 场景。
所以要拿透明素材，得先做一次 chroma key（抠绿）：

```bash
ffmpeg -i 梵_敬酒_A套.mp4 -vf "chromakey=0x00FF00:0.12:0.06,despill" -frames:v 1 out.png
```

`待机循环_新_01…15`（各 2 秒）+ `待机循环_新_眨眼` / `_闭眼` 是完整的待机循环素材，比 2–3 帧的翻转书细腻得多。


## 大文件去哪了（重要）

这台机器到 GitHub 的链路很不稳定，超过 ~70 MB 的 `git push` 会被 408 / 连接重置打断。
所以策略是：**能推的进仓库，推不动的放 Release**。

- 仓库里直接有：`梵_动作视频/`（54 段，67 MB）、缩略图、索引、编辑器图标、说明。
- 剩下 5 个大目录在这个仓库的 Release 里（解压后目录名和仓库一致）：

| 附件 | 对应目录 | 大小 |
| --- | --- | --- |
| `events.zip` | `事件过场/` | 109.2 MB |
| `player-skills.zip` | `玩家技能视频/` | 74.1 MB |
| `fonts.zip` | `字体/` | 123.2 MB |
| `locres.zip` | `本地化/` | 87.3 MB |
| `logo-op.zip` | `片头LOGO/` | 211.1 MB |

下载页：https://github.com/DoraemonXqwq/fan-bar-pet-media/releases/tag/media-v1

## 版权

美术 / 视频 / 字体均来自商业游戏《PUKEY_GODDESS_SHOT_TRICK》，版权归原作方，
仅供自己学习和修改使用，**请勿公开传播或商用**。字体（NotoSerifSC 等）另有各自的 SIL OFL 授权。
