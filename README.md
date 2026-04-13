# skills

面向代理编程场景的 Skills 集合仓库，可通过 `skills` CLI 安装到 Codex、Claude Code、Cursor 等常见 agent 环境。

## Available Skills

当前可用技能如下：

- `git-commit`
  - 基于 Conventional Commits 规范生成提交信息，并带有 emoji 前缀。
  - 支持根据 diff 进行类型与 scope 判断、智能暂存建议，以及交互式提交流程（适用于用户提到“commit”或“/commit”的场景）。
- `git-commit-without-emoji`
  - 基于 Conventional Commits 规范生成提交信息，不带 emoji 前缀。
  - 保留与 `git-commit` 一致的 diff 分析、类型与 scope 判断、智能暂存建议，以及交互式提交流程。

## Install

使用 `npx skills add` 从本仓库安装：

```bash
# GitHub shorthand
npx skills add hakpaang/skills

# Full GitHub URL
npx skills add https://github.com/hakpaang/skills

# 仅安装指定 skill
npx skills add hakpaang/skills --skill git-commit
npx skills add hakpaang/skills --skill git-commit-without-emoji

# 全局安装（安装到用户级目录）
npx skills add hakpaang/skills -g

# 安装到指定 agent（示例：codex）
npx skills add hakpaang/skills -a codex

# 同时指定 skill + agent
npx skills add hakpaang/skills --skill git-commit -a codex
npx skills add hakpaang/skills --skill git-commit-without-emoji -a codex
```
