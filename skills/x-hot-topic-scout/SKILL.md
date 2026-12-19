---
name: x-hot-topic-scout
description: >-
  给 X 账号找热点选题或写帖子开头时用：X + Hacker News + GitHub Trending 三路过门槛、附真实数字，对标头部号，结合 viral-title-hooks 写 3 个开头并自检。
---
# X 热点选题侦察

## 数据源（每条必附来源链接 + 真实数字 + 抓取时间（当地时区））
1. **X**：搜 48 小时内 AI 热帖（中英文）。门槛：浏览 ≥5 万 或 点赞 ≥500。记浏览/点赞/转发/回复和评论区真实提问。
2. **Hacker News**：`https://hn.algolia.com/api/v1/search?query=AI&tags=story&numericFilters=created_at_i>(48h前 unix),points>100`，门槛 >100 分。
3. **GitHub Trending**：`https://github.com/trending?since=daily`，门槛当天 >500 新星且与 AI 相关。

达不到门槛的不交。英文源的题若中文圈没有过门槛的同题帖，写明「英文圈已爆、中文还没人讲」并优先。

## 对标
查头部中文 AI 号（如 @Khazix0918、@dotey、@op7418）最近 7 天浏览最高的帖；同类题加分，原句当开头对标。

## 打分与去重
热度数字 > 中文圈没人写 > 对标同类 > 读者提问。对照已有选题池去重，取前 3。

## 写开头（写任何 X 帖开头都照做）
1. 先加载 `viral-title-hooks` 技能。
2. 每题 3 个不同开头，套对标原句式，只换产品名和可核数字；每个注明套的哪条原句（链接+浏览数）。
3. 走它的自检：读者 3 秒内要知道「用谁、做出了什么」，不讲解软件是什么。

## 红线
不编造数字、提问或实测；没真用过的工具只写解读。爆料标「传闻」。只写文件、不代发。
