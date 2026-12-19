# x-hot-topic-scout｜X 热点选题侦察

**用途**：给 X 账号找热点选题，或写帖子开头。从 X、Hacker News、GitHub Trending 三路收集过门槛的题，附真实数字和来源，再结合 `viral-title-hooks` 写开头。只写文件，不代发。

**安装**：

```bash
git clone https://github.com/junchenxin88/ai-creator-skills.git
cp -r ai-creator-skills/skills/x-hot-topic-scout ~/.claude/skills/
cp -r ai-creator-skills/skills/viral-title-hooks ~/.claude/skills/
# Cursor 可改成 ~/.cursor/skills/ ；其他 Agent 可改成 ~/.agents/skills/
```

写开头前需要同时装好 `viral-title-hooks`。

**使用示例**：「按 X 热点选题侦察技能，找 3 个今天能写的 AI 选题，每题给 3 个开头。数字必须带来源，不要发帖。」

达不到门槛的题不交。核不了的数字、提问或实测不要编。
