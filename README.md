# .cursor

![Cursor](https://img.shields.io/badge/Cursor-Rules%20%26%20Skills-000000?logo=cursor&logoColor=white)

个人 Cursor Agent 的 rules / skills 配置仓库。仓库本身即 `.cursor` 目录（与项目内 `.cursor/` 同构），可直接软链或复制到任意项目。

> 仓库：[jiangbyte/.cursor](https://github.com/jiangbyte/.cursor)

## 目录

- [工程结构](#工程结构)
- [使用](#使用)

## 工程结构

```
.cursor/
├── rules/
│   ├── core/          # 全局规则（alwaysApply）
│   ├── backend/       # 后端相关（按 globs 自动挂载）
│   └── frontend/      # 前端相关（按 globs 自动挂载）
└── skills/            # Agent Skills（*/SKILL.md）
```

| 目录 | 说明 |
| --- | --- |
| `rules/core` | 全局 Rules（`alwaysApply: true`） |
| `rules/backend` | 后端 Rules（按文件 globs 自动挂载） |
| `rules/frontend` | 前端 Rules（按文件 globs 自动挂载） |
| `skills` | Agent Skills（每个 skill 一个目录，内含 `SKILL.md`） |

## 使用

复制 Rules 到目标项目：

```bash
mkdir -p /path/to/project/.cursor/rules
cp -a rules/. /path/to/project/.cursor/rules/
```

或把本仓库直接挂成项目的 `.cursor`：

```bash
ln -s "$(pwd)" /path/to/project/.cursor
```
