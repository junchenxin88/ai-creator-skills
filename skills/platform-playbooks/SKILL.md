---
name: platform-playbooks
description: 中文内容创作者五平台（抖音、公众号、头条、视频号、X）执行清单：机制要点、爆款结构、标题封面规则、发布红线。写稿、选平台、把一篇稿拆到多个平台、发布前自查时使用。
---

# 五平台说明书

按目标平台读取 `references/` 下对应文件，逐条对照清单出稿与自查。标注【官方】【非官方】【待验证】的条目按来源可信度区别对待；数据均有出处链接，使用前请复核时效。

本技能只改结构和草稿，不代替用户在任何平台点发布。

## 先读哪一份

| 平台 | 文件 |
|---|---|
| 抖音 | [`references/douyin.md`](references/douyin.md) |
| 微信公众号 | [`references/wechat-mp.md`](references/wechat-mp.md) |
| 今日头条 | [`references/toutiao.md`](references/toutiao.md) |
| 视频号 | [`references/channels.md`](references/channels.md) |
| X | [`references/x.md`](references/x.md) |

一篇稿要拆到多个平台时，每个平台单独读对应文件，按该平台骨架重写。不要把 X 原文直接粘贴到公众号或头条。

## 怎么用

1. 先确认目标平台。用户没说时，先问发哪里，或按内容类型给出建议，再等确认。
2. 打开对应说明书，按「机制要点 → 爆款结构 → 标题和封面 → 发布时段 → 发布前检查」过一遍。
3. 标题需要更强钩子时，加跑 `viral-title-hooks`。X 原创与代发红线加跑 `x-original-content-ops`。出稿后的分数交给另一个 agent 跑 `content-scorecard`。
4. 交付时写明平台、用了哪份说明书、哪些条目是待验证。草稿标注「待本人发布」。

## 快速示例

用户说：「把这篇 X 长文改成公众号稿和一条 X 线程。」

- 公众号：读 `references/wechat-mp.md`，按长文骨架重写，第一屏给结论和可核数字。
- X 线程：读 `references/x.md`，第 1 条钩子，中间写步骤，最后一条放链接和提问。
- 两份都只出草稿。需要短视频口播时，先写口语稿；用户明确要求成片，再交给 `moneyprinterturbo`。

## 内容红线（各平台说明书里的原文仍要逐条看）

- 公众号、抖音、头条、视频号不做加密货币内容；X 可以发，但仍受负反馈规则约束。
- 不做「AI 办公」教程。
- 数字和事实要有出处；核不了就写「待实测 / 待复现」。
- 用了 AI 生成的图、文、配音，按该平台要求做声明。
