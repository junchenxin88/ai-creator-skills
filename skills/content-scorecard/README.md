# content-scorecard｜成品打分标准

**用途**：给图文、X 草稿、短视频图文稿打分。先过一票否决，再按加权细则评分。低于 8 分打回重做。打分方必须不是出稿方。

**安装**：

```bash
git clone https://github.com/junchenxin88/ai-creator-skills.git
cp -r ai-creator-skills/skills/content-scorecard ~/.claude/skills/
# Cursor 可改成 ~/.cursor/skills/ ；其他 Agent 可改成 ~/.agents/skills/
```

打分时需要对照平台规则，建议同时安装 `platform-playbooks`。

**使用示例**：「用成品打分标准给这篇公众号稿打分，列出扣分点。你是打分方，不要重写全文。」

细则见同目录 [scorecard.md](scorecard.md)。
