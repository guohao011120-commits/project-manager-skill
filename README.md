# Project Manager Skill (V1)

一个面向个人开发与独立项目的 **AI 项目经理 Agent Skill**。

它不是无状态追问需求的 `grill-me`，也不是沉重的企业级敏捷流程，而是专注解决个人项目最容易烂尾的三个问题：**忽略现实约束、中途冒出新想法导致范围蔓延、主控上下文被写代码细节塞爆**。

## 核心能力

1. **立项与现实盘点（Kickoff）**：先盘点时间、环境、维护上限等现实约束，砍出最短可运行的 MVP 主线并落盘。
2. **想法分诊与目标校准（Idea Triage Gate）**：随时接收零散想法，通过“替换测试”区分核心目标显形与范围蔓延，提供低成本降级方案、预判底层返工风险，并决定立即插队、先做 Spike 探雷、放入蓄水池还是放弃。
3. **三文件状态底座（`.pm/`）**：在项目根目录维护 `CHARTER.md`（宪章）、`BOARD.md`（看板与蓄水池）、`DECISIONS.md`（决策日志），彻底告别靠聊天记录记进度。
4. **派活与验收闭环（Dispatch & Review）**：主控 PM 不写业务代码，按任务组装带验收标准（DoD）的 `Task Brief` 派发给 Subagent 执行，并逐条核查验收。

## 仓库结构

```text
.
├── SKILL.md           # 核心 Skill 指令
├── README.md          # 项目说明文档
├── templates/         # .pm/ 三文件初始模板
│   ├── CHARTER.md
│   ├── BOARD.md
│   └── DECISIONS.md
└── LICENSE            # MIT 开源协议
```

## 快速安装

直接克隆到你所用 AI 编程工具的全局或项目级 `skills` 目录即可：

```bash
# 示例：安装到项目的 Agent skills 目录
git clone https://github.com/guohao011120-commits/project-manager-skill.git .agent/skills/project-manager
```

安装后，在对话中提出新项目想法、中途冒出新灵感或需要排期派活时即可触发。

## License

MIT
