<p align="center">
  <a href="#quickstart">
    <img src="media/hero-banner.png" alt="chao-remotion · 小超风格 Vibe Motion 知识类视频 Skill" width="100%" />
  </a>
</p>

<h1 align="center">chao-remotion</h1>

<p align="center">
  <strong>Vibe Motion for Knowledge Videos · 用 AI Agent 把 Markdown 知识稿做成小超风格 Remotion 动效视频</strong>
</p>

<p align="center">
  <a href="#quickstart"><img src="https://img.shields.io/badge/Claude_Code-Supported-232838?style=flat-square" alt="Claude Code" /></a>
  <a href="#quickstart"><img src="https://img.shields.io/badge/Codex-Supported-2150b4?style=flat-square" alt="Codex" /></a>
  <a href="#quickstart"><img src="https://img.shields.io/badge/Antigravity-Supported-b8532a?style=flat-square" alt="Antigravity" /></a>
  <a href="skills/chao-knowledge-video/assets/starter/package.json"><img src="https://img.shields.io/badge/Remotion-4.0-2f7d4f?style=flat-square" alt="Remotion 4" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-6b6f7d?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="#showcase">实战动效展示</a> ·
  <a href="#workflow">五步工作流</a> ·
  <a href="#visual-system">视觉语言与组件</a> ·
  <a href="#quickstart">三端安装上手</a> ·
  <a href="#scope">开源范围</a>
</p>

---

做技术科普和工程原理视频时，最耗时间的往往不是写稿，而是把抽象机制变成画面清晰、节奏对拍的动态视频。**chao-remotion** 把跑通真实流量的 Vibe Motion 工程工作流封装成标准 Agent Skill，首期开源**知识类视频 Skill（`skills/chao-knowledge-video`）**，在 **Claude Code**、**Codex**、**Antigravity** 中安装即可使用：

- **机制优先，告别静态 PPT 翻页**：围绕对象状态变化、信号传播、防线绕过与原图圈选组织动画，把因果演出来，把完整解说留给字幕与配音。
- **真实音频驱动时间轴 + 本地算法提示音**：支持自配 Key 火山 TTS 与导入逐句录音，按真实解码时长生成 48 kHz 帧精确主音轨，内置 9 种纯数学波形合成的 UI 提示音（零第三方版权素材）。
- **逐章有声审片，边看边改**：做完第一章自动拉起 Remotion Studio 并给出可点击章节链接，满意说「继续」再推进下一章，避免盲渲整片返工。

<a id="showcase"></a>

## 实战作品展示（真实成片动效）

以下两期 Agent 硬核知识视频均由本套小超风格工作流制作，在抖音分别跑出 **18.9 万** 与 **8.6 万** 播放：

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.douyin.com/video/7693089537089604874">
        <img src="media/chao-knowledge-in-action.gif" alt="用户中途取消，Agent 任务怎么停下来？" width="100%" />
      </a>
      <p>
        <strong><a href="https://www.douyin.com/video/7693089537089604874">用户中途取消，Agent 任务怎么停下来？</a></strong><br />
        抖音播放 <strong>18.9 万</strong> · <a href="https://www.douyin.com/video/7693089537089604874">抖音原片</a> · <a href="https://www.bilibili.com/video/BV1Twpg6wEG2/">B站原片</a>
      </p>
      <p>
        从一次「停止」操作追到取消信号传播树、进程组清理、会话历史 <code>tool_use / tool_result</code> 配对与中途插话排队。
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.douyin.com/video/7688214970668043539">
        <img src="media/sandbox-in-action.gif" alt="Agent 的沙箱机制是如何实现的？" width="100%" />
      </a>
      <p>
        <strong><a href="https://www.douyin.com/video/7688214970668043539">Agent 的沙箱机制是如何实现的？</a></strong><br />
        抖音播放 <strong>8.6 万</strong> · <a href="https://www.douyin.com/video/7688214970668043539">抖音原片</a> · <a href="https://www.bilibili.com/video/BV1FBaZ6LEAb/">B站原片</a>
      </p>
      <p>
        用 base64、管道拼接、临时脚本三种绕过演示切入四维隔离模型，拆解 Linux Bubblewrap、macOS Seatbelt 与微型虚拟机取舍。
      </p>
    </td>
  </tr>
</table>

> 两期成片中的 **状态传播树**、**多路穿透防线对照**、**原图多栏圈选聚焦** 3 套高复用镜头，均已脱敏整理进 [mechanism-patterns.md](skills/chao-knowledge-video/references/mechanism-patterns.md)，供 Agent 写新动画时参照。

<a id="workflow"></a>

## 五步 Vibe Motion 工作流

<p align="center">
  <img src="media/workflow-pipeline.png" alt="Vibe Motion 五步制作工作流" width="100%" />
</p>

完整流程由 [SKILL.md](skills/chao-knowledge-video/SKILL.md) 驱动，所有工程源码、音轨与成片都隔离在新建的视频项目目录中，不污染源稿仓库：

1. **读稿初始化**：运行 `init.py` 从现成 Markdown 拆分章节和意群，复制独立 Remotion 模板与脚本。
2. **锁定真实时间轴**：运行 `audio.py`（自配 `VOLC_TTS_API_KEY` 调火山 TTS，或 `--recordings` 导入逐句录音），输出 48 kHz 帧精确主音轨并同步帧号；专名读音微调支持 `--only` 局部重配。
3. **机制动画与提示音**：按语义编写每章 TSX 场景，按需在 `sound-plan.json` 填入事件并用 `mix_effects.py` 合成无削波提示音。
4. **逐章有声审片**：每做完一章先跑 `npm run typecheck`，再用 `preview.py --chapter N` 拉起 Remotion Studio 返回章节链接；确认后再推进下一章。
5. **导出验收成片**：全片确认后说「出片」，执行 `npm run render` 生成 1920×1080、30 fps 的 MP4 成片并用 `ffprobe` 校验。

<a id="visual-system"></a>

## 视觉语言与组件积木

<p align="center">
  <img src="media/visual-system.png" alt="小超知识类视觉语言与组件系统" width="100%" />
</p>

模板目录 [`skills/chao-knowledge-video/assets/starter/src/components/`](skills/chao-knowledge-video/assets/starter/src/components) 内置以下开箱可用的知识类组件：

- **章节骨架与转场**：`ChapterShell`（顶部双色主题名、完整章节胶囊导航、底部单行字幕、按时长比例分段进度条）、`SceneChain`、`MotionSceneChain`（`rise` / `turn` / `push` 连续平面交接）。
- **数据与机制卡片**：`Card`、`Kicker`、`SegmentBar`、`RankTable`、`NoteCard`、打字机 `typed` / `Caret`。
- **原稿配图聚焦**：`FigureFocus`、`fitBox`、`FocusRing`（单色描边）、`FigureRings`、`MediaWindow`（稿件自带本地图就聚焦复用，没图就全用 Remotion 动画）。
- **通用图标与脱敏对话台**：`Icons`（12 枚线性工程概念图标）、`Figures`（`AgentBot`、`UserIcon`、`UserBubble`、`KeyCap` 键帽）与脱敏版 `DialogueStage` / `DialogueAvatar`（内置通用 SVG 头像，也支持替换成你自己的头像图片）。

详细设计规则见 [视觉规范](skills/chao-knowledge-video/docs/style.md) 与 [对话开场台说明](skills/chao-knowledge-video/references/dialogue-opening.md)。

<a id="quickstart"></a>

## 安装与 60 秒上手

### 第一步：安装 Skill（支持 Claude Code / Codex / Antigravity）

**方式一：CLI 一键安装（推荐）**

```bash
npx skills add itwanger/chao-remotion
```

**方式二：发给助手安装**

在 Claude Code、Codex 或 Antigravity 中发送：

```text
帮我安装一下小超知识类视频 Skill：https://github.com/itwanger/chao-remotion
```

<details>
<summary><strong>方式三：手动克隆并软链接到三端 Skills 目录</strong></summary>

```bash
git clone https://github.com/itwanger/chao-remotion.git
ln -s "$(pwd)/chao-remotion/skills/chao-knowledge-video" ~/.claude/skills/chao-knowledge-video
ln -s "$(pwd)/chao-remotion/skills/chao-knowledge-video" ~/.codex/skills/chao-knowledge-video
ln -s "$(pwd)/chao-remotion/skills/chao-knowledge-video" ~/.gemini/antigravity/skills/chao-knowledge-video
```

</details>

### 第二步：把 Markdown 知识稿发给助手开工

准备好你自己的 Markdown 知识稿（若稿件引用了本地架构图，一并放好原图），发给助手：

```text
用小超知识类视频 Skill 制作 /你的路径/article.md
```

第一章完成后，助手会自动返回可点击的 Remotion Studio 链接（如 `http://127.0.0.1:3000/Chapter1`）。看过画面与声音后，可以按需提出修改意见，或回复「继续」制作下一章；全片确认后回复「出片」导出 MP4。

<details>
<summary><strong>本地先跑 30 秒「前缀缓存」迷你示例验证环境</strong></summary>

环境要求：Node.js 22+、Python 3.9+、FFmpeg / ffprobe。在 `skills/chao-knowledge-video/` 目录下执行：

```bash
python3 scripts/init.py examples/prefix-cache.md /tmp/chao-cache-demo
cd /tmp/chao-cache-demo
npm ci

# 配音二选一：自配 Key 火山 TTS，或导入逐句录音（001.wav / 002.mp3 ...）
export VOLC_TTS_API_KEY="你的火山语音API_Key"
python3 audio.py \
  --volc-speaker "你的音色ID" \
  --volc-resource "你的资源ID" \
  --volc-model "你的模型名称"
# 或者：python3 audio.py --recordings ./recordings

# 可选：混入本地算法合成提示音
python3 mix_effects.py

# 启动第一章有声预览
python3 /你的路径/chao-remotion/skills/chao-knowledge-video/scripts/preview.py \
  --project /tmp/chao-cache-demo \
  --chapter 1
```

更多细节见 [本地开发说明](skills/chao-knowledge-video/docs/development.md) 与 [配音与音效说明](skills/chao-knowledge-video/docs/audio.md)。

</details>

<a id="scope"></a>

## 开源范围与后续规划

| 类别 | 说明 |
| --- | --- |
| **本期已开源** | `chao-knowledge-video` 完整工作流与视觉规范；脱敏版 Remotion 模板、机制组件与通用对话开场台；3 套提炼自 18.9 万 / 8.6 万成片的机制镜头参考源码；30 秒前缀缓存验证示例；自配 Key 火山 TTS 与录音导入脚本；9 种本地算法合成 UI 提示音与混音脚本；跨平台 Studio 预览脚本。 |
| **暂未开源 / 需自备** | 个人复刻音色与私有读音词典（配音需自行配置 `VOLC_TTS_API_KEY` 与音色参数，或导入自己的录音）；写稿脚本 Skill；视频封面生成；截图占位符流程。 |

### Skill 清单

| Skill | 目录 | 状态 | 适用题材 |
| --- | --- | --- | --- |
| `chao-knowledge-video` | [`skills/chao-knowledge-video/`](skills/chao-knowledge-video/SKILL.md) | 已开源 | 技术原理、架构机制、工程概念讲解 |
| 实测与产品演示类 | 规划中 | 待整理 | 工具实操、产品对比与真实录屏拆解 |

## 许可说明

本仓库的原创代码、脚本与模板使用 [MIT 许可](LICENSE)。展示的实战视频、视频内原始界面与第三方素材保留各自权利；Remotion 的使用遵循其[上游许可](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)。
