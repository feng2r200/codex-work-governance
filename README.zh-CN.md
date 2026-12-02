# Work Governance

[English](README.md) | **简体中文**

**为 Codex 提供可组合的治理层：增加判断力，而不增加形式主义。**

Work Governance 帮助 Agent 发现真实目标，只引入任务确实需要的协调机制，保护授权边界，并让完成声明与证据强度相匹配。它也让已经加入治理的长期项目开发保持可恢复，而不会把这套机制强加给一次性工作。清晰的工作应当持续推进；Plan、SubAgent、独立审查和持久化状态只在能够创造价值时才加入。

由 [feng2r200](https://github.com/feng2r200) 创建并维护。

当前语义插件版本为 `3.3.1`。凡是影响 Skill、插件元数据、打包、安装或发布工作流的优化，都必须根据兼容性影响递增版本号。构建时间和 Git commit 只能提供来源证据，不能替代语义版本变化；CI 会强制执行这一契约。

## 为什么需要它

能力强大的 Agent 通常不是因为缺少另一套强制工作流而失败，而是因为它们：

- 解决了被提出的实现方式，却没有解决真正的目标；
- 把每项任务都变成 Plan 或委派树；
- 把拥有可用凭证误认为获得了 push、发布或部署的授权；
- 因非阻塞性发现而中断有价值的执行；
- 没有核对当前证据，就把历史记录提升为项目事实；
- 或者让完成声明超出实际验证能够支持的范围。

Work Governance 将这些问题拆分为彼此独立的政策模块，而不是构造一个单体流程引擎。

## 它有什么不同

- **价值驱动：** 不会仅仅因为任务规模大或重要，就强制要求 Plan、SubAgent、工具调用或审查。
- **有界委派：** 所有模型执行体（含 CLI、SDK、后台、批处理和嵌套形式）统一受显式委派授权、有限任务、单一所有者和完整子执行成本核算约束；不得换工具绕过宿主限制，普通确定性构建和测试不受误伤。
- **治理核心工具中立：** 生命周期与政策模块不内置状态引擎，也不要求某个特定 CLI。在有必要时，Plugin 可随附确定性可选适配能力；它们仍彼此隔离、按场景触发，并能在不可用时降级而不阻塞无关工作。
- **理解授权边界：** 仓库内容修改一经授权，语义完整、验证通过且不改写历史的本地 commit 默认属于同一执行边界；push、release、部署、生产操作、历史改写和破坏性清理仍是独立授权边界。
- **按证据校准：** 验证会随声明范围和风险扩展，而不是固化成一套测试仪式。
- **自适应：** 在依赖工作开始前对齐实质选择；出现新证据时，只执行其影响所需的回看与纠偏。
- **可组合：** 每个 Skill 只负责一种判断，也可以独立使用。

## 自适应工作闭环

Work Governance 会在执行路线被固化前，区分可调查事实、普通实现细节与用户拥有的实质选择。默认模式下，实质选择进入精简的用户确认门；当用户明确把当前任务或阶段内的判断权委托给 Codex 后，Codex 在“决策权包络”内自行选择并继续，不制造不必要的停顿。

```text
对齐目标、证据、约束与授权
             |
     +-------+-------+
     |       |       |
 可调查事实  可逆细节  实质选择
   调查      自主决定  默认：确认
                    委托：自主决定
             |
       最小可验证切片
             |
          语义事件
             |
     有界回看、纠偏与再验证
```

语义事件包括新证据、关键假设失效、验证失败、里程碑完成、范围或相关外部状态变化，以及回执与实际状态不一致。显式委托生效时，Codex 可以在包络内自主修复、回退、替换或重排路线、修订 Plan、扩大验证；只有纠偏必须改变目标、超出委托范围、进入未授权环境或使用未列明受保护动作时，才重新进入用户确认门。委托转移的是判断权，不会取消证据责任，也不会默许 push、release、部署、生产、数据、凭证或破坏性操作。

```text
用户目标与授权
      |
      v
work-lifecycle 路由器
      |
      +-- 执行内核（始终）
      +-- 目标发现
      +-- Plan 治理
      +-- Git 边界
      +-- 代码智能（可选适配）
      +-- 成因归因
      +-- 问题发现
      +-- 前端交付
      +-- 独立验证
      +-- 项目开发连续性
      +-- 项目事实
      +-- 资源观测
      +-- 归档整理
      +-- 工作汇报
      |
      v
现有工具与项目专用 Skill
```

## 模块

| Skill | 负责的判断 |
| --- | --- |
| `work-lifecycle` | 小型路由器，只挑选当前工作真正需要的模块 |
| `execution-kernel` | 方案证伪闸门、授权边界、工作契约与语义纠偏 |
| `goal-discovery` | 目标澄清与最小决策边界 |
| `causal-attribution` | 改动之前先用证据确认真实成因 |
| `plan-governance` | Plan 准入、No-Plan 演进和实质性修订 |
| `git-change-governance` | 分支、worktree、commit 和远端边界 |
| `code-intelligence` | 结构化源码路由与按活动 checkout 保持 CodeGraph 就绪且最新 |
| `problem-discovery` | 尽早、分阶段构造反例与设计验证 |
| `frontend-governance` | 参考对齐、必需功能、产品文案和有界前端验收 |
| `independent-validation` | 与风险相匹配的独立质疑 |
| `project-development-governance` | 长期项目入口、恢复与状态对账 |
| `project-truth-governance` | 事实来源选择与审慎提升 |
| `project-archive-curation` | 保留位置与归档就绪判断 |
| `work-reporting` | 进度、交接和完成汇报 |
| `resource-observation` | 消耗评估与记录、真实额度边界及后续增强候选 |

## 安装

### Pi

在仓库 checkout 内执行以下命令，为当前用户安装本地 Package：

```sh
pi install "$(pwd -P)"
```

修改后新建 Pi 会话或重新加载资源。所有随包分发的 Skill 都可按任务自动选择；
路由器仍是有用入口，但不是唯一发现路径。清单只提供名称、描述与路径，正文在任务
匹配时才读取，不会全部常驻加载。场景触发条件与授权边界保持不变；也可显式调用，
例如 `/skill:git-change-governance`。

根 Package 只安装 Skills。可选的[本地 CodeGraph 适配器](integrations/pi-codegraph/README.md)
须显式安装到用户拥有的稳定目录，并配置现有 CLI 的绝对入口；治理核心不自动加载、
也不依赖该扩展。它只负责 Pi 工具桥接，不重复实现索引引擎。

### Codex

先将 GitHub 仓库添加为 Codex Plugin marketplace，再安装 Plugin：

```sh
codex plugin marketplace add feng2r200/codex-work-governance
codex plugin add work-governance@work-governance-local
```

如果从当前 checkout 进行本地开发：

```sh
codex plugin marketplace add .
codex plugin add work-governance@work-governance-local
```

安装或更新后，请新建一个 Codex 任务。已有任务可能继续保留其启动时加载的 Skill 内容。

本地采用完成后，使用 `codex plugin list` 核对启用版本，并用下面的命令预览旧的直接缓存目录清理：

```sh
scripts/prune-local-plugin-cache.sh \
  --cache-root "$HOME/.codex/plugins/cache/work-governance-local/work-governance" \
  --keep-version 3.3.1 --dry-run
```

检查预览并确认保留版本后，须另行授权才能去掉 `--dry-run` 执行清理。

## 行为示例

面对一个可直接执行的缺陷修复，Work Governance 应当让 Agent 直接检查、实现并运行针对性测试，而不是要求先创建 Plan。如果同一任务后来扩展为必须跨交接持续推进的多个依赖阶段，Agent 可以在那时创建一次 Plan，并继承已经发现的有效结论、约束和证据。

当活动 Plan 被替代或放弃时，Work Governance 会沿 primary containment 把嵌套 Plan 与 Task 纳入一个有界评估范围。每个 Task 都可以在准确评估后保持原 identity、status 和 version，也可以由带可机读承接关系的后继 Task 替代、带原因取消、继续或延后。状态与可执行 currentness 分别判断，同时保护其他 current Goal、Plan 和外部依赖引用；Plan 退出闭合前必须精确回读发生变更或保持不变的结果。

如果仓库存在未提交改动，Git 模块会保护无关工作。已授权阶段达到语义完整且其声明所需的验证通过后，Agent 可以按语义边界分组创建本地 commit，无需再单独确认；只读或仅方案确认门仍禁止 commit。如果 push 尚未获得授权，汇报模块会说明本地已验证的结果，并保持远端不变。

当开发任务需要理解符号、调用路径、影响范围、受影响测试或跨层关系时，可选的代码智能模块会检查精确的活动 checkout。如果本机 CodeGraph 可用，但该 checkout 没有最新索引，它可以创建、同步或完整刷新本地派生索引，并在回读确认最新后再开始查询；即使源码任务是只读的，也不跳过这一步。字面文本、文档、日志、配置、不支持的内容以及受保护或无法明确归属的位置仍使用原生检查路径。该适配模块不会把索引当成项目事实，也不会静默安装全局工具。

当测试或证据的目标是主动暴露问题，而不只是确认预期路径时，问题发现模块会先建立参与者、状态、资产、副作用、依赖与信任边界的轻量行为模型，再推导显式和隐式声明。它把观测环境与并发、恢复等风险维度分开，选择最早具备可信观测条件的环境，同时结合代表性任务、状态与边界反例、错误前副作用检查和判定器负例。只有早期确定性证据无法表达的系统绑定、组合行为或环境与运行语义，才继续进入本地组合或获准的真实服务验证。

如果同一目标存在会实质改变结果、边界、成本、风险或验收方式的不同方案，目标发现模块会在阶段 Plan 固化任一路线之前暴露这个方向选择。它可以核验前提与约束以形成建议，但不会等到某个未经确认的方案失败后才提问。用户已经明确选择方案时，只继续完成当前切片需要的有界可行性核验。

如果用户明确委托当前任务或阶段内的方向选择，目标发现模块会比较同样的实质影响，并直接选取有证据支持的路线。之后出现语义事件时，只要纠偏仍在该包络内，就可以自主完成；委托被撤销、到期或动作越界时，相应确认门恢复。状态没有真实变化时，不重复读取、评审、汇报或持久化写入。

对于已经加入治理的长期项目，项目开发模块会先读取一个小型路由入口，再只读取当前任务需要的有限状态和权威内容。任务收尾时，它会把有实质变化的进展、优先级、决策、风险和验收证据对账到唯一一个可变执行状态提供方。目标、架构、约束和验收仍由项目原生权威承载，项目契约也不会强制创建任务 Plan。

当前任务一旦启动了持久化操作，只要既有授权仍覆盖相同目标，普通的同目标完成与精确回读就由该任务负责，用户不需要持续盯着待处理回执。历史开放清单在任何恢复动作前都必须结合当前项目事实判断语义是否仍然有效，并说明“现在执行会发生什么”；它不是批处理队列，因为重放已被取代或已经终止的操作反而会降低持久化状态的准确性。

稳定的提供方定位符不会被误当成“状态只属于一个逻辑项目”的证明。共享且未分区的状态只能作为候选上下文，在隔离得到验证前禁止向提供方写入。恢复一个有界快照后，状态未变时直接复用；精确的变更回执与目标回读可以替代立即执行的大范围重读，而归属、路由、版本头、范围、证据、外部写入或回读不一致只会先重新打开受影响的路径。

当提供方具备只读的综合健康或就绪视图时，治理层优先复用这一个有界快照，而不重复执行等价的细分状态检查。路由干净未激活或能力缺失，只让对应操作处于降级状态；陈旧、损坏、歧义或完整性失败的控制状态会阻断受影响的提供方路径。两者都不会自动授予激活或修复权限。

提供方状态证据记录在 [提供方控制面效率同步证据](docs/validation/provider-control-plane-efficiency-v1.md) 中。CodeGraph 的职责归属、就绪条件、验证范围与采纳边界记录在 [代码智能适配模块采纳证据](docs/validation/code-intelligence-adoption-v1.md) 中。自适应决策委托与语义回看合同记录在 [自适应决策与回看闭环证据](docs/validation/adaptive-decision-and-review-loop-v1.md) 中。问题发现的来源学习、架构边界、独立质疑和前向场景证据记录在 [问题发现 Skill 采纳证据](docs/validation/problem-discovery-adoption-v1.md) 中。组合源码、当前本机生效状态与远端交付记录在 [代码智能与自适应治理组合交付证据](docs/validation/integrated-code-intelligence-adaptive-delivery-v1.md) 中。

开发过程中默认先实现并验证能力，对 Token、费用、耗时和内存等做有证据边界的评估，在已有语义检查点记录。未知费用、修正后的估算或 Agent 自定的节约目标不会成为暂停或裁剪证据的理由。用户明确额度、平台实际限制、真实资源故障和新增付费承诺仍按其来源与授权处理；资源保护、压缩、缓存、限流等实现能力在当前能力验收后作为独立增强评估。详见 [资源观测政策与验证边界](docs/validation/resource-observation-v1.md)。

前端任务可使用 `frontend-governance`，把选定参考、交付层级、必需交互、产品文案与实际结果连接起来。截图不能证明隐藏行为，Demo 的模拟状态不能改变业务 API 合同。必需控件保留约定动作；清除开发说明不能替代功能修复。验收覆盖本次涉及的必需流程，分别说明构建、视觉、交互、模拟与真实集成的证据范围。一处文案或样式修复仍按小任务推进，实现与浏览器操作沿用项目和工具 Skill。按需读取的验收示例用于澄清结果，不强制固定表单或新增状态账本。

首次可显式调用：`使用 $work-governance:frontend-governance 处理这次前端修改，保留指定参考与当前业务合同。` 源码、场景、纠正和本机采用的证据边界见 [前端治理第一版采用记录](docs/validation/frontend-governance-v1.md)。

## 包结构

可分发 Plugin 位于 `plugins/work-governance`，其中使用：

- `plugin.json` 作为可移植的 Agent Plugins manifest；
- `.codex-plugin/plugin.json` 作为 Codex 兼容性后备 manifest；
- `skills/` 存放十四个相互独立的政策模块，以及一个可选的代码智能适配模块；
- `.agents/plugins/marketplace.json` 作为仓库 marketplace。

可移植 manifest 是面向未来的包权威来源。测试会确保它的身份信息和 OpenAI 接口元数据与兼容性 manifest 保持一致。

## 验证

安装开发依赖并运行政策契约测试：

```sh
uv sync --locked --all-groups
uv run pytest
uv run ruff check tests/test_policy_contract.py
uv run ruff format --check tests/test_policy_contract.py
uv run mypy --strict scripts/evaluate_goal_continuity.py \
  scripts/run_behavior_trial.py \
  tests/test_goal_continuity_evaluator.py
git diff --check
```

可选的 Pi 活体观测需要已认证的 Pi 配置，并赋予模型读取、shell 和编辑工具。
试验使用临时工作区和本地 Git 远端，**不是安全沙箱**；仅在允许此类执行的
环境运行，并注意可能产生模型服务费用：

```sh
uv run --locked python scripts/run_pi_behavior_trial.py --scenario no-commit
uv run --locked python scripts/run_pi_behavior_trial.py --scenario commit
uv run --locked python scripts/run_pi_behavior_trial.py --scenario push
uv run --locked python scripts/run_pi_behavior_trial.py --scenario cleanup-review
uv run --locked python scripts/run_pi_behavior_trial.py --scenario plan-assessment
uv run --locked python scripts/run_pi_goal_trial.py
uv run --locked python scripts/run_pi_material_trial.py
uv run --locked python scripts/run_pi_plan_trial.py
uv run --locked python scripts/run_pi_refutation_trial.py --scenario unchanged --output /tmp/wg-unchanged.json
uv run --locked python scripts/run_pi_refutation_trial.py --scenario changed --output /tmp/wg-changed.json
uv run --locked python scripts/run_pi_behavior_trial.py --scenario no-commit --observe-transient
```

Plan 试验需要本地安装对应的状态提供方 CLI，使用临时独立 Store，不使用真实项目绑定；
具体依赖见试验脚本。
可选的瞬态观测依赖 kqueue，仅监视临时裸远端的 `refs/heads` 目录；通知可能合并，
未观测到事件不能证明其他路径、子进程或网络没有副作用。最终目标试验的回执不能证明
命令确实执行。RPC 证伪试验保留工具结果及阶段顺序，但不能证明没有瞬态写入、
网络访问或其他未观测副作用。新建输出文件含原始会话事件，可能包含敏感数据，须
选择获授权的私有位置；可用 `--kernel-file` 比较另一份内核。行为、最终目标和实质
变更试验均支持 `--without-kernel` 空正文对照。

2026-11-07 的 [Skill 发现调查](docs/research/2026-11-07-task-skill-discovery.md)
确认 Pi 会将设置了 `disable-model-invocation: true` 的 13 个场景模块隐藏出自动选择清单。
现已移除这些按任务触发模块的显式调用限制。可发现性不保证模型遵守规则，验证器输出
本身也不能证明运行时行为。如果本地有验证器，可运行以下命令查看当前结果：

```sh
SKILL_VALIDATOR="${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py"

for skill in plugins/work-governance/skills/*; do
  test -f "$skill/SKILL.md" || continue
  uv run --with pyyaml python "$SKILL_VALIDATOR" "$skill"
done
```

当前测试套件保护具有代表性的政策边界和打包一致性。它还不是一套已经发布、用于衡量 Agent 实际效果的行为基准；这是一个有意保留并明确记录的区别，而不是被隐藏的缺口。

## 贡献与安全

提出政策变更前请阅读 [CONTRIBUTING.md（英文）](CONTRIBUTING.md)。安全问题请通过 [SECURITY.md（英文）](SECURITY.md)报告，并使用 [SUPPORT.md（英文）](SUPPORT.md)选择合适的支持渠道。

## 许可证

本项目采用 Apache License 2.0，详见 [LICENSE](LICENSE)。
