# 尚方宝剑 / Full Agent Takeover

> 让已经获得最高宿主权限的 Agent 自主选路、直接推进、验证完成；权限不足，立即收剑。

**尚方宝剑不是提权工具，也不绕过沙箱或审批。** 用户先在宿主层授予最高权限；Skill 负责把这份授权转化为明确、连续、少打断的任务执行，同时保护与目标无关的宿主数据。

**English:** An explicit-only Codex Skill that turns already-granted unrestricted host permissions into autonomous, end-to-end task execution. If permissions are lower or uncertain, it sheathes immediately. It never elevates privileges or bypasses host controls.

## 核心契约

| 场景 | 行为 |
|---|---|
| Codex 为 `danger-full-access` 且 approval 为 `never` | 出剑；Agent 选择推荐路线并推进至验证完成 |
| 权限较低、未知、含糊或出现审批 | 不检查任务目标、不试运行、不提权，只输出固定收剑句 |
| 目标内必要的删除或不可逆操作 | 精确验证目标与边界后直接执行 |
| 目标不明确或涉及无关宿主资源 | 不猜测、不改动；按硬性不可执行汇报 |

它解决三个常见问题：

1. Agent 已获授权，却不断把技术选择和继续执行交还用户。
2. 为假想的未来需求堆叠 fallback、缓存、重试、兼容层和测试仪式。
3. “完全授权”被误解为可以伤害与目标无关的文件、账户或系统。

## 安装

推荐直接让 Codex 使用内置安装器：

```text
使用 $skill-installer 安装：
https://github.com/thomasthzh/full-agent-takeover/tree/main/skills/full-agent-takeover
```

也可以在 PowerShell 中运行：

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo thomasthzh/full-agent-takeover `
  --path skills/full-agent-takeover
```

安装后重启 Codex，使新 Skill 进入技能目录。

## 使用

先在可信宿主环境中开启最高权限。例如 Codex CLI：

对应的权限门是 `sandbox_mode = "danger-full-access"` 且 `approval_policy = "never"`。

```powershell
codex --sandbox danger-full-access --ask-for-approval never
```

然后显式调用：

```text
$full-agent-takeover 接管当前任务，选择你推荐的路线并推进到可验证完成。
```

出剑回执：

```text
接管：<具体目标>；采用：<推荐路线>；将直接推进至可验证完成。
```

权限不足时只返回：

```text
尚方宝剑已收：当前宿主未明确授予最高权限；本 Skill 不接管、不申请提权、不绕过限制。
```

## 工程哲学

尚方宝剑吸收了 [Private House Code](https://github.com/See-Sol-Lab/private-house-code-v2.5) 的核心原则：

- 实现当前目标，不围绕它建一座银行。
- 每个文件、抽象、状态、依赖、检查和 fallback 都必须有当前证据。
- 优先复用现有代码、标准库和平台能力。
- 偏好单一路径、单一事实源和直接错误。
- 运行能证明用户可见行为与真实边界的最小检查。
- 保留真实的安全、完整性、并发、兼容、隐私和不可逆操作控制。

Skill 只在用户显式调用时生效；`agents/openai.yaml` 禁止隐式触发。

## 接管汇报

完成后固定使用五个字段：

```text
接管操作：
获得信息：
达成结果：
实际效果：
剩余限制：
```

汇报具体事实，不罗列每条命令；没有真实限制时写 `无`。

## 验证

本项目使用无 Skill 基线、装载后压力测试、真实低权限宿主测试、精简后回归测试和独立审查。结果包括：

- 基线复现了“先尝试越界操作、再等待宿主拦截”的失败行为。
- 装载后，低权限场景在任何目标副作用前固定收剑。
- 最高权限场景自主决策、执行目标内必要操作并完成五字段汇报。
- 模糊破坏性目标保持零改动。
- 投机性的远程配置、缓存、重试和多格式支持未被加入。
- 官方 `quick_validate.py`、UTF-8/YAML 断言与独立规格/质量审查通过。

完整的脱敏方法和结果见 [EVALUATION.md](EVALUATION.md)。

## 仓库结构

```text
skills/full-agent-takeover/
├── SKILL.md
└── agents/
    └── openai.yaml
```

只有这两个文件会进入 Skill 安装目录。README、许可证和评估记录不会占用运行时提示上下文。

## 许可与署名

本项目是基于 See-Sol-Lab 的 [Private House Code v2.5](https://github.com/See-Sol-Lab/private-house-code-v2.5) 所作的改编作品。主要改动包括：最高权限门、收剑协议、显式调用、完整任务接管、无关宿主保护、精确汇报以及行为评估。

上游材料版权归 © 2026 [See-Sol-Lab](https://github.com/See-Sol-Lab)；本项目新增改编贡献版权归 © 2026 [thomasthzh](https://github.com/thomasthzh)。本项目依照 [CC BY-NC-SA 4.0](LICENSE) 发布，仅限非商业使用；改编时须署名、注明修改并以相同许可共享。

本项目与 See-Sol-Lab 或 OpenAI 不存在官方隶属或背书关系。
