# Claude Skills

A collection of [Claude Code](https://claude.com/claude-code) skills for session reflection, memory management, and workflow discipline.

---

## 🇨🇳 中文说明

### 当前包含的 Skill

#### `pre-clear` — Session 反思与日志

在 `/clear` 前对本次 session 做系统性复盘：做了什么、走了哪些弯路、犯了什么错、哪些经验值得长期记住。产出可追溯的 session 日志；真正产生可复用知识时才更新 memory。

**核心原则**：
- 诚实面对错误，不制造也不回避
- Memory 更新门槛高（宁可 0 条真的，不写 5 条水的）
- 日志是证据不是宣传
- 禁止自动执行 `/clear`（交还控制权给用户）

**适用场景**：
- `/clear` 前想认真复盘本次 session
- 结束一天工作前想留下可追溯的日志
- 怀疑自己的 memory 被琐碎条目污染了

### 安装

```bash
# 克隆到 Claude Code 的 skills 目录
git clone https://github.com/hibo096/claude-skills.git ~/claude-skills

# 建立 symlink 到 skill 目录（或直接复制）
ln -s ~/claude-skills/pre-clear ~/.claude/skills/pre-clear

# 或者：只装单个 skill
mkdir -p ~/.claude/skills/pre-clear
cp ~/claude-skills/pre-clear/SKILL.md ~/.claude/skills/pre-clear/SKILL.md
```

### 前置条件（首次使用）

1. **Claude Code 的 auto memory 机制**：memory 目录由 Claude Code 首次保存 memory 时自动创建，路径格式为 `~/.claude/projects/[encoded-cwd]/memory/`
2. **日志数据目录**需手动创建：
   ```bash
   mkdir -p ~/.claude/data/archive
   ```
3. 如从未使用过 auto memory，skill 的 Step 3（memory 更新）会自动跳过，只执行 Step 4（日志写入）

### 使用方式

触发词（任选其一）：
- `/pre-clear`
- 中文：`清空前`、`会话总结`、`session日志`、`反思一下`、`清理前先记一下`
- 英文：`session log`、`debrief`、`reflection`、`end session review`

### ⚠️ 隐私与数据注意事项

本 skill 执行时会生成以下文件（**包含用户私密数据，请勿与 skill 代码一起开源**）：
- `~/.claude/data/session-log.md` — 逐次 session 的详细日志
- `~/.claude/projects/[encoded-cwd]/memory/` 下的 memory 文件 — 用户偏好、反馈、项目上下文等

如果 fork 本仓库并提交改动，请确认 `.gitignore` 或提交范围不包含上述数据文件。

### 与 Claude Code 官方机制的关系

本 skill 是对 Claude Code `auto memory` 机制的**补充工具**，不是替代品：
- **auto memory** 是 Claude Code 的原生机制，负责 memory 文件的触发匹配与加载
- **pre-clear skill** 负责在 session 结束时做系统化复盘，并按规范更新 memory / 写日志

Skill 严格遵守 auto memory 规范（4 类 memory、frontmatter 结构、MEMORY.md 索引、"What NOT to save" 排除清单等）。

---

## 🇬🇧 English

### About

A Claude Code skill that enforces honest session reflection before `/clear`. It produces a traceable session log and selectively updates auto memory when (and only when) a concrete reusable lesson exists.

### Installation

```bash
git clone https://github.com/hibo096/claude-skills.git ~/claude-skills
ln -s ~/claude-skills/pre-clear ~/.claude/skills/pre-clear
```

### Prerequisites

- Claude Code with `auto memory` enabled
- `mkdir -p ~/.claude/data/archive` (manual, one-time)

### Triggers

`/pre-clear`, `session log`, `debrief`, `reflection`, `end session review`, or Chinese equivalents.

### Privacy Notice

The skill generates `~/.claude/data/session-log.md` and modifies your auto memory files. **Never commit those files to public repositories.** Only the skill code (`SKILL.md`) is safe to share.

---

## License

[MIT](./LICENSE)

## Contributing

Issues and PRs welcome. If you fork and add your own skills, please keep privacy-sensitive data (session logs, memory files, API keys) out of commits.
