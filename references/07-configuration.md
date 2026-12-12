# 配置

## 文件

现场配置：`<root>/.optimize/codex-rules.json`

默认模板：`config/codex-rules.default.json`

初始化只补缺失字段，不覆盖现场值。修改规则时展示差异并经用户确认。Hanako 的 `.optimize/rules.json` 不读取、不覆盖。

## 字段

### schemaVersion

配置格式版本，目前为 1。

### root

默认治理根。应是绝对目录；不能是盘符根、用户主目录或 `$CODEX_HOME` 本体。

### projects

- `discovery`: 必须为 `native-project-list`。
- `managedRoots`: 上次运行观察到的项目路径；运行时由原生列表刷新。
- `slugStyle`: `english-kebab`。
- `scoreThreshold`: 默认 6。
- `crossDateThreshold`: 默认 2。
- `collaboration.enabled`: 开启跨 Agent 共享协议。
- `collaboration.protocol`: 默认指向 `.optimize/COLLABORATION.md`。
- `collaboration.coordinationDir`: 默认 `_temp/collaboration`。
- `collaboration.leaseMinutes`: 默认 30；范围 1–1440。
- `collaboration.sharedAgents`: 默认 `codex`、`hanako`。

### skeleton

默认目录列表。只补缺失，不删除已有结构。

### storageLayout

根目录准入和主动整理边界。`organize-scan` 读取 `rootReserved` 与
`rootFiles`，登记过的根项不会被报告为散件。

- `rootReserved`: 允许的根级目录名，如 `projects`、`storage`、`_temp`、`toast`。
- `rootFiles`: 允许的根级文件名，如 `AGENTS.md`、`.gitignore`、`README.md`。
- `work`: `_temp/work/Daily` 当前无项目工作，以及关闭天数。
- `outputs`: 关闭根级 outputs，项目交付写到 `projects/<name>/outputs/`。
- `storage`: `docs`、`backups`、`tools`、`archive` 四类长期资料。
- `temp`: `_temp/inbox`、回收批次模式与 manifest 要求。
- `dateIntake`: 根级 `YYYY-MM-DD/` 的收件口规则和允许的归位目标。
- `readOnlyHostDirectories`: 默认不整理、不移动的宿主目录。

### operation

- `planTtlMinutes`: 30
- `maxItemsPerBatch`: 100
- `maxBytesPerBatch`: 524288000
- `oversizedMB`: 50
- `checkpointKeep`: 20
- `trashRetentionDays`: 14
- `deepScanDefault`: false

### safety

- `protectCodexState`: true
- `followLinks`: false
- `automaticHighRisk`: false
- `hashBeforeMove`: false；普通同盘移动依赖原子重命名，跨盘后删源另行计算 SHA256
- `requireRegenerableEvidence`: true

### projects.groups 与 projects.entry

- `projects.groups`: 项目族容器名列表，例如 `["dsh", "hana"]`。容器本身不作为
  普通项目检查入口；成员项目分别扫描。
- `projects.entry.agentsMaxLines`: 项目 `AGENTS.md` 的行数上限，默认 100。
- `projects.entry.requireReadme`: 是否把缺少项目 `README.md` 报告为问题，默认 true。
- `projects.entry` 不控制自动写入；扫描只给 finding 和建议去向。

### storageLayout 的整理字段

- `rootReserved` / `rootFiles`: 根级保留目录和文件；脚本总会额外保护
  `projects/`、`storage/`、`_temp/`、`.optimize/` 等结构位。
- `forbidRootManifests`: 根级出现 `package.json`、`pyproject.toml` 等时报告。
- `forbidRootDatedDirectories`: 根级 `YYYY-MM-DD/` 作为收件口，不是正式存储。
- `work.dailyPattern` / `closeAfterDays`: 无项目会话路径与归档窗口。
- `work.temporaryReposPattern`: 短期 Git 下载和实验目录。
- `outputs.activeRoot` / `archiveAfterDays`: 项目交付物位置和归档窗口。
- `storage.allowedDirectories`: `storage/` 顶层允许目录。
- `temp.inbox`: 暂未分类文件的 inbox 路径，默认 `_temp/inbox`。
- `dateIntake.canonicalTargets`: 根级日期目录建议归位目标。
- `readOnlyHostDirectories`: 宿主运行资源，只报告不改动。

`organize-scan` 的 `findings` 会把上述规则转成问题；`nextActions` 只给建议，
不会自动移动文件。风险等级和字段含义见脚本输出与
[结构与会话](01-structure-and-sessions.md)。

### projectPromotion

- 权重与阈值
- `requireCrossDateForImplicit`: true
- `explicitProjectBypassesScore`: true
- `copyInUseOnly`: true
- `largeAssetPolicy`: `copy`

### restoration

- `trashDir`: `_temp/trash`
- `checkpointsDir`: `_temp/checkpoints`
- `plansDir`: `_temp/plans`
- `exportsDir`: `_temp/exports`

### textRewrite

- `enabled`: true
- `extensions`: text extension allowlist
- `protectedNames`: auth、配置、会话、数据库、凭据
- `maxBytes`: 文本文件的读取上限

## 根切换

1. 先创建新默认根混合骨架。
2. 检查新旧根路径冲突、同路径文件和空间。
3. 生成迁移计划，复制校验后软删旧内容。
4. 新规则写入新根的 `.optimize/codex-rules.json`。
5. 任何冲突都停止该批次并保留旧根。

配置格式不合法时拒绝执行写入动作，只保留只读诊断。缺失字段使用内嵌默认值，不静默重写现场配置。

