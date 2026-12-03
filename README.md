# jisai-writing-engine

> 可训练的中文写作风格引擎：不止“去 AI 味”，把你的写作观、三层样本、定量扫描与对比学习装进 Skill，让 AI 写完整长文也稳稳像你自己。

[![Last commit](https://img.shields.io/github/last-commit/giszzt/jisai-writing-engine?style=flat-square)](https://github.com/giszzt/jisai-writing-engine/commits/main)
[![License](https://img.shields.io/github/license/giszzt/jisai-writing-engine?style=flat-square)](LICENSE)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square)

![jisai-writing-engine：把你的写法装进写作引擎](docs/assets/hero.png)

```bash
npx skills add giszzt/jisai-writing-engine --skill jisai-writing-engine
```

装好即用，支持 Claude Code、Codex、Antigravity、Cursor 等兼容 Agent Skills 的工具；导入你的代表作后自动切换为个人统计基线，换大模型也能无缝继承。

---

## 能力范围

| 维度 | 说明 |
| --- | --- |
| **内置文体卡（开箱即用）** | [`paper`](genres/paper.md) 学术论文（固定章节骨架示范）、[`proposal`](genres/proposal.md) 课题研究（申报书、任务书、开题/中期/结题与委托技术报告，可变功能单元示范） |
| **通用模式（零配置直出）** | `general` 覆盖工作方案、测评大纲、技术规范、操作手册、审查规程、评审答复、调研报告；按写作观推演，自动保护固定字段体例、规格括号与外部锁定专名 |
| **自定义扩建新文体** | 准备 **≥ 3 篇**个人原文，按 [`maintenance/guide.md`](maintenance/guide.md) 扩建公众号、技术专栏、商业方案、产品评测等任意文体 |
| **三种任务起点** | **写新稿**（提纲门控 → 分段写作 → 扫描交付）、**改已有稿**（保骨架去 AI 味与修衔接）、**换文体**（跨读者与体裁改写） |

> 适合高频写 2000 字以上中长文、或在多种文体间切换的人；几百字的日常通知或周报直接改两句更快，没必要上这套流程。

---

## 比普通“去 AI 味”提示词多做的事

| 能力 | 普通去 AI 味 Prompt | jisai-writing-engine |
| --- | :---: | :---: |
| 清理机器套话与翻译腔 | ✓ | ✓ |
| 动笔前先定读者四问，并用 `check_outline.py` 拦住空泛/口号标题 | | ✓ |
| 初稿不塞禁词表，按章节就近加载三层样本（段落 / 整节连读 / 改稿对照） | | ✓ |
| 完稿由 Python 脚本定量查句长、语域密度、段间接缝与逗号粘连 | | ✓ |
| 导入个人历史文章后，自动从默认基线切换为本人语料现算基线 | | ✓ |
| 发回定稿跑「对比学习」，沉淀好改法并淘汰过拟合规则 | | ✓ |

---

## 你可以直接这样说

- 「用 `jisai-writing-engine` 把这些素材理成一份论文/方案提纲，先确认结构再动笔。」
- 「按 `jisai-writing-engine` 润色这段报告，去掉 AI 腔和空话，考核指标与专名原样保留。」
- 「润色这份测评大纲，保留原有字段标签、单位和阈值，只清冗余并理顺逻辑。」
- 「把这篇技术论文的核心内容改写成面向评审的汇报材料，去掉论文腔。」
- 「这是我改完的定稿，和初稿做一次对比学习，把有复用价值的改法沉淀下来。」

---

## 工作流

<p align="center">
  <img src="docs/assets/workflow.gif" width="760" alt="jisai-writing-engine 工作流">
</p>

1. **Stage 1 规划与提纲门控**：按 [`writing-principles.md`](writing-principles.md) 明确读者四问与锁定口径，列出标题树与选样表，通过 `scripts/check_outline.py` 后交用户确认（预计 2000 字以上自动建工作区与 `contract.md`）。
2. **Stage 2 逐单元按需写作**：写到哪一节才读该单元样本与整节连读窗口，初稿阶段不灌入禁忌清单，写完就近核对篇幅与改稿对照。
3. **Stage 3 定量扫描与语义自查**：运行 `scripts/scan.py` 和 `scripts/seams.py` 定点修掉超标项（命中才吐 `[AI]/[改]` 范例），再对照 [`anti-patterns.md`](anti-patterns.md) 人工复核 7 条语义底线并附前后数据对比交稿。
4. **对比学习进化**：发回你亲手修改的定稿，`scripts/observe.py` 计算修改率并归因差异，有复用价值的进入 `revisions.md`，满 3 篇独立样本证据才升级规则，规则伤人则放宽或删除。

---

## 把它驯化成你自己的声音

1. **理一版写作观**：挑 3–5 篇代表作给 Agent，对照 [`writing-principles.md`](writing-principles.md) 提炼你的读者定位与表达偏好。
2. **校准禁忌与样本**：核对 [`anti-patterns.md`](anti-patterns.md) 删掉会误伤你日常表达的条目，按 [`samples/paper/README.md`](samples/paper/README.md) / [`samples/proposal/README.md`](samples/proposal/README.md) 替换成你自己的三层样本。
3. **导入历史文章**：运行导入脚本，扫描基线自动切换为你本人的语料分布；需要新文体时按 [`maintenance/guide.md`](maintenance/guide.md) 扩建。
4. **实战对比学习**：每次改完定稿发回说「对比学习」，磨合三五篇后风格明显收敛。

---

## 前置条件、验证与常用命令

- [ ] Node.js 与 npx 可用：`node --version && npx --version`
- [ ] Agent 支持 Agent Skills 且可执行 Python 3.10+：`python --version`（核心脚本零第三方依赖）
- [ ] 可选校验：进入 Skill 目录运行 `python scripts/verify_skill.py`，输出 `ALL CHECKS PASSED!` 即就绪

```bash
# 导入个人文章（支持 paper / proposal 或任意自定义文体代码）
python scripts/import_corpus.py --genre paper --source <文章目录>
python scripts/paper_corpus.py build --source <论文PDF目录>
python scripts/proposal_corpus.py build --source <课题Word或PDF目录>

# 提纲门控与终稿扫描
python scripts/check_outline.py <提纲.md> --genre paper
python scripts/scan.py <稿件.md> --genre paper
python scripts/seams.py <稿件.md> --genre paper
```

---

## 目录结构

```text
jisai-writing-engine/
├── SKILL.md                  # 技能入口、文体路由与三阶段门控清单
├── writing-principles.md     # 跨文体写作宪法
├── anti-patterns.md          # Stage 3 语义底线与机检索引
├── genres/                   # 文体增量卡（paper / proposal，可扩展）
├── samples/                  # 三层样本规范与示范模板
├── scripts/                  # 提纲门控、定量扫描、接缝分析、语料导入与对比学习脚本
└── maintenance/              # 语料区、标题库、改稿日志与定制指南（写作时不加载）
```

---

## 配置与数据说明

| 环境变量 | 必需 | 说明 |
| --- | :---: | --- |
| `WRITING_ENGINE_DATA_DIR` | 否 | 自定义对比学习日志根目录（默认 `~/.jisai-writing-engine-data/logs/`） |
| `SKILL_LOG_DIR` | 否 | 备选日志目录覆盖变量 |

个人语料（`maintenance/corpus/`）和个人目录（`maintenance/headings/`）均在 `.gitignore` 中；所有脚本在本地执行，提交给 Agent 的文本按所用模型服务商策略处理。

---

## Troubleshooting

| 问题 | 原因 | 处理方式 |
| --- | --- | --- |
| Agent 找不到技能 | 安装范围与当前 Agent 不一致或未开新会话 | 运行 `npx skills add giszzt/jisai-writing-engine --list` 检查名称，安装后重开会话 |
| 导入文章后仍用默认基线 | 导入与扫描不在同一副本，或 `--genre` 不一致 | 确认在生效的 Skill 目录执行且文体代码一致 |
| PDF / Word 提取不到正文 | 缺少可选解析库或文件为扫描件 | 按需安装 `pypdf`（论文 PDF）、`pymupdf`（课题 PDF）、`python-docx`（DOCX）；旧版 `.doc` 需 Windows + Word + `pywin32`；扫描件先做 OCR |
| 重复导入覆盖旧语料 | 默认全量重建对应文体语料 | 保留已有文件请加 `--keep-existing` 参数 |

<!-- jisai-profile:start -->
## 关于极思狂想

- 微信公众号：极思狂想（ID `Jisairo`）
- [GitHub](https://github.com/giszzt)

<!-- jisai-profile:end -->

## License

[MIT](LICENSE)。安装工具基于 [Vercel Skills CLI](https://github.com/vercel-labs/skills)。
