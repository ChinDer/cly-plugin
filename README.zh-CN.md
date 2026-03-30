# CLY Claude Code Plugin

以`commands/ + agents/ + contexts/ + skills/`组织方式为骨架，结合 [`edict`](https://github.com/cft0808/edict) 的“三省六部”协作治理思想，做成一个更适合多 agent 协同开发的 Claude Code 插件。

核心目标有三个：

- 保留 `commands/ + agents/ + contexts/ + skills/` 这种容易维护的插件结构。
- 把复杂任务的协作流从“多个 agent 自己聊”改成“有分拣、有拟制、有审核、有派发”的制度化流程。
- 增加一个专门输出技术方案的命令，让“先出方案，再决定是否编码”成为一等能力。

## 目录结构

```text
cly-plugin/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── agents/
├── commands/
├── contexts/
├── skills/
├── CLAUDE.example.md
├── README.md
└── README.zh-CN.md
```

## 命令设计

- `/cly:what`
  作用：分析输入意图，然后路由到合适的命令。
- `/cly:do`
  作用：处理小而明确的改动，走“太子 -> 兵部 -> 刑部”的快车道。
- `/cly:mission`
  作用：处理复杂功能、架构改造、跨模块实现，走完整“三省六部”流程。
- `/cly:batch`
  作用：处理批量任务、多文件重构、多模块扫尾。
- `/cly:solution`
  作用：只输出技术方案、边界、风险和实施路线，默认不改代码。

## 三省六部映射

- `taizi`：需求分拣、提炼诏令、补齐约束
- `zhongshu`：技术方案拟制、任务拆解、依赖识别
- `menxia`：技术评审、风险封驳、补充验收标准
- `shangshu`：派发执行、协同整合、回奏总结
- `hubu`：数据模型、资源测算、接口和存储影响
- `libu`：文档、接口契约、技术方案成文
- `bingbu`：业务代码、测试、核心实现
- `gongbu`：构建、脚本、CI/CD、部署与基础设施
- `xingbu`：安全、合规、错误路径与回滚风险

## Skill 路由

- `style-hemingway`
  作为全局风格技能，已经接入 `/cly:what`、`/cly:do`、`/cly:mission`、`/cly:batch`、`/cly:solution` 的 setup 阶段。
- `thinking-chain`
  已接入 `/cly:what`、`/cly:mission`、`/cly:batch`、`/cly:solution`，并明确分配给 `taizi`、`zhongshu`、`menxia`、`shangshu` 用于拆解、依赖判断和顺序规划。
- `testing-tdd`
  已接入 `bingbu`、`gongbu` 的执行条件里；当任务属于核心逻辑、关键缺陷修复，或由 `zhongshu` / `menxia` 标记为 TDD 时强制启用。

## 安装方式

把这个仓库推到你自己的 GitHub 后，可以按下面方式安装：

```bash
/plugin marketplace add https://github.com/<your-account>/cly-plugin
/plugin install cly@cly-plugin
```

然后把 [CLAUDE.example.md](./CLAUDE.example.md) 的内容合并到你本机的 `~/.claude/CLAUDE.md`，这样命令路由和 agent 约束才能真正生效。

## 适合的使用方式

### 1. 先出技术方案

```bash
/cly:solution "设计一个支持多租户的插件配置中心"
```

这个命令适合：

- 先评估边界、依赖、风险
- 明确模块拆分和数据流
- 需要和团队对齐方案后再编码

### 2. 直接做小改动

```bash
/cly:do "把 plugin 元数据补全，并更新 README 安装说明"
```

### 3. 做复杂任务

```bash
/cly:mission "实现插件命令路由和三省六部协同骨架"
```

## 设计取舍

- 没有照搬 `edict` 的完整可视化看板、状态机和运行时，而是先把最值钱的制度层引入到 Claude Code 插件里。
- `menxia` 被设置成复杂任务的必经审核环节，避免一上来就并行编码。
- `solution` 命令默认只读，这样方案输出和编码执行不会混在一起。

## 下一步建议

- 如果你要继续增强这个插件，可以再补：
  - `commands/review.md`：专门做方案审议或代码审查
  - `commands/record.md`：自动沉淀决策记录和 lessons learned
  - `skills/project-conventions.md`：把你团队的代码规范、目录规范、测试基线固化进去
