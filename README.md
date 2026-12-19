# ai-creator-skills

这是一套给中文内容创作者用的 Agent Skills。装进 Claude Code、Cursor 或其他能读 `SKILL.md` 的工具之后，你可以直接让 Agent 按固定规矩写稿、改标题、打分、拆平台、出图，少走弯路。

仓库里有两类东西：

- **原创技能**：标题钩子、X 热点选题、X 原创运营、成品打分、五平台说明书、扁平视觉规范。这几份是这个仓库真正要维护的。
- **第三方官方技能**：MoneyPrinterTurbo、Scrapling、dsh-superagent。文件按原项目收录，版权归原作者。

X 相关流程默认只出草稿。Agent 不代发、不自动发帖；打分的人和写稿的人必须分开。

## 技能对照表

| 技能 | 解决什么问题 | 路径 | 主要产出 |
|---|---|---|---|
| [viral-title-hooks](skills/viral-title-hooks) | 标题写成说明书腔、弱钩、关键词堆砌 | [`skills/viral-title-hooks`](skills/viral-title-hooks) | 套用对标句式后的主标题 / 封面大字候选 |
| [x-hot-topic-scout](skills/x-hot-topic-scout) | X 选题靠感觉，热点数字对不上来源 | [`skills/x-hot-topic-scout`](skills/x-hot-topic-scout) | 过门槛的热点选题 + 每题 3 个开头 |
| [x-original-content-ops](skills/x-original-content-ops) | X 帖、串推、Articles 容易踩原创与合规红线 | [`skills/x-original-content-ops`](skills/x-original-content-ops) | 原创自查清单 + 可交给本人发布的草稿 |
| [content-scorecard](skills/content-scorecard) | 出稿人自己给自己打分，问题看不出来 | [`skills/content-scorecard`](skills/content-scorecard) | 一票否决结果 + 五项加权分（满分 10，低于 8 打回） |
| [platform-playbooks](skills/platform-playbooks) | 同一篇稿直接复制到抖音 / 公众号 / 头条 / 视频号 / X | [`skills/platform-playbooks`](skills/platform-playbooks) | 按平台改过的结构、标题、封面和发布前检查 |
| [flat-ui-design-system](skills/flat-ui-design-system) | 封面和信息图像廉价 AI 塑料图：渐变、噪点、满屏字 | [`skills/flat-ui-design-system`](skills/flat-ui-design-system) | 扁平信息图 / HTML 卡 / 封面构图说明 |
| [moneyprinterturbo](skills/moneyprinterturbo) | 有口播稿，还要一条能看的短视频成片 | [`skills/moneyprinterturbo`](skills/moneyprinterturbo) | 【第三方】主题或脚本生成的 MP4 |
| [scrapling](skills/scrapling) | 网页抓取、反爬页面、写爬虫 | [`skills/scrapling`](skills/scrapling) | 【第三方】抓取代码或抽取结果 |
| [dsh-superagent](skills/dsh-superagent) | 学习 DeepSeek 原型里的飞书 / GitHub 读取 Skill | [`skills/dsh-superagent`](skills/dsh-superagent) | 【第三方】需配合原 bundle，单独安装基本不能用 |

第三方目录里的 `SKILL.md` 保持原文。MoneyPrinterTurbo 的 frontmatter 名称是 `moneyprinterturbo-video`，Scrapling 是 `scrapling-official`，和文件夹名不完全一样，这是原项目写法。

## 安装

先把仓库拉下来：

```bash
git clone https://github.com/junchenxin88/ai-creator-skills.git
cd ai-creator-skills
```

三套工作流需要这 6 个目录：`viral-title-hooks`、`x-original-content-ops`、`content-scorecard`、`platform-playbooks`、`flat-ui-design-system`、`moneyprinterturbo`。每个目录里都要有 `SKILL.md`，参考文件和脚本要一起复制。

找 X 热点选题时，再装 `x-hot-topic-scout`。它写开头时会加载 `viral-title-hooks`，两个一起复制。

### Claude Code

```bash
mkdir -p ~/.claude/skills
cp -r skills/viral-title-hooks skills/x-original-content-ops skills/content-scorecard \
  skills/platform-playbooks skills/flat-ui-design-system skills/moneyprinterturbo \
  ~/.claude/skills/
cp -r skills/x-hot-topic-scout ~/.claude/skills/
```

只给当前项目用，把目标改成项目里的 `.claude/skills/`。装好后在对话里输入 `/skills` 确认能看到这些名字。

### Cursor

```bash
mkdir -p ~/.cursor/skills
cp -r skills/viral-title-hooks skills/x-original-content-ops skills/content-scorecard \
  skills/platform-playbooks skills/flat-ui-design-system skills/moneyprinterturbo \
  ~/.cursor/skills/
cp -r skills/x-hot-topic-scout ~/.cursor/skills/
```

只给当前项目用，复制到项目里的 `.cursor/skills/` 或 `.agents/skills/`。Cursor 也会读取 `~/.claude/skills/`。

### 其他 Agent

多数兼容 Agent Skills 的工具会读用户目录下的 `~/.agents/skills/`，或项目里的 `.agents/skills/`：

```bash
mkdir -p ~/.agents/skills
cp -r skills/viral-title-hooks skills/x-original-content-ops skills/content-scorecard \
  skills/platform-playbooks skills/flat-ui-design-system skills/moneyprinterturbo \
  ~/.agents/skills/
cp -r skills/x-hot-topic-scout ~/.agents/skills/
```

如果工具文档写了别的路径，以那个工具为准。复制时保持「一个技能一个文件夹，文件夹里直接放 `SKILL.md`」。

第三方技能按需再装：

```bash
cp -r skills/scrapling ~/.claude/skills/          # 或 ~/.cursor/skills/ 、~/.agents/skills/
# dsh-superagent 的 SKILL.md 在子目录里，Claude Code 需要摊平复制：
cp -r skills/dsh-superagent/dsh-superagent-feishu skills/dsh-superagent/dsh-superagent-github ~/.claude/skills/
```

Scrapling 还要先装库本身，见 [skills/scrapling/README.md](skills/scrapling/README.md)。dsh-superagent 脱离原 bundle 基本无法使用。

## 3 套开箱即用的组合工作流

下面三段提示词可以直接复制。先把对应技能装好，再把方括号里的材料换成你的。

### 1. X 长文草稿质检（只出草稿，不发帖）

用到：`viral-title-hooks` → `x-original-content-ops` → `content-scorecard`

写稿和打分必须拆开。同一段对话里不要让写稿的 Agent 给自己打分；另开一个对话，或换一个 Agent，只做打分。全程不要登录 X，不要调用发帖接口，不要自动发布。

**第一步：写稿（对话 A）**

```text
请按 ai-creator-skills 做一篇 X Article 草稿，只交付草稿，不要发帖，不要生成自动发布步骤。

材料：
- 选题 / 已有草稿：【粘贴】
- 可核对的事实、链接、截图说明：【粘贴；没有就写“待实测”】

按这个顺序做：
1. 先读 viral-title-hooks：主标题从对标句式套用，只换产品名和可核数字。标题要短，但要像人说话，不要压成关键词堆砌。封面图用真实画面主体（人、动物、代码屏幕、编辑现场），不要做成满屏字；封面大字只留一行短钩子。
2. 再读 x-original-content-ops 和 references/articles-playbook.md：按 Articles 结构写正文，做原创自查。禁止编造实测、数据、截图和模型能力。核不了的数字写成“待实测 / 待复现”。
3. 交付物只要这些：主标题 3 个候选、封面构图说明、Article 正文草稿、原创自查勾选结果。不要输出“已发布”，不要替我点发送。

写完后停住，等我把草稿交给另一个对话打分。
```

**第二步：打分（对话 B，换一个 Agent 或新开对话）**

```text
你是打分方，不是出稿方。请用 content-scorecard 给下面这篇 X Article 草稿打分。先读 scorecard.md，先查一票否决，再按五项权重打分。

草稿：
【粘贴对话 A 的标题、封面说明和正文】

要求：
- 打分人和出稿人不能是同一个。
- 数字或事实没有出处、或编造实测：一票否决，0 分。
- 标题若是关键词堆砌、封面若是满屏字或没有真实画面主体：在“钩子 / 视觉”里扣分并写明改法。
- 满分 10，低于 8 分打回，并列出必须改的 3 处。
- 只给打分表和修改建议，不要改写成另一篇新稿，不要发帖。
```

### 2. 一篇 X 长文拆成 3 种平台稿

用到：`platform-playbooks` + `moneyprinterturbo`（X 线程同时遵守 `x-original-content-ops` 的不代发要求）

先按平台说明书改结构，再把口播稿交给 MoneyPrinterTurbo。公众号、X 线程、口播稿都只出草稿。短视频成片需要本机环境和 API Key，缺 Key 时先停在口播稿。

```text
请把下面这篇 X 长文改成 3 份草稿。先读 platform-playbooks，分别打开 references/x.md 和 references/wechat-mp.md。不要自动发到任何平台。

原文：
【粘贴 X Article 全文，或给出文件路径】

请交付：
1. X 线程草稿：第 1 条给结论，中间几条写步骤或证据，最后一条提问。遵守 x-original-content-ops 的原创和“不代发”要求。
2. 微信公众号草稿：按公众号长文骨架重写，不要原样粘贴 X 原文。不做加密货币内容，不做“AI 办公”教程。标题和第一屏要能对上。
3. 短视频口播稿：适合 9:16，口语，一段一个意思，标出停顿。不要编造原文没有的实测数字。

如果我明确说“生成视频”，再启用 moneyprinterturbo，用上面的口播稿当脚本生成竖屏视频。缺 API Key 时只列出缺什么，不要假装已经出片。

三份文字稿都标注“草稿，待本人发布”。
```

### 3. 去掉封面和信息图里的廉价 AI 塑料感

用到：`flat-ui-design-system`（标题和封面大字可同时对照 `viral-title-hooks`）

```text
请用 flat-ui-design-system 处理这篇文章的封面和信息图，目标是去掉廉价 AI 塑料感。

文章标题 / 主题：【填写】
现有封面或信息图（如有）：【描述或贴图】
需要的图：封面 1 张 + 信息图【N】张

硬性要求：
- 先读 skills/flat-ui-design-system/SKILL.md，按模块选 diagram / chart / mockup，遵守扁平、无渐变、无噪点、复杂度上限、暗亮双模式。
- X Article 封面要有真实画面主体：人、动物、代码屏幕或编辑现场。不要做成满屏字，不要用空洞的发光大脑、塑料机器人、无主体的抽象渐变。
- 封面大字最多一行短钩子，标题保持短、口语，不要关键词堆砌。需要改标题时再读 viral-title-hooks。
- 信息图里只放必要标签，解释写在正文。数字必须来自我提供的事实；没有就标“待实测”。
- 交付：每张图的构图说明、可用的 HTML/SVG 或出图提示词、自检清单勾选结果。不要自动发到任何平台。
```

## 使用时记住这几条

- 数字、星数、实测结果必须能核对；核不了就写「待实测 / 待复现」。
- X 流程只出草稿。账号主人自己点发送。
- 打分方不能是出稿方。低于 8 分打回。
- 平台规则会变。`platform-playbooks` 和 `x-original-content-ops` 里的门槛、权重，发前请点开原文复核。

## 推荐开源项目（未收录文件，请到原仓库安装）

| 项目 | 简介 | 许可证 |
|---|---|---|
| [ZJU-REAL/Easel](https://github.com/ZJU-REAL/Easel) | 开源社媒运营 AI Agent：发现热点、创作内容、一键发布到小红书/抖音/知乎/B站等（完整应用，内置技能依赖其运行环境） | Apache-2.0 |
| [larksuite/cli](https://github.com/larksuite/cli) | 飞书/Lark 官方 CLI，200+ 命令，自带 20+ 个 AI Agent Skills（体积较大，建议按原仓库说明安装） | MIT |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Nous Research 开源的个人 AI Agent | MIT |
| [openclawby/openclawby-skills](https://github.com/openclawby/openclawby-skills) | Clawby 官方 Agent Skill：行情、链上、社交数据与交易执行（需 Clawby API Key，涉及真实交易，谨慎使用） | MIT |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 用 HTML 写视频并渲染成 MP4，专为 Agent 设计，自带官方 Skill（skills/hyperframes 约 1.1MB，建议按原仓库安装） | Apache-2.0 |
| [browser-use/video-use](https://github.com/browser-use/video-use) | 让 Coding Agent 帮你剪视频：转录、剪辑方案、字幕、FFmpeg 渲染 | MIT |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 面向设计师/开发者的 Agent Skills 合集（含 browser-video-recording 网页操作演示录制） | MIT |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | 安卓端侧 AI Agent，后台虚拟屏操作 App，支持 MCP（完整 App） | Apache-2.0 |
| [jackwener/DSH-Android](https://github.com/jackwener/DSH-Android) | 免 Root 免 Termux，一个 APK 在安卓上跑 DeepSeek Harness（社区项目，完整 App） | Apache-2.0 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | DeepSeek Harness 安卓客户端：手机本机运行或遥控电脑（社区项目，完整 App） | AGPL-3.0 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 实时全球情报仪表板：AI 新闻聚合、地缘与基础设施监测（完整应用） | AGPL-3.0 |

## 关注作者

- Andy Zhang（Andy）
- X：[@andyzhang123199](https://x.com/andyzhang123199)

## 许可

原创技能与仓库文档采用 MIT，见 [LICENSE](LICENSE)。第三方目录沿用原项目许可证，见各目录内的 LICENSE 文件。
