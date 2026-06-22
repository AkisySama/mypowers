# Mypowers

Mypowers 是基于 [Superpowers](https://github.com/obra/superpowers) 改进而来的个人定制版。

原版 Superpowers 提供了一套面向 coding agent 的技能系统和工作流，让 agent 在开发时自动使用 brainstorming、planning、TDD、verification、code review 等技能。Mypowers 保留这些能力，但把默认行为调整得更适合个人日常开发：小任务不用再走完整复杂流程，严格流程只在真正有风险或复杂度时启用。


## 核心改进

### 1. 任务分级

Mypowers 会先判断任务属于哪一档，再决定是否启用复杂流程。

| 等级 | 适用场景 | 默认处理方式 |
|------|----------|--------------|
| Light | 样式微调、文案修改、错别字、文档措辞、简单配置、局部机械修改 | 直接修改，然后做轻量验证 |
| Standard | 小功能、小 bug、局部行为变化、少量相关文件 | 简短分析，直接实现，运行针对性测试 |
| Strict | 架构调整、多步骤功能、数据/权限/安全/持久化/并发/依赖/build 变化、不明确故障 | 使用完整 brainstorming、planning、TDD、review 和更完整验证 |

这样可以避免“小改动也被迫走大流程”的问题。


### 2. 小任务跳过重型技能

Light 任务默认跳过这些重型 workflow：

- `brainstorming`
- `writing-plans`
- `subagent-driven-development`
- `executing-plans`
- `requesting-code-review`

但仍然保留必要验证：比如检查 diff、frontmatter、语法、相关配置等。

### 3. TDD 只用于行为变化

原版强调严格 TDD。Mypowers 调整为：

- 行为变化、bugfix、风险重构：继续使用 TDD
- 纯样式、纯文案、纯文档、无运行时影响的配置：不强制 TDD
- 不知道如何测试时，先设计可测试接口或向 Akisy 确认

### 4. 验证强度按风险缩放

验证不是取消，而是按任务等级选择合适强度：

| 等级 | 验证方式 |
|------|----------|
| Light | 检查 diff，验证触及文件的语法、frontmatter、配置或格式 |
| Standard | 运行覆盖改动行为的针对性测试或命令 |
| Strict | 运行针对性测试、相关完整测试/build，并对照设计或计划检查需求 |

## 主要改动文件

- `AGENTS.md` / `CLAUDE.md`：个人 agent 规则，默认中文、个人仓库优先、任务分级
- `.github/PULL_REQUEST_TEMPLATE.md`：个人 fork 简化 PR 模板
- `skills/using-superpowers/SKILL.md`：加入 Light / Standard / Strict 分流
- `skills/brainstorming/SKILL.md`：加入 Compact / Strict 模式
- `skills/test-driven-development/SKILL.md`：TDD 只绑定行为变化
- `skills/verification-before-completion/SKILL.md`：验证强度按任务等级缩放
- `skills/requesting-code-review/SKILL.md`：code review 改为风险驱动
- `skills/finishing-a-development-branch/SKILL.md`：默认个人仓库集成，不再默认 PR 上游
- `skills/writing-plans/SKILL.md`：正式计划只用于 Strict 或明确多步骤任务

## 使用方式

克隆这个仓库：

```bash
git clone https://github.com/AkisySama/mypowers.git
cd mypowers
```

如果你的 agent 支持本地插件或 git 插件安装，请使用这个仓库地址，而不是原版 Superpowers 地址。

例如支持 git 地址的工具可以使用：

```text
https://github.com/AkisySama/mypowers
```

不同 agent 的插件安装方式不同。若通过官方 marketplace 安装，通常会安装原版 Superpowers，而不是这个个人 fork。

## 与原版 Superpowers 的关系

Mypowers 不是从零开始的新项目，而是基于 Superpowers 的个人工作流改造版。

保留的核心：

- 技能系统结构
- session-start bootstrap
- brainstorming / planning / TDD / verification / review 等核心技能
- 多 agent / worktree / finishing 等流程能力

主要变化：

- 任务流程更轻量
- 默认中文和个人偏好
- 小任务不会被强制套完整工程流程


## License

MIT License。原项目 Superpowers 同样使用 MIT License。
