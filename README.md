# .cursor

![Cursor](https://img.shields.io/badge/Cursor-Rules%20%26%20Skills-000000?logo=cursor&logoColor=white)

个人 Cursor Agent 的 rules / skills 配置仓库。仓库根目录即项目内的 `.cursor/`（同构），推荐以 **Git 子模块** 挂到各业务仓库。

> 仓库：[jiangbyte/.cursor](https://github.com/jiangbyte/.cursor)

## 目录

- [工程结构](#工程结构)
- [作为 Git 子模块使用](#作为-git-子模块使用)
- [日常维护](#日常维护)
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

## 作为 Git 子模块使用

### 新增到已有项目

在业务仓库根目录执行（路径必须是 `.cursor`，与 Cursor 约定一致）：

```bash
git submodule add git@github.com:jiangbyte/.cursor.git .cursor
git add .gitmodules .cursor
git commit -m "Add .cursor rules as submodule"
```

HTTPS：

```bash
git submodule add https://github.com/jiangbyte/.cursor.git .cursor
```

若项目里已有非空 `.cursor/`，先备份/移走本地内容再 `submodule add`，否则 Git 会拒绝。

### 克隆已带子模块的项目

```bash
git clone --recurse-submodules git@github.com:<org>/<repo>.git
```

已克隆但未拉子模块：

```bash
git submodule update --init --recursive
```

### 更新子模块到远端最新

在业务仓库根目录：

```bash
git submodule update --remote --merge .cursor
git add .cursor
git commit -m "Bump .cursor submodule"
```

或进入子模块再推送/拉取：

```bash
cd .cursor
git fetch origin
git checkout main
git pull --ff-only origin main
cd ..
git add .cursor
git commit -m "Bump .cursor submodule"
```

### 在子模块内改规则并回写

```bash
cd .cursor
# 编辑 rules/... 后
git add -A
git commit -m "Update rules"
git push origin HEAD
cd ..
git add .cursor
git commit -m "Bump .cursor submodule"
```

### 移除子模块（如需）

```bash
git submodule deinit -f .cursor
git rm -f .cursor
rm -rf .git/modules/.cursor
git commit -m "Remove .cursor submodule"
```

## 日常维护

| 场景 | 做法 |
| --- | --- |
| 新项目接入 | `git submodule add ... .cursor` |
| 同事克隆 | `git clone --recurse-submodules` 或 `submodule update --init` |
| 跟随规则升级 | `git submodule update --remote --merge .cursor` 后提交指针 |
| 只改业务代码 | 不要误改 `.cursor` 内文件；规则变更走子模块仓库 |

子模块记录的是**提交 SHA**。业务仓库提交的是指针 bump，不是 rules 文件内容本身。

## 规则分区

| 分区 | 路径 | 生效 | 说明 |
| --- | --- | --- | --- |
| 总览 | `rules/instructions.mdc` | 始终 | 分区说明与选用原则 |
| core | `rules/core/` | 始终 | 中文注释、改动范围与复用纪律 |
| backend | `rules/backend/` | 始终 | API、数据库、防御式、日志、写安全 |
| frontend | `rules/frontend/` | 始终 | TypeScript / Vue / React |
| security | `rules/security/` | 智能触发 | 并发、竞态、越权、渗透、常见 Web |
| skills | `skills/` | 按 skill | 每个 skill 一个目录，内含 `SKILL.md` |
