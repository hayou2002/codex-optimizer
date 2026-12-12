---
name: codex-optimizer
description: "优化大师（codex-optimizer）：治理 Codex 的默认工作根、项目目录、无项目会话、日期收件目录、已添加项目、Codex 主目录、规则、技能、自动化和生成记忆。当用户说“优化大师”“初始化工作区”“优化工作区”“整理工作区”“扫描清理”“整理记忆”“建立项目”“把任务升级成项目”，或要清理可再生缓存、迁移旧日期任务、修复路径引用、压缩经验和处理过期状态时使用。不用于单个项目代码开发、普通文档整理或与工作区治理无关的文件清理。"
metadata:
  short-description: 治理 Codex 工作区、项目目录、缓存、规则与记忆
  version: "0.5.2"
---

# Codex 优化大师

把 Codex 的清理与整理做成可回滚的文件事务：`projects/` 承接长期工作，
`_temp/work/Daily/` 承接无项目会话，根级 `YYYY-MM-DD/` 只是宿主收件口，
Codex 主目录中的认证、会话和运行状态受到严格保护。

只做工作区治理，不替代单个项目的业务开发。

## 动作菜单

用户只说“优化大师”或要求工作区治理但未指定动作时，展示：

```text
Codex 优化大师（codex-optimizer）—— 选一个动作

  01  初始化   建混合骨架 / 合并默认规则 / 注入工作约定 / 只读诊断
  02  优化     四板块扫描 / 风险分级 / 受控清理 / 项目升级
  03  整理     文件归位 / 入口体检 / 日期收口 / 知识整理
  ─────────────────────────────────────────────────────────
  00  功能     查看能做什么
```

用户回复编号或直接说动作名后执行对应动作。完成动作后回到菜单；只有用户明确
要求连续执行时才串联下一步。`01` 完成后只核对骨架、规则和注入块，不自动追加
全量诊断。

## 先选路径

| 用户说 | 走哪条 | 先读 |
|---|---|---|
| “快速把这个目录/仓库建成项目” | `quick-project` | [项目迁移](references/03-project-migration.md) |
| “清理缓存、迁移旧目录、删东西” | 02 完整计划 | [清理与回收](references/02-cleanup-and-recovery.md) |
| “整理一下工作区，看看哪里乱了” | 03 先跑 `organize-scan` | [结构与会话](references/01-structure-and-sessions.md) |
| “规则/AGENTS/初始化” | 01 初始化 | [配置](references/07-configuration.md) |
| “改记忆、压缩经验” | 原生记忆优先 | [知识与记忆](references/04-knowledge-and-memory.md) |
| “多 Agent 同时写同一个项目” | 先读协作协议 | [协作](references/08-collaboration.md) |

## 目录模型

```text
<root>/
├── projects/<name>/              # 长期项目，唯一主编辑位
│   ├── work/                     # 过程文件，有内容时创建
│   └── outputs/                  # 交付物，有内容时创建
├── _temp/work/Daily/YYYY-MM-DD/<task>/   # 无项目会话
├── _temp/repos/<name>/           # 短期 Git 分支/实验
├── _temp/inbox/                  # 暂未分类的少量文件
├── storage/docs|backups|tools|archive/   # 长期非活跃资料
├── .optimize/codex-rules.json    # Codex 现场规则
└── YYYY-MM-DD/<task>/            # 宿主收件口，当天归位后软删
```

- 根目录不建立 `work/`、`outputs/`、`apps/`、`inbox/`；项目交付物只写
  `projects/<name>/outputs/`。
- 根级 `YYYY-MM-DD/` 不是正式存储。Codex 自动生成后，当天转入项目或
  `_temp/work/Daily/`；我们不主动新建它。
- `toast/` 是宿主运行资源，默认只读。
- 项目族目录（如 `projects/dsh/`、`projects/hana/`）是容器，不是项目本身；
  成员项目在 `projects/<family>/<plugin>/` 下各自独立。
- 项目入口保持短：`README.md` 写目标、状态和入口；`source.md` 写来源；
  `AGENTS.md` 只放任务路由、命令、红线和高风险目录，接近 100 行就把细节移到
  `docs/`。

## 01 初始化

1. 用户提供自定义根时以该根为准；否则使用 `~/Desktop/OH-WorkSpace`。
2. 幂等创建目录骨架、`.optimize/codex-rules.json` 和
   `.optimize/COLLABORATION.md`；只补缺失字段，不覆盖现场值。
3. 预览并注入 `<!-- codex-optimizer:begin -->` 标记块到全局 `AGENTS.md`；
   写入前展示最终块，详细阈值留在配置和参考中。
4. 不自动创建 Scheduled task，不自动运行全量 `diagnose`，不清理、不迁移。
5. 完成后只核对骨架、规则、协作协议和标记块。

## 02 优化

严格使用：

```text
扫描 -> 分类 -> 方案 -> 风险分级 -> 确认 -> 执行 -> 一次验收
```

- `diagnose` 默认零写入；需要报告或计划时显式加 `--json` 或 `--plan`。
- `apply` 默认 dry-run；低风险缓存与临时项确认后可用 `--execute`。项目复制、
  引用改写、唯一源处理和目录软删属于高风险批次，执行前展示动作摘要。
- 同一目标不要连续运行 `diagnose`、`apply --help`、临时脚本和多轮目录统计。
  计划已经保证边界与元数据时，执行后只核对状态、动作数量、目标存在性。
- 同一路径只保留当前可用版本；优先采用项目主版本。日期材料是否“在用”取自
  实际文件访问和用户明确声明，不以 mtime 单独作因果判断。
- 只有存在 lockfile、构建清单或显式可再生规则等重建证据时，缓存才可自动回收。
- 搜索默认根、当前项目、`AGENTS.md`、skills、rules 和自动化中的关键引用；
  命中引用的文件不自动清理。
- Codex 主目录保护清单见 [清理与回收](references/02-cleanup-and-recovery.md)。

## 03 整理

入口是一次只读盘点，不是批量修补历史项目：

```powershell
python scripts/codex_optimizer.py organize-scan --root "<root>"
```

先读 `findings` 和 `nextActions`，再看三档分组。命令一次返回：

- 未登记的根级散件、建议去向和风险级别；
- 项目、项目族容器、入口文件状态、`AGENTS.md` 体量和任务路由提示；
- 根级日期收件口、`_temp/work/Daily/` 过期项、临时仓库、inbox 积压；
- 项目内浏览器 profile、缓存、运行数据库和超大项；
- `storage/` 越界目录和配置告警。

处理顺序：

1. `high` 先处理：被引用的运行态数据、浏览器 profile、缓存和数据库只移动不硬删；
   `medium` 是缺入口、日期收件口或 `AGENTS.md` 过重；`low` 是过期日工作、
   临时仓库和待整理 inbox。
2. 根级日期目录当天归位到项目或 `_temp/work/Daily/`；原目录再按恢复事务软删。
3. 项目缺 `README.md` 时补入口；是否补 `source.md`/`AGENTS.md` 按项目是否长期维护、
   是否共享、是否复杂决定，不批量改造全部历史项目。
4. 项目族目录只做容器，不要求 `README.md`；成员项目分别体检。
5. 浏览器 profile、登录数据和运行数据库整组进入项目内 `_temp/trash/<batch>` 或
   治理根恢复区，坏路径和占用项跳过，不硬删。
6. 一次 `organize-scan` 已经取得的路径、大小和入口状态，不重复扫描。没有可执行
   动作时一句话说明并结束。

快速归位直接用 `quick-project`，补齐 `README.md` 和 `source.md`；目标已存在就停止，
不覆盖。`--move` 只在用户明确要求搬走来源时使用。

细节见 [结构与会话](references/01-structure-and-sessions.md) 和
[项目迁移](references/03-project-migration.md)。

## 知识

- 原生 `/memories` 和设置优先；记忆用于召回和经验，不是持久规范的唯一来源。
- 严格低风险的完全重复项合并、格式修复可自动执行，并保留恢复记录；压缩、
  语义合并、冲突处理、删除先展示差异并确认。
- 现场可验证事实优先。无法确定时保留双方并标记待裁决。
- 记忆文件可能被后台重写；发现 hash 变化时报告，不静默覆盖。

## CLI

```powershell
$cli = "$env:USERPROFILE\.codex\skills\codex-optimizer\scripts\codex_optimizer.py"
python $cli diagnose --help
python $cli organize-scan --root "<root>"
python $cli quick-project --root "<root>" --source "<dir>" --slug "<name>"
python $cli apply --plan "<plan.json>" --root "<root>" --execute
python $cli rollback --root "<root>" --batch-id "<batch>"
```

- `organize-scan`：只读整理盘点，返回 `findings`、`nextActions`、项目族、
  日期收件口、过期日工作、inbox 和项目过程数据。
- `diagnose`：只读扫描；可生成 JSON 报告或清理计划。
- `quick-project`：显式来源的快速复制、移动或 Git 克隆。
- `apply` / `rollback` / `purge`：计划、恢复和低风险回收。
- `init`、`agents-preview`、`agents-inject`、`shared-agents-*`：
  骨架、全局规则和共享根规则。
- `archive-batch`：同盘归档已带 manifest 的旧恢复批次；坏批次进入 `skipped`。

默认诊断是限量元数据扫描；`truncated: true` 表示只完成了预算内统计。需要更深
元数据审计时显式加 `--deep`，这不会扩大写入或自动清理权限。

## 安全底线

- 永不因年龄或名称直接删除；必须证明可再生且没有关键引用。
- 永不自动清理认证、配置、会话、历史会话、记忆、数据库/WAL、插件、skills、
  rules、MCP 凭据、密钥、`.env`、唯一源或运行态数据。
- 删除先进入 `_temp/trash/<batch>` 并写完整 JSONL manifest。14 天到期只自动
  清空安全类；高风险项继续保留。
- 跨盘复制先校验 SHA256 再移除源；默认不跟随符号链接、junction 或 reparse point。
- 不修改或删除原 Hanako 安装 `~/.hanako/skills/hana-optimizer`。
- 共享项目仅按租约协作；另一 Agent 仍持有有效租约时停止写入并报告。

## 参考

- [结构与会话](references/01-structure-and-sessions.md)
- [清理与回收](references/02-cleanup-and-recovery.md)
- [项目迁移](references/03-project-migration.md)
- [知识与记忆](references/04-knowledge-and-memory.md)
- [自动化](references/05-automation.md)
- [通道与工具](references/06-channels-and-tools.md)
- [配置参考](references/07-configuration.md)
- [多 Agent 协作](references/08-collaboration.md)
