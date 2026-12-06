# AI Skills

![Cursor](https://img.shields.io/badge/Cursor-Rules%20%26%20Skills-000000?logo=cursor&logoColor=white)

**AI Skills** 是个人 Cursor Agent 的 rules / skills 配置仓库，路径与本机 / 项目约定同构（`.cursor/`），方便在多个项目间复用与同步。

> 仓库：[jiangbyte/ai-skills](https://github.com/jiangbyte/ai-skills)

## 目录

- [工程结构](#工程结构)
- [使用](#使用)

## 工程结构

```
ai-skills/
└── .cursor/
    ├── rules/
    │   ├── core/          # 全局规则（alwaysApply）
    │   ├── backend/       # 后端相关（按 globs 自动挂载）
    │   └── frontend/      # 前端相关（按 globs 自动挂载）
    └── skills/            # Agent Skills（*/SKILL.md）
```

| 目录 | 说明 |
| --- | --- |
| `.cursor/rules/core` | 全局 Rules（`alwaysApply: true`） |
| `.cursor/rules/backend` | 后端 Rules（按文件 globs 自动挂载） |
| `.cursor/rules/frontend` | 前端 Rules（按文件 globs 自动挂载） |
| `.cursor/skills` | Agent Skills（每个 skill 一个目录，内含 `SKILL.md`） |

## 使用

复制 Rules 到目标项目：

```bash
mkdir -p /path/to/project/.cursor/rules
cp -a .cursor/rules/. /path/to/project/.cursor/rules/
```

或挂接整棵 Cursor 配置：

```bash
ln -s "$(pwd)/.cursor" /path/to/project/.cursor
```
