# Changelog

## 0.5.2 - 2026-12-12

- Turn `organize-scan` into a configuration-driven workspace audit with
  `findings`, `nextActions`, project groups, date-intake, stale work, storage
  zone and project-entry checks.
- Recognize `projects/<family>/<member>/` containers and keep member projects
  independently auditable.
- Flag project entry gaps and oversized or unrouted `AGENTS.md` files without
  rewriting historical projects.
- Use `_temp/inbox` as the default inbox and keep structural root zones valid
  even when an older `storageLayout` predates them.
- Deep-merge new default config fields into existing workspaces without
  overwriting live values.
- Compress `SKILL.md` into an entry/routing layer and leave detailed rules in
  `references/`.

## 0.5.1 - 2026-12-03

- Retire the root `outputs/`, `apps/`, and `inbox/` zones.
- Move projectless session work to `_temp/work/Daily/`; keep no root `work/`.
- Store deliverables under `projects/<name>/outputs/` and inactive material
  under `storage/archive/`.
- Treat host-created root date directories as intake-only and require same-day
  normalization into a project or `_temp/work/Daily/`.

## 0.5.0 - 2026-12-03

- Read `storageLayout.rootReserved` and `rootFiles` from workspace rules so
  registered root areas such as `work/`, `outputs/`, `apps/`, and `toast/`
  are not reported as strays.
- Degrade to a warning when `storageLayout` is invalid instead of breaking the
  read-only organize scan.
- Add `work/Daily`, `work/repos`, `work/archive`, `outputs/_archive`, and
  `apps` to the default skeleton and document the revised storage model.

## 0.4.1 - 2026-10-26

- Replace the fixed five-item environment check with action-scoped evidence.
- Stop running a full read-only diagnostic after initialization.
- Avoid hashing cleanup candidates during plan creation when the digest is not
  used by the trash transaction.
- Unify phase validation under one verification budget.

## 0.4.0 - 2026-10-26

- Add `organize-scan` for a single read-only inventory during `03`.
- Make project documentation repair demand-driven instead of applying it to all
  historical projects.
- Preserve private or runtime process data in a grouped high-risk recovery
  transaction instead of forcing it through low-risk automatic cleanup.
- Replace unconditional ten-step reference synchronization with targeted checks
  based on whether paths and project identity actually changed.

## 0.3.0 - 2026-10-26

- Add `archive-batch` for same-volume archival of legacy recovery batches that
  already carry manifests.
- Skip invalid legacy batches instead of restarting or hand-repairing the whole
  archive operation.
- Collapse repeated diagnostics, temporary helper compilation, transaction
  repair, and duplicate verification into one execution with one result check.

## 0.2.0 - 2026-10-26

- Add `quick-project` for explicit local and Git project adoption.
- Keep the full plan, hash, and rollback transaction for destructive or risky operations.
- Keep a concise project `AGENTS.md` while skipping empty `work/`/`outputs/` trees.
- Require collaboration leases only for actual overlap or handoffs.
- Use size and mtime validation for copies and staging; reserve SHA256 and extra backups for destructive, conflict, or release paths.
- Correct collaboration and diagnostic CLI examples.

## 0.1.0 - 2026-10-26

- First Codex-native release.
- Adds the initialization, optimize, tidy, and overview workflows.
- Adds standard-library diagnostics and rollbackable apply/rollback transactions.
- Adds project promotion, reference repair, cache recovery, memory curation, and automation templates.
- Adds Codex and Hanako shared-root leases, handoffs, conflict rules, and checkpoints.
- Establishes isolation from the original Hanako optimizer.

