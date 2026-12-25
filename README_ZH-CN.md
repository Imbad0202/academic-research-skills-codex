# ARS-Codex

[![Version](https://img.shields.io/badge/version-v3.24.7-blue)](VERSION)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey)](https://creativecommons.org/licenses/by-nc/4.0/)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20784820-blue)](https://doi.org/10.5281/zenodo.20784820)
[![Sponsor](https://img.shields.io/badge/sponsor-Buy%20Me%20a%20Coffee-orange?logo=buy-me-a-coffee)](https://buymeacoffee.com/crucify020v)

ARS-Codex 是
[Academic Research Skills（ARS）Claude Code 版](https://github.com/Imbad0202/academic-research-skills)
的 Codex 原生 sibling。它是独立的 Codex 发行版，拥有自己的 plugin 标识、
打包和 runtime adapter；发行版本号从 `3.22.0` 起与内嵌 ARS 同步。

本仓库将 ARS workflow 内容作为单个 Codex skill 进行内嵌分发：

```text
skills/academic-research-suite/
  SKILL.md
  manifest.json
  agents/openai.yaml
  codex/
    full-runtime-manifest.json
    agents/
    hooks/
    scripts/
  ars/
    deep-research/
    academic-paper/
    academic-paper-reviewer/
    academic-pipeline/
    sr-screener/
    experiment-agent/
    commands/
    hooks/
    docs/
    tests/
    shared/
```

原始的 Claude Code ARS checkout 不会被修改。上游内容从已核对的上游发布 commit 中复制，并通过 `skills/academic-research-suite/SKILL.md` 中的 Codex router 进行适配。

## 与 Claude Code ARS 的关系

本仓库是 ARS-Codex。如需原始 Claude Code ARS 发行版，请使用
[Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)。

当你需要原生 Claude Code skill 布局、Claude 特有的 agent team 行为或原始 ARS 开发历史时，请使用 Claude Code repo。
当你需要 Codex 原生的单套件 skill 时，请使用本 repo。

## 版本管理

本 ARS-Codex 打包版本为 `3.24.7`。repo 根目录的 `VERSION` 文件、`skills/academic-research-suite/SKILL.md` 中的元数据版本，以及 `skills/academic-research-suite/manifest.json` 中的 `adapter_version` 均记录完整包版本号。自 `3.22.0` 起，基础版本号跟随上游，Codex 专属修订版加上 `+codex.N`。原有 `0.1.x` 记录保留原版本号。上游版本、tag 和完整 commit 记录在 `manifest.source_repositories[]` 中。

打包层面的变更汇总在 [`CHANGELOG.md`](CHANGELOG.md) 中。

当前内嵌的 ARS 源码对齐 **v3.24.7**：
`Imbad0202/academic-research-skills@8fe2f06ed7059b66aa07f40e0ecbfdfb4189dfbb`。

**使用 Python 脚本的用户请自行升级 PyYAML。** 请在运行 ARS-Codex 的环境中，
使用 Python 3.10 或更高版本运行 `python3 -m pip install --upgrade "PyYAML>=6.0.5"`。
更新 ARS-Codex 不会同时更新 PyYAML，程序也不会检查已安装的版本。
此次升级修复了特制 YAML 输入导致 CPU 占用过高的问题（CVE-2026-142207）。

在 Codex 对话中明确要求修改自己稿件的一部分时，路由规则会指定修订模式。
可选的 Python 规划器沿用原有规则。用规划器局部改稿时，
请在 `ars-revision` 后加一个半角空格，再写修改要求。

```text
ars-revision 请帮我改写我的论文方法段落。
```

引用核查按引文体例匹配文献，
分别列出已确认的归属错误和格式错误。Zotero 支持 Better BibTeX JSON，
Obsidian 将前置数据格式错误的笔记列入退回清单，筛选工具也能读取 Covidence CSV 的年份。
重新导入后，部分引用键可能改变，请核对已有稿件。

上游 #1250 仅在 Claude Code 上将同一个 IEEE 案例运行了三次。
本次尚未在实际 Codex 对话中验证改稿路由和引用核查，也未实测书目服务连接或原生 Windows 运行环境。
本包保留单一入口、六个工作流程和 `zh-tw-en` 语言对。Claude hooks 仍未启用。

## 模型与执行方式

本 checkout 的 [project 配置](.codex/config.toml) 为新开且信任此项目的
Codex session 选择 `gpt-6.3-astra` 和 `xhigh` reasoning。安装 skill 不会复制
此配置，也无法切换已经运行的 session。Planner 对例行任务建议 `medium`、
复杂任务建议 `xhigh`；这是初始策略，尚非实测最佳配置。`ultra` 仅供 Codex
中明确选择的高难度工作使用，contained citation transport 会拒绝此配置。

默认采用原生自适应执行：适合并行的独立工作可交给范围明确的子 agent，
主 agent 同时继续其他工作。固定 full-runtime topology 和 hooks 仍须选用。
参见[模型执行策略](skills/academic-research-suite/codex/model-runtime-policy.md)
及[系统卡对齐审计](skills/academic-research-suite/codex/audits/2026-09-06-model-alignment.md)。

## 安装 ARS-Codex Plugin

通过 Codex CLI 添加 GitHub marketplace 并安装 ARS-Codex：

```bash
codex plugin marketplace add Imbad0202/academic-research-skills-codex --ref main
codex plugin add ars-codex@ars-codex
```

以后更新 plugin：

```bash
codex plugin marketplace upgrade ars-codex
codex plugin add ars-codex@ars-codex
```

**Windows 更新故障处理：** 如果更新失败后持续生成 `marketplace-upgrade-*`
目录，或系统磁盘空间被占满，请停止重试并打开
[本地 marketplace 恢复指南（英文）](docs/windows-marketplace-recovery.md)。
磁盘已满时，先按指南步骤 1 关闭 Codex 并安全释放空间。Codex CLI 0.164.0 已包含
清理残留暂存目录的上游修复，接着确认 Codex Desktop 内置的 CLI 版本，较旧则先更新。
如果在 0.164.0 及以上版本残留目录仍持续累积，再按指南保留可用副本、仅将 ARS 来源切换为
本地目录、验证安装。切换后请按该指南手动更新，
不使用 `marketplace upgrade`。仅禁用 plugin 并不足够：Codex 仍可能刷新已配置但禁用的
plugin 文件。此指南是
[#43](https://github.com/Imbad0202/academic-research-skills-codex/issues/43)
的临时替代方案；该 issue 报告的 Windows `os error 5` 尚未在 0.164.0 上重新测试。

在 Codex Desktop 中，也可以从 **Plugins** 添加此 repo，然后安装
**ARS-Codex**：

```text
Marketplace source: https://github.com/Imbad0202/academic-research-skills-codex.git
Branch/ref: main
Plugin: ars-codex
```

Plugin 根目录为 `plugins/ars-codex/`。其中的 `skills/` 是
`academic-research-suite` 的实体副本而不是符号链接，确保 Windows 上的
Codex Desktop plugin 缓存也能正确注册 bundled skill。

安装后请打开新的 Codex 对话，然后调用 `$ars-codex:academic-research-suite`，或直接描述符合
内置 workflow 的学术研究任务。

## 直接安装或更新 Skill

除了 plugin 以外，也可以从此 repo 路径直接安装 skill。使用 `--method git`
以确保公开访问和带凭据的 GitHub 访问均可正常工作：

```bash
python3 "$HOME/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo Imbad0202/academic-research-skills-codex \
  --ref main \
  --path skills/academic-research-suite \
  --method git
```

在 macOS 和许多 Linux 系统上，Python 3 暴露为 `python3` 而不是 `python`。
如果你的系统只有 `python` 命令且它是 Python 3，请用 `python` 替换上述命令中的
`python3`。

更新已有安装：

```bash
rm -rf "$HOME/.codex/skills/academic-research-suite"
python3 "$HOME/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo Imbad0202/academic-research-skills-codex \
  --ref main \
  --path skills/academic-research-suite \
  --method git
```

安装后请打开一个新的 Codex 对话。已有的 Codex 会话可能保留旧的 skill 缓存；你不需要关闭无关的 Claude 或 Codex 会话。

使用 `/skills` 验证：你应该看到一个 ARS-Codex 条目，即 `academic-research-suite` 或 `ARS-Codex`。你**不应该**看到来自此包的独立的 `academic-paper`、`academic-pipeline`、`deep-research` 或 `academic-paper-reviewer` skill。如果看到了，请使用上述更新命令重新安装并打开新的 Codex 对话。

## Codex 文档

- [Codex 配置说明](skills/academic-research-suite/ars/docs/SETUP.md) 涵盖安装、`ars-*` 别名、可选工具、Material Passport 适配器，以及不支持的 Claude plugin 功能。
- [Codex 架构说明](skills/academic-research-suite/ars/docs/ARCHITECTURE.md) 解释了 ARS pipeline 的逻辑结构及 Codex 运行时覆盖层。
- [可选 full-runtime adapter](CODEX_FULL_RUNTIME_ADAPTER.md) 记录了默认关闭的 planner、Codex agent-team 模板和 hook pack。

## 使用方法

plugin 安装请用 `$ars-codex:academic-research-suite`，直接安装 skill 请用
`$academic-research-suite`（单数形式）显式调用此套件。以下示例使用 plugin 的名称。
名称后面要空一格；接冒号的话 Codex 会认不出来。调用后描述研究任务并提供任何源文件、笔记、草稿文本、审稿人意见或输出约束。

```text
Use $ars-codex:academic-research-suite to help me plan a systematic literature review on
AI adoption in higher education quality assurance.
```

Codex adapter 会将请求路由到以下六个 ARS workflow 之一：

| Workflow | 适用场景 | 示例提示词 |
|---|---|---|
| `deep-research` | 研究问题精炼、文献综述、系统综述、元分析、事实核查 | `Use $ars-codex:academic-research-suite to build a systematic review protocol for AI in higher education QA.` |
| `academic-paper` | 论文大纲、起草、摘要、修订、引用格式化、AI 使用声明 | `Use $ars-codex:academic-research-suite to turn these notes into an IMRaD paper outline and drafting plan.` |
| `academic-paper-reviewer` | 稿件审阅、模拟同行评审、编辑决策、复审 | `Use $ars-codex:academic-research-suite to review this manuscript and produce a journal-style decision letter.` |
| `academic-pipeline` | 端到端的研究到论文 workflow，含完整性检查、审阅、修订和最终检查 | `Use $ars-codex:academic-research-suite to run an end-to-end research-to-paper pipeline from topic to revised manuscript.` |
| `sr-screener` | 明确要求的 eligibility 规则、标题／摘要或全文筛选、争议裁决、审计与报告 | `Use $ars-codex:academic-research-suite sr-screener ta-screen these records against my confirmed protocol.` |
| `experiment-agent` | 代码实验规划、人类研究协议、统计解读、可重复性验证 | `Use $ars-codex:academic-research-suite to plan a code experiment and define reproducibility checks.` |

`sr-screener` 提供八种模式：`protocol`、`quick`、`pilot`、`ta-screen`、
`ft-screen`、`adjudicate`、`audit`、`report`。只有明确要求才启动筛选，
`deep-research` 的 `systematic-review` 不会自动转交。研究团队须确认纳入／排除
规则并核实 AI 决定；完整标题／摘要筛选前，pilot 必须与团队标签比对，
且不得漏掉团队选择进入下一阶段的记录，除非用户留下 override 记录。
两位 reviewer 共同排除的记录须以可重复抽样送资深 reviewer 做 QC
（至少 20 条、默认 100 条；不足时全部复查），完成前的数量均为暂定。
缺失或格式错误的决定维持 pending；脚本有合成测试，筛选准确率尚未实测。

### Claude 风格别名

Claude Code v3.7 安装了 `/ars-*` 斜杠命令。Codex 没有相同的 plugin 命令注册机制，因此本包在单个 `$ars-codex:academic-research-suite` skill 内部模拟了这些命令的意图。可使用以下任一形式：

```text
Use $ars-codex:academic-research-suite ars-plan my paper on AI governance in universities.
```

或者，当你的 Codex 客户端将斜杠前缀文本作为普通用户消息传递时：

```text
/ars-plan my paper on AI governance in universities.
```

如果斜杠输入被客户端拦截，请使用纯别名形式：

```text
ars-plan my paper on AI governance in universities.
```

| Claude 命令 | Codex 别名 | 路由到的 workflow |
|---|---|---|
| `/ars-plan` | `ars-plan` | `academic-paper` `plan` 模式 |
| `/ars-outline` | `ars-outline` | `academic-paper` `outline-only` 模式 |
| `/ars-abstract` | `ars-abstract` | `academic-paper` `abstract-only` 模式 |
| `/ars-lit-review` | `ars-lit-review` | `academic-paper` `lit-review` 模式 |
| `/ars-citation-check` | `ars-citation-check` | `academic-paper` `citation-check` 模式 |
| `/ars-disclosure` | `ars-disclosure` | `academic-paper` `disclosure` 模式 |
| `/ars-format-convert` | `ars-format-convert` | `academic-paper` `format-convert` 模式 |
| `/ars-revision-coach` | `ars-revision-coach` | `academic-paper` `revision-coach` 模式 |
| `/ars-revision` | `ars-revision` | `academic-paper` `revision` 模式 |
| `/ars-reviewer` | `ars-reviewer` | `academic-paper-reviewer` 完整模式 |
| `/ars-mark-read` | `ars-mark-read` | 为活动 Material Passport 中的引用键记录人工阅读信号 |
| `/ars-unmark-read` | `ars-unmark-read` | 撤销先前的人工阅读信号 |
| `/ars-cache-invalidate` | `ars-cache-invalidate` | 使某个引用键的缓存验证条目失效 |
| `/ars-full` | `ars-full` | `academic-pipeline` 完整 workflow |

### 使用模式

为获得最佳效果，请在开始时说明 workflow 目标和当前材料的准备状态：

```text
Use $ars-codex:academic-research-suite.

Goal: write a journal article.
Current materials: I have a literature matrix and rough findings, but no outline.
Output needed now: paper architecture and missing-evidence checklist.
Constraints: English, APA 7, higher education policy audience.
```

如果你只有一个论文主题或大致研究方向，尚未形成明确的研究问题，Codex router 应首先启动 ARS Socratic 范围界定：

```text
Use $ars-codex:academic-research-suite.

I want to write a paper on AI adoption in higher education quality assurance.
I do not yet have a clear research question.
Please use SCR / Socratic dialogue to help me narrow the question first; do not write an outline yet.
```

预期路由：首先进入 `deep-research` `socratic` 模式。ARS 应提出聚焦问题，在研究问题收敛之前不应生成大纲或草稿。

对于审阅任务，请提供稿件或稿件路径，以及你想要的审阅模式：

```text
Use $ars-codex:academic-research-suite to review this paper.
Mode: full review.
Focus: methodology, contribution, citation integrity, and likely desk-reject risks.
Output: reviewer reports plus editorial decision letter.
```

对于分阶段 pipeline，请要求设置检查点，而不是让 Codex 静默运行整个过程：

```text
Use $ars-codex:academic-research-suite to start an academic-pipeline run.
Begin with Stage 0 intake and stop after producing the pipeline dashboard.
```

### 冒烟测试

在新的 Codex 对话中：

```text
/skills
```

预期结果：仅一个 ARS 条目。

然后测试 Socratic 路由：

```text
Use $ars-codex:academic-research-suite.
I want to write a paper on AI adoption in higher education quality assurance.
I do not yet have a clear research question.
```

预期结果：路由到 `deep-research` `socratic` 模式并提问聚焦问题。

CLI 冒烟测试：

```bash
codex exec --ephemeral --sandbox read-only \
  -C /path/to/academic-research-skills-codex \
  'Use $ars-codex:academic-research-suite. Router smoke test only. User request to classify: I want to write a paper on AI adoption in higher education quality assurance, but I do not yet have a clear research question. According to the academic-research-suite router, classify the workflow and mode.'
```

维护者质量闸门：

```bash
python3 skills/academic-research-suite/codex/scripts/ars_codex_quality_gates.py all --json
```

预期：每个报告的闸门均为 `"ok": true`。

### 非阻塞的 Codex 警告

以下 Codex 消息并不意味着 ARS 安装失败：

- `[features].codex_hooks is deprecated` — 请在方便时更新你的 Codex 配置；ARS-Codex 在正常使用中不需要 hook。
- `hooks need review before they can run` — 如果你需要使用这些 hook，请单独审查。ARS-Codex 将内嵌的 Claude hook 视为可追溯性元数据，不要求其运行。

### Codex Adapter 行为

ARS 最初是为 Claude Code 编写的。在本 Codex 打包版本中：

- 内嵌的 `agents/*.md` 文件用作角色和阶段提示词。
- Codex 专属的 `codex/` 目录包含一个可选的 full-runtime adapter profile。它的固定 topology 和 hook pack 须主动启用；通常使用原生自适应执行。
- 内嵌的 `commands/ars-*.md` 文件仅作为提示词模板。Codex 不会将它们注册为斜杠命令。
- 内嵌的 `hooks/hooks.json` 文件仅为上游可追溯性而保留。Codex 不会从此包安装 Claude Code hook。
- Codex 可在当前任务和权限范围内，通过原生子 agent 委派独立工作；主 agent 同时继续其他有用工作。
- Web/源码验证使用 Codex 浏览功能，在涉及当前或外部事实时必须引用来源。
- 跨模型验证默认禁用。在本 Codex 打包版本中明确请求时，请按 `ars/shared/cross_model_verification.md` 配置 provider，先说明 provider、model 和将发送的内容类别，并在任何外部上传前取得用户明确同意。外部审阅者通过已配置的 provider API 调用，不会用当前 Codex model 模拟。
- `ARS_MODEL_TIERING` 默认未设置。Codex adapter 保留上游的 judgment/execution 分类，但仅在 runtime 支持显式按次 dispatch 模型覆盖时应用 `economy` 或 `quality-boost`；否则报告 no-op 并保持当前模型。
- 受保护的一级 agent `tools:` allowlist 仍是最小权限角色边界。被派发的 checkpoint owner 不会获得 Bash 或网络传输能力；任何经明确同意的跨模型调用都由派发的 Codex 上下文拥有。
- `[CROSS-MODEL-HANDOFF v1]` 块是传输请求，不是交付物。dispatcher 会验证它、只发送其 payload、按机械式结果路由处理，并把判断工作交还给原始 owner。
- 在审阅者 `full` 模式下，显式配置且经同意的跨模型运行会替换现有 Reviewer 2 席位，绝不会增加第六位审阅者。复审应用独立的 Priority-1 judge 通道并记录 provenance（来源信息）。单一族执行和 provider fallback 会被披露。
- `ARS_CACHE_STALE_ADVISORY_DAYS` 控制仅作建议的缓存过期阈值，`ARS_CACHE_REVALIDATE=1` 则选择启用实时书目重新验证。这些设置仅在运行程序化引用闸门时生效；单独的过期行永远不会让完整性闸门失败。
- 本地读取的 PDF 在信任页面锚点之前会运行 v3.19 `pdf_read_preflight.py`。`FAIL` 与 `UNAVAILABLE` 保持区分，缺失解析器或 sidecar 绝不会被视为 `PASS`。
- `ars-mark-read` 的每个新标记都必须带有用户声明的 `read_scope`。显式 unknown 与旧版无 scope 记录仍为 `coverage_unknown`；部分覆盖保持可见，Codex 不会推断全文阅读。
- 修订轮次保留 v3.19 的主张强度阶梯，以及确定性的数字、引用、标记和受保护术语守恒检查，作为 advisory-first 防护。
- 上游 v3.18 的 SessionStart 更新检查器已内嵌，但不会作为 Codex hook 安装或执行。插件用户通过 `codex plugin marketplace upgrade ars-codex` 后接 `codex plugin add ars-codex@ars-codex` 更新；直接安装的 skill 仍通过重装或拉取本仓库更新。
- 上游对"新 Claude Code 会话"的引用在本包中等同于新的 Codex 对话；Material Passport 重置语义仍然适用。
- 如果引用、来源、统计数据或期刊政策无法验证，Codex 应将其标记为未验证，而非编造支撑依据。

### ARS v3.24.7 功能对等

本包在 Codex 具有等效概念之处，适配上游 ARS `v3.24.7`（`8fe2f06ed7059b66aa07f40e0ecbfdfb4189dfbb`），并记录模型与 runtime overlay。

用脚本验证引用和核查审稿人建议的文献，都需要用户分别明确要求。两种核查在执行前都须告知，
完整 DOI 可能发送到 `doi.org`。如果由 DataCite 或 JaLC 注册，还可能发送到该机构查询书目信息。
即使索引缓存命中，这两项连接仍可能发生。验证引用时会跳过手动录入的条目。
核查建议文献时会实时查询，不使用验证缓存。单独运行 `ars-full` 不会启动这些核查。

| 上游 ARS 功能 | Codex 打包版本行为 |
|---|---|
| 一个可安装的 plugin | 原生 Codex plugin `ars-codex`，内含单个 `academic-research-suite` skill |
| `/ars-*` 斜杠命令 | 通过 skill router 以 `ars-*` 别名模拟；非原生斜杠命令 |
| 从 `skills/` 符号链接自动发现的五个上游 skill | 单个 Codex router skill 选择 workflow 并读取内嵌的 workflow `WORKFLOW.md` 文件 |
| Plugin 附带的 agent | 角色/阶段提示词依任务依赖和 runtime 权限，以内联或范围明确的原生子 agent 运行 |
| 可选 Codex full-runtime profile | Planner、agent-team 模板和 hook pack 位于 `skills/academic-research-suite/codex/`；默认关闭 |
| 四个命令（`ars-full`、`ars-reviewer`、`ars-revision-coach`、`ars-citation-check`）省略 `model:`，轻量模式保留 `model: sonnet` | 这些命令继承当前 Codex 会话模型；轻量模式的 `sonnet` 作为上游 Claude 元数据保留，不会覆盖会话模型 |
| `ARS_MODEL_TIERING=economy\|quality-boost` | 保留 judgment/execution 分类；仅在 Codex 支持逐次 dispatch 指定模型时应用，否则保持当前模型 |
| 受保护 agent 的 `tools:` allowlist | 保留为最小权限角色边界；被委派的 owner 不获得 Bash 或网络 transport |
| Canonical cross-model handoff envelope | Dispatcher 验证 envelope、取得同意后仅传输 payload，并遵循封闭的结果路由 contract |
| 用途受限的 Codex citation transport | 仅在明确配置、请求并取得同意后用于窄范围 citation-integrity 检查 |
| Run ledger 与交接检查 | 有 passport 文件时，pipeline prompt 指示调用端在本地记录用户原话、步骤回执和文件哈希；确定性报告检查压缩、续跑及子 agent 返回后的交接，不构成新的授权 |
| 确定性缩写检查 | 调用端在本地检查已保存的草稿和摘要，明确标示不完整覆盖；评审附件仅供参考，不作为决定、修订路线图或复审标准的依据 |
| 实验锁定值验证 | 条目可用 `repro_lock: null` 并附理由，较早版本不接受；必填锁定值须符合字段规则，部分原本通过的 passport 现在会失败 |
| 评审配置卡确认 | Phase 0 之后显示每一张卡片，用户在自己的回合接受整组前不启动评审席位；只有用户本人要求才跳过；是否确实遵循尚未测量 |
| 编辑决定信附件 | 建议文献查核只在明确要求时执行；评审意见查核交给一个隔离、无工具的子 agent，不在主对话中自行判断；两者都不作为决定、修订路线图或复审标准的依据 |
| 指令与数据边界及路由 | Workflow intake、dispatch 和工具读取的第三方文本均视为数据；明确请求即使缺少输入仍留在所选模式，Claude 启动 hooks 保持不启用 |
| 中文 APA 7 引用检查 | 保留作者缩写例外和参考文献作者字段，须有笔画排序颠倒的证据才建议重排，并区分可见语法错误与未验证的来源主张 |
| 证据绑定的 review／revision | 保留持久 evidence row、已确认 criteria、非排序 roadmap、author adjudication 与 revision-evidence bundle |
| Socratic 研究问题作者权 | 未收敛不会触发系统代拟候选研究问题；必须由用户明确请求才能离开 non-generation 模式 |
| 类别式审稿判断与 panel provenance | Live package 保持 `NOT_CALIBRATED`；不虚构数值分数、权重、总分、排名或二元 independence 声明 |
| Review criteria 与 human-subjects authority | Venue／criteria 和 ethics／data-protection authority 必须由用户确认；Codex 不推断或模拟批准 |
| 可选 PDF 内容分类器 | sandbox classifier 是 opt-in advisory，不能覆盖结构性 PDF preflight 结果 |
| Cross-model Reviewer 2 与 re-review judge | 仅在 provider 已配置且取得内容传输同意时启用；保留固定席位、Judge Record、单一模型族与 fallback 披露 |
| 缓存陈旧 advisory 与实时重验 | 默认使用本地缓存；陈旧行仅为 advisory，`ARS_CACHE_REVALIDATE=1` 才启用实时书目重验 |
| 风险分层主张、范围与新颖性检查 | 保留高影响主张优先抽样，以及不阻断 gate 的 scope 与 search-bounded novelty advisory |
| 本地 PDF 读取完整性 preflight | 结构性 pypdf preflight 与 sidecar contract 保持默认；parser 不可用或修复警告会明确保留为 `UNAVAILABLE` advisory，上述 v3.20 classifier 仍仅为 opt-in |
| 人工阅读范围声明 | 每个新标记都必须提供用户拥有的 `read_scope`；旧记录缺少 scope 时仍为 unknown，部分覆盖不会被视为全文阅读 |
| Claim coverage 与有界评估基础设施 | 精确的 registered-claim coverage、drift disposition、claim-standing 工具与盲化 ideation assignment 保留 provenance 与未测量边界，不证明语义完整性或正确性 |
| 修订主张漂移防护 | v3.20 非排序 roadmap 与 author-adjudication contract，配合主张强度阶梯、revision-evidence bundle、deterministic token-conservation checker 和 held-out 测量集 |
| Panel／degradation／pipeline-boundary 可执行检查 | 连同 hermetic 测试一起内嵌，并由可选 full-runtime manifest 暴露 |
| SessionStart 和 SubagentStop hook（含更新提醒） | 仅为可追溯性而内嵌保留；Codex 不安装或执行 Claude hook |
| Plugin marketplace 更新 | 执行 `codex plugin marketplace upgrade ars-codex` 后重新添加 `ars-codex@ars-codex`；直接安装的 skill 仍通过重新安装或 pull 更新 |
| Claude Code Agent Team | 原生 Codex 子 agent 依工作自适应安排；另设的固定 topology 仍须选用 |
| 上游文档中的跨模型 provider 调度 | 默认禁用；仅在明确配置 provider 并取得用户同意时可用 |

### 可选的外部跨模型审阅者 API

用于审阅者校准或跨模型"魔鬼代言人"检查时，请按
`ars/shared/cross_model_verification.md` 配置其中一组 provider，例如：

```bash
export OPENAI_API_KEY="<your-openai-api-key>"
export ARS_CROSS_MODEL="gpt-6.3-astra"
```

`gpt-6.3-astra` 在两种验证 transport 仍为 provisional。GPT session 使用 GPT
验证者属于同家族的另一次运行，不代表跨家族验证；provider、内容和费用
同意仍然适用。

然后在提示词中明确请求跨模型验证。如果未配置 provider 或未取得要发送内容类别的明确同意，ARS-Codex 将回退到单运行时审阅，并报告跨模型验证不可用。

## 支持与赞助

如果 ARS-Codex 对你的研究 workflow 有所帮助，欢迎通过 [Buy Me a Coffee](https://buymeacoffee.com/crucify020v) 支持维护工作。

## 安全

请勿为漏洞问题公开提交 issue。请遵循 [`SECURITY.md`](SECURITY.md) 进行私下报告，并参阅[发布就绪与安全报告](security_best_practices_report.md)获取最新的本地验证摘要。

### 高级用途的文件布局

入口文件为：

```text
skills/academic-research-suite/SKILL.md
```

Workflow 内容位于：

```text
skills/academic-research-suite/ars/<workflow>/
```

共享的 schema、合规规则和跨 workflow 契约位于：

```text
skills/academic-research-suite/ars/shared/
```

在调试或更新此包时，请保留这些路径。许多 ARS workflow 文件交叉引用了 `shared/`、`scripts/`、`examples/` 及其他 workflow 目录。

## 更新策略

更新会将选定的上游 ARS 内容同步到 `skills/academic-research-suite/ars/`。
不要盲目镜像 Claude Code repo；应排除 Claude/plugin 加载器文件，如 `.claude/`、`.claude-plugin/`、源码 `.gitignore`，以及 Codex 中不需要的纯符号链接别名目录。可保留嵌套的上游 `.github/` workflow 作为非活跃 traceability 和自测 fixture。

### 非活跃的上游脚本

部分上游维护脚本已内嵌但在此 Codex 打包版本中被刻意设为非活跃状态，因为它们需要非内嵌的 Claude Code 输入（如 `.claude/CLAUDE.md`）。在将任何上游脚本接入 Codex CI 之前，请参阅 `skills/academic-research-suite/manifest.json` 中的 `inactive_upstream_scripts`。

## 贡献者与致谢

**Cheng-I Wu** — ARS 套件及本 Codex 发行版的维护者。

**Codex** — 在维护者的指导下协助完成 Codex adapter 打包、router 策略加固、测试修复和发布就绪审查。

**[vinschger](https://github.com/vinschger)** — 报告了 `python` 与 `python3` 带来的新手安装摩擦，从而促成了针对 macOS 和其他环境的更清晰的安装说明。

**[Joker2377](https://github.com/Joker2377)** — 在 issue 讨论中帮助回答社区安装问题，并澄清了新手安装步骤。

内嵌上游 ARS 的贡献者名单详见
[`skills/academic-research-suite/ars/README.md`](skills/academic-research-suite/ars/README.md#contributors)。
