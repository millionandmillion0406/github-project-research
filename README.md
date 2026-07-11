# GitHub Project Research Skill

> 标准化 GitHub 项目研究技能 — 快速扫描、深度分析、结构化输出

A reusable AI agent skill for researching GitHub repositories efficiently.
Works with Claude Code, Cursor, Codex, OpenCode, and 70+ other agents.

## ✨ 功能

- **快速扫描**: 获取仓库元数据、README 要点、一键评估
- **深度分析**: 项目架构、技术栈、代码组织、最佳实践
- **结构化输出**: 核心价值 → 可学之处 → 注意事项 → 关联链接
- **Token优化**: 标准化流程减少重复指令，节省 80%+ 研究相关 token

## 📦 安装

### 方式一：Skills CLI（推荐，支持70+Agent）

```bash
npx skills add millionandmillion0406/github-project-research
```

### 方式二：手动安装

将 `SKILL.md` 复制到你项目的 `.claude/skills/` 或 `.cursor/skills/` 目录。

## 🚀 使用

安装后，直接说：

> "研究一下这个项目 https://github.com/xxx/xxx"
> "看看这个仓库有什么值得学的"
> "帮我评估一下这个项目"

Agent 会自动执行研究流水线并输出结构化报告。

## 📋 输出示例

```markdown
# 项目名称
⭐ 10K | 🍴 2K | MIT

**一句话总结**

## 📦 基本信息
- 语言: Python | 最后更新: 2026-07

## 🎯 核心价值
{独特之处}

## 💡 可学之处
- 要点1
- 要点2

## ⚠️ 注意
{注意事项}
```

## 🧠 Token 优化说明

本技能将"研究 GitHub 项目"这个重复性工作固化为标准化流程：

| 环节 | 手动操作 | 使用技能后 |
|:----|:--------|:---------|
| 理解需求+方向 | ~200 tokens | 一句话触发 |
| 解释研究方法 | ~400 tokens | 内置在技能中 |
| 决定看什么 | ~300 tokens | 标准化流程 |
| 调整输出格式 | ~300 tokens | 固定模板 |
| **合计** | **~1200+ tokens** | **~50 tokens** |

## 📄 许可证

MIT
