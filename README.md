# dong-skills

日常在 **Claude Code、OpenAI Codex、Antigravity** 中高频使用的科研情报追踪与数据竞赛实战 Skills 合集。

设计初衷很简单：无论是每天早起扫全网技术动态、啃最新论文，还是开打一场新的数据科学比赛，直接写两句 Prompt 让大模型裸跑，十有八九会吐出一堆正确的套话，甚至编造根本不存在的链接或数字。

这里把平时验证顺手的 3 套工作流——**一手信源并发去重、论文核心实验数字提取、跨往届比赛先例检索与开源代码体检**——封装成了带确定性 Python 脚本与校验规则的独立 Skill 目录，按需挑着装即可。

---

## 包含的 Skills

### 1. [`ai-daily`](./ai-daily/) · 每日全网 AI 情报去重账本
每天早起扫全网动态用的。脚本直接并发抓取 X 上的建设者推文、播客、GitHub Trending、Hacker News、HF/arXiv 和 9 家中文 AI 媒体，通过并查集把撞车的同一件事合并去重，最后只吐出两个干净文件：一个能筛选搜索、能顺手导出分享卡片的**单文件交互式 HTML 日报**，再加一份**直接复制就能发群的纯文本早报**（线上自动更新实例：[adong-ai-daily](https://adongwanai.github.io/adong-ai-daily/)）。不用配任何 API Key，Python 标准库就能跑。

### 2. [`daily-paper`](./daily-paper/) · Hugging Face 每日论文精读与检索站
专门用来啃 Hugging Face 每日论文。把每篇到底解决什么问题、怎么做的、关键实验数字多少抠出来存成干净的 `daily/YYYY-MM-DD.md` 归档，同时增量编译一个带全文搜索和 RSS 订阅的静态网页（线上运行实例：[hf-daily-papers](https://adongwanai.github.io/hf-daily-papers/)）。

### 3. [`kaggle-prior-art`](./kaggle-prior-art/) · 打比赛前先看别人怎么做过
面向 Kaggle、DrivenData、天池等数据科学比赛的**跨赛先例研究与方案排雷**工具（详细文档见 [kaggle-prior-art/README.md](./kaggle-prior-art/README.md)）：
- **零配置即开即用**：纯 Python 标准库，免配 Kaggle Token 即可检索 700+ 场往届比赛的金牌方案帖、GitHub 代码与 Notebook（同时支持叠加官方 Meta Kaggle 本地数据计算历史公私榜洗牌风险）；
- **正交拆解与反套话硬约束**：遇到新颖跨界赛题自动拆成「同模态借特征架构 + 同指标借 Loss 与后处理」双路拼图；共识标明采用率，差异化 Trick 按收益/实现开销（ROI）排序；
- **GitHub 竞赛代码体检**：自动过滤 `404` 幻觉仓库、揪出只写了 `"Code coming soon"` 的空壳占坑仓库（`PLACEHOLDER_NO_CODE`），核查依赖环境与开源协议冲突；
- **克制边界**：不在看真实数据分布和本地 CV 前拍脑袋写完整训练方案，结尾交付可直接衔接本地 EDA 与 [`NVIDIA/nvidia-kaggle`](https://github.com/NVIDIA/nvidia-kaggle) 的开局前 48 小时验证单。

---

## 怎么安装

### 方式一：用 `skills` CLI 按需安装（推荐）

```bash
# 按需挑着装
npx skills add para-rsi/dong-skills --skill ai-daily -g
npx skills add para-rsi/dong-skills --skill daily-paper -g
npx skills add para-rsi/dong-skills --skill kaggle-prior-art -g

# 查看仓库全部可安装模块
npx skills add para-rsi/dong-skills --list
```

### 方式二：Clone 到本地软链（方便随时 `git pull` 同步更新）

```bash
git clone https://github.com/para-rsi/dong-skills.git
cd dong-skills

# Claude Code（按需选择模块）
ln -sfn "$(pwd)/ai-daily" ~/.claude/skills/ai-daily
ln -sfn "$(pwd)/daily-paper" ~/.claude/skills/daily-paper
ln -sfn "$(pwd)/kaggle-prior-art" ~/.claude/skills/kaggle-prior-art

# OpenAI Codex
ln -sfn "$(pwd)/ai-daily" ~/.codex/skills/ai-daily
ln -sfn "$(pwd)/daily-paper" ~/.codex/skills/daily-paper
ln -sfn "$(pwd)/kaggle-prior-art" ~/.codex/skills/kaggle-prior-art

# Antigravity / Gemini CLI
ln -sfn "$(pwd)/ai-daily" ~/.gemini/config/skills/ai-daily
ln -sfn "$(pwd)/daily-paper" ~/.gemini/config/skills/daily-paper
ln -sfn "$(pwd)/kaggle-prior-art" ~/.gemini/config/skills/kaggle-prior-art
```

装好后无需记复杂命令参数，直接在聊天框里跟 Agent 说自然语言即可：
- `跑一份今天的 AI 日报`
- `把今天的 HF 每日论文抓下来整理入库`
- `帮我摸一下这个比赛的底：https://www.kaggle.com/competitions/...`
- `QWK 指标除了硬分类还有哪些后处理？往届同类比赛怎么防公私榜洗牌？`

---

## 实际运行效果预览

### 1. `ai-daily`（多源去重情报账本 + 离线高清卡片导出）

线上每日更新实例：[https://adongwanai.github.io/adong-ai-daily/](https://adongwanai.github.io/adong-ai-daily/)

| 单文件交互式 HTML 日报 | 页面内置导出的高清分享卡片 |
| :---: | :---: |
| ![交互式 AI 日报账本](./showcase/ai-daily/interactive-ledger.png) | ![高清分享卡片](./showcase/ai-daily/social-cards.png) |

---

### 2. `daily-paper`（HF 每日论文账本与跨月全文检索站）

线上每日更新实例：[https://adongwanai.github.io/hf-daily-papers/](https://adongwanai.github.io/hf-daily-papers/)

| 每日论文账本页 | 月度热力日历与跨月检索 |
| :---: | :---: |
| ![HF Papers 每日账本视图](./showcase/daily-paper/daily-ledger.png) | ![HF Papers 月度归档与检索](./showcase/daily-paper/archive-calendar.png) |

---

### 3. `kaggle-prior-art`（竞赛先例作战地图与代码体检）

完整报告样例见：[kaggle-prior-art/examples/automated-essay-scoring-2.md](./kaggle-prior-art/examples/automated-essay-scoring-2.md)

独立脚本同样支持直接在终端零依赖调用：

```bash
# 免配置秒查往届相似比赛与金牌方案帖
python3 kaggle-prior-art/scripts/meta_kaggle_search.py \
    --keywords essay scoring --metric qwk --since-year 2021 --solutions

# 批量核验候选方案 GitHub 仓库真实性、许可证与训练/推理完整性
python3 kaggle-prior-art/scripts/github_check.py \
    nimashahbazi/optiver-trading-close \
    kentaroy47/Kaggle-PANDA-1st-place-solution
```

---

## License

原创代码与文档采用 [MIT License](./LICENSE) 开源分发。
