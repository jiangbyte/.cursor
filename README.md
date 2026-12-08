# .cursor

![Cursor](https://img.shields.io/badge/Cursor-Rules%20%26%20Skills-000000?logo=cursor&logoColor=white)

个人 Cursor Agent 的 rules / skills 配置仓库。仓库根目录即项目内的 `.cursor/`（同构），推荐以 **Git 子模块** 挂到各业务仓库。

> 仓库：[jiangbyte/.cursor](https://github.com/jiangbyte/.cursor)

## 目录

- [工程结构](#工程结构)
- [安装与更新](#安装与更新)
- [规则分区](#规则分区)

## 工程结构

```
.cursor/                 # 本仓库根 = 目标项目的 .cursor/
├── rules/
│   ├── instructions.mdc # 总览（alwaysApply）
│   ├── core/            # 核心：注释、改动纪律（始终应用）
│   ├── backend/         # 后端：API、DDL/查询/写入、防御式、日志、写安全（始终应用）
│   ├── frontend/        # 前端：TypeScript、Vue、React（始终应用）
│   └── security/        # 安全：并发/竞态/越权/渗透/Web（智能触发）
└── skills/              # Agent Skills（*/SKILL.md，按需添加）
```

挂载后目标项目形如：

```
your-project/
├── .gitmodules
├── .cursor/             # 子模块 → jiangbyte/.cursor
│   ├── rules/
│   └── skills/
└── ...
```

## 安装与更新

### 新项目安装

在业务仓库根目录执行（路径必须是 `.cursor`，与 Cursor 约定一致）：

```bash
git submodule add git@github.com:jiangbyte/.cursor.git .cursor
```

HTTPS：

```bash
git submodule add https://github.com/jiangbyte/.cursor.git .cursor
```

若项目里已有非空 `.cursor/`，先备份/移走本地内容再 `submodule add`，否则 Git 会拒绝。

### 已有项目拉取

```bash
git submodule update --init --recursive .cursor
```

### 更新

在业务仓库根目录：

```bash
git submodule update --remote --merge .cursor
```

父仓库是否提交 `.gitmodules` 和子模块指针，按各项目自己的 Git 工作流处理。

## 规则分区

| 分区 | 路径 | 生效 | 说明 |
| --- | --- | --- | --- |
| 总览 | `rules/instructions.mdc` | 始终 | 分区说明与选用原则 |
| core | `rules/core/` | 始终 | 中文注释、改动范围与复用纪律 |
| backend | `rules/backend/` | 始终 | API、数据库、防御式、日志、写安全 |
| frontend | `rules/frontend/` | 始终 | TypeScript / Vue / React |
| security | `rules/security/` | 智能触发 | 并发、竞态、越权、渗透、常见 Web |
| skills | `skills/` | 按 skill | 每个 skill 一个目录，内含 `SKILL.md` |
