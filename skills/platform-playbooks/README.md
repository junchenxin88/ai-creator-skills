# platform-playbooks｜五平台说明书

**用途**：抖音、公众号、头条、视频号、X 的推荐机制要点、爆款结构、标题封面规则、AI 声明等红线，做成可勾选清单。也用于把一篇稿拆到多个平台。

**安装**：

```bash
git clone https://github.com/junchenxin88/ai-creator-skills.git
cp -r ai-creator-skills/skills/platform-playbooks ~/.claude/skills/
# Cursor 可改成 ~/.cursor/skills/ ；其他 Agent 可改成 ~/.agents/skills/
```

复制时带上整个 `references/` 目录。

**使用示例**：

- 「按抖音说明书检查这篇图文」
- 「这条选题更适合发哪个平台？」
- 「把这篇 X 长文按公众号骨架改一版草稿，不要发布。」

平台文件：

- [references/douyin.md](references/douyin.md)
- [references/wechat-mp.md](references/wechat-mp.md)
- [references/toutiao.md](references/toutiao.md)
- [references/channels.md](references/channels.md)
- [references/x.md](references/x.md)

> 资料截至 2026-11，平台规则会变，引用前请点开出处复核。
