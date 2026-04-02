---
name: git-commit
description: 'Execute git commit with conventional commit message analysis, intelligent staging, and message generation. Use when user asks to commit changes, create a git commit, or mentions "/commit". Supports: (1) Auto-detecting type and scope from changes, (2) Generating conventional commit messages from diff, (3) Interactive commit with optional type/scope/description overrides, (4) Intelligent file staging for logical grouping'
license: MIT
allowed-tools: Bash
---

# Git Commit with Emoji Conventional Commits

## Overview

Create standardized, semantic git commits using the Conventional Commits specification with an emoji prefix. Analyze the actual diff to determine appropriate type, scope, emoji, and message.

## Emoji Conventional Commit Format

```
<emoji> <type>[optional scope]: <中文描述>

- <正文要点 1，中文>
- <正文要点 2，中文>

[可选 footer(s)，中文]
```

Rules:

- Commit title/body/footer text must be in Chinese.
- `type` and `scope` remain English identifiers for compatibility.
- Use an emoji prefix mapped from commit `type`.
- Body must use list format (`- `) when body is present.

## Commit Types

| Type       | Emoji | Description                    |
| ---------- | ----- | ------------------------------ |
| `feat`     | ✨    | New feature                    |
| `fix`      | 🐛    | Bug fix                        |
| `docs`     | 📝    | Documentation only             |
| `style`    | 💄    | Formatting/style (no logic)    |
| `refactor` | ♻️    | Code refactor (no feature/fix) |
| `perf`     | ⚡️    | Performance improvement        |
| `test`     | ✅    | Add/update tests               |
| `build`    | 📦    | Build system/dependencies      |
| `ci`       | 👷    | CI/config changes              |
| `chore`    | 🔧    | Maintenance/misc               |
| `revert`   | ↩️    | Revert commit                  |
| `i18n`     | 🌐    | Internationalization           |

## Breaking Changes

```
# Exclamation mark after type/scope
✨ feat!: 移除已废弃接口

# BREAKING CHANGE footer
✨ feat: 支持配置继承扩展

- 调整 `extends` 字段默认合并逻辑

BREAKING CHANGE: `extends` 字段行为已调整，请同步更新配置
```

## Workflow

### 1. Analyze Diff

```bash
# If files are staged, use staged diff
git diff --staged

# If nothing staged, use working tree diff
git diff

# Also check status
git status --porcelain
```

### 2. Stage Files (if needed)

If nothing is staged or you want to group changes differently:

```bash
# Stage specific files
git add path/to/file1 path/to/file2

# Stage by pattern
git add *.test.*
git add src/components/*

# Interactive staging
git add -p
```

**Never commit secrets** (.env, credentials.json, private keys).

### 3. Generate Commit Message

Analyze the diff to determine:

- **Type**: What kind of change is this?
- **Emoji**: Map from selected commit `type`
- **Scope**: What area/module is affected?
- **Description**: 中文一行摘要，祈使句，尽量简洁（<72 chars）
- **Body**: 如需补充上下文，必须使用中文列表项（`- `）
- **Footer**: 如需兼容性与追踪信息，使用中文（Issue 引用可保留英文关键字）

### 4. Execute Commit

```bash
# Single line
git commit -m "<emoji> <type>[scope]: <中文描述>"

# Multi-line with body/footer
git commit -m "$(cat <<'EOF'
<emoji> <type>[scope]: <中文描述>

- <正文要点 1（中文）>
- <正文要点 2（中文）>

<可选 footer（中文）>
EOF
)"
```

Examples:

```bash
git commit -m "✨ feat(auth): 增加微信登录回调处理"
git commit -m "📝 docs(readme): 补充本地开发步骤"
git commit -m "🌐 i18n(ui): 新增简体中文文案"

git commit -m "$(cat <<'EOF'
🐛 fix(api): 修复分页参数丢失问题

- 统一 `page` 与 `pageSize` 的默认值处理
- 补充边界条件校验并返回明确错误信息

Refs #456
EOF
)"
```

## Best Practices

- One logical change per commit
- Keep title/body/footer text in Chinese
- Use imperative mood in Chinese descriptions
- Use bullet list format for commit body when body is present
- Reference issues: `Closes #123`, `Refs #456`
- Keep description under 72 characters

## Git Safety Protocol

- NEVER update git config
- NEVER run destructive commands (--force, hard reset) without explicit request
- NEVER skip hooks (--no-verify) unless user asks
- NEVER force push to main/master
- If commit fails due to hooks, fix and create NEW commit (don't amend)
