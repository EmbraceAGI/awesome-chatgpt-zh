# Sora 体系化知识

> **内容更新说明 (2026.06)**：Sora 已从 2024 年初的研究预览走向产品化。OpenAI 于 **2024 年 12 月 9 日** 在 ChatGPT Plus/Pro 中正式发布首代 Sora（文生视频、图生视频、Remix、Storyboard，最高 1080p/20 秒）；随后于 **2025 年 9 月 30 日** 发布 **Sora 2**，在物理一致性、音画同步（在同一管线内生成对白、音效与背景音）、多镜头可控性方面大幅升级，并配套推出独立的 **Sora App**（含 Cameos 数字分身功能）。与此同时，AI 视频生成赛道已百花齐放，Runway、Google Veo、可灵、海螺、即梦等国内外工具同台竞争。

### 官方资源

| 名称 | 链接 | 简介 |
|------|------|------|
| Sora 官方产品页 | [链接](https://openai.com/sora/) | OpenAI Sora 产品入口与功能介绍 |
| Sora 首发公告 (Sora is here) | [链接](https://openai.com/index/sora-is-here/) | 2024.12.09 首代 Sora 产品化发布说明 |
| Sora 2 发布文 (Sora 2 is here) | [链接](https://openai.com/index/sora-2/) | 2025.09.30 Sora 2 发布，强调物理一致性、音画同步、Cameos 与 Sora App |
| 技术报告：Video generation models as world simulators | [链接](https://openai.com/index/video-generation-models-as-world-simulators/) | 2024.02 官方技术报告，阐述时空 patch + Transformer 架构与"世界模拟器"思路 |
| Sora 官方 Release Notes | [链接](https://help.openai.com/en/articles/12593142-sora-release-notes) | OpenAI 帮助中心的 Sora 版本更新日志 |

### 主流 AI 视频生成工具

| 名称 | 链接 | 简介 |
|------|------|------|
| OpenAI Sora / Sora 2 | [链接](https://openai.com/sora/) | OpenAI 文生/图生视频模型，Sora 2 支持音画同步、强物理一致性与 Cameos |
| Runway | [链接](https://runwayml.com/) | 老牌 AI 视频平台，Gen 系列主打跨镜头角色与场景一致性 |
| Pika | [链接](https://pika.art/) | 创作者友好的 AI 视频工具，含 Pikascenes、Pikaswaps 等编辑能力 |
| Luma Dream Machine | [链接](https://lumalabs.ai/dream-machine) | Luma 出品，Ray 系列模型主打电影级运动与物理表现 |
| 可灵 Kling AI | [链接](https://klingai.com/) | 快手自研视频生成大模型，支持长时长、4K 与运镜控制 |
| Vidu | [链接](https://www.vidu.com/) | 生数科技与清华联合研发，支持文/图/参考生视频 |
| 海螺 Hailuo | [链接](https://hailuoai.com/) | MiniMax 出品的 AI 视频生成工具，支持文生/图生/主体参考生视频 |
| Google Veo | [链接](https://deepmind.google/models/veo/) | Google DeepMind 文生视频模型，Veo 3 起支持原生音频，最高 4K |
| 即梦 Dreamina | [链接](https://jimeng.jianying.com/) | 字节跳动一站式 AI 创作平台，含视频生成与数字人 |

### AI 视频运镜提示词与防废片工具

| 工具 | 链接 | 简介 |
| --- | --- | --- |
| ShotGuard Studio | [在线工具](https://287523023qq-hue.github.io/ai-cinematic-skills/jimeng-zh.html) / [GitHub](https://github.com/287523023qq-hue/camera-prompt-quickcheck) | MIT 开源、纯浏览器本地运行的 AI 视频运镜物理体检与改写工具（适配 Sora、Veo、Runway、可灵、即梦、海螺），5 毫秒查出假变焦 2D 裁切与多轴运镜冲突，附 30+ 中英运镜词库与三端浏览器插件 |

### 研报（历史参考）

* [2024AIGC视频生成：走向AI创生时代：视频生成的技术演进、范式重塑与商业化路径探索-甲子光年](files/2024AIGC视频生成：走向AI创生时代：视频生成的技术演进、范式重塑与商业化路径探索-甲子光年-2024.3-49页.pdf)

> 该研报反映的是 2024 年初 Sora 研究预览期的技术与市场判断，作为行业早期观察仍有历史价值，但其结论已被后续 Sora 产品化、Sora 2 及众多竞品的发展所超越，阅读时请注意时效。
