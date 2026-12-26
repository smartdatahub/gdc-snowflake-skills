---
name: geo-data-connector
description: SQL procedures, ingested data schema, and geospatial query patterns for the Geo Data Connector (GDC) CoCo Skill — Snowflake Native App. Use when questions mention GDC, Geo Data Connector, or GDC_CONFIG, GDC_TASK, GDC_CONNECTION, GDC_DISCOVER procedures.
tools:
  - snowflake_execute
  - snowflake_sql_execute
metadata:
  author: smartdatahub
  version: "1.8.0"
---

# Geo Data Connector — CoCo Skill

Geo Data Connector provides four compound SQL procedures for managing geospatial data ingestion programmatically. These procedures are available with the **paid edition** only.

## Editions

Geo Data Connector is installed from the Snowflake Marketplace in two editions. This skill and the SQL procedures below require the **paid edition**. On the **Free edition**, these procedures are not installed — attempting to call them will result in a "procedure not found" or "not authorized" error.

If a user reports that a procedure call is failing with "unknown procedure", "not found", or a privilege error on `SETUP.GDC_TASK` / `GDC_CONFIG` / `GDC_CONNECTION` / `GDC_DISCOVER`, the most likely cause is that the Free edition is installed. In that case:

1. Confirm by asking the user to check **Settings** in the Geo Data Connector application — the **Ingestion row limit** field shows "10,000 rows" on the Free edition and "Unlimited" on the paid edition.
2. Explain that the SQL procedures are not available on the Free edition.
3. Direct the user to use the Geo Data Connector application directly for discovery, ingestion, and task management.
4. If they need the SQL procedures, advise them to upgrade to the paid edition via the Snowflake Marketplace.

Do **not** retry the procedure call or suggest workarounds — the procedures are not present on the Free edition and no SQL workaround exists.

The Free edition also differs in these ways (relevant to user questions, not to procedure behavior):
- Ingestion tasks: up to 10 active tasks
- Rows per ingestion run: up to 10,000 (datasets over this limit, or with unknown row counts, cannot be ingested). For a **scoped subscription** (one limited to a smaller geographic area and/or a coarser resolution — see "Scoped subscriptions" under `GDC_TASK` below), this limit is checked against the scoped subset's estimated size, not the dataset's total row count.
- Scoped subscriptions: up to 3 per dataset on the Free edition; each scoped subscription also counts toward the 10-active-task limit above.
- Ingestion runs per day: up to 10 (resets at midnight UTC; skipped runs show status SKIPPED). Runs that start and then fail count too, and deleting an ingestion task does not give its runs back for the day
- Ingestion schedule: On-demand only (Daily, Weekly, Monthly are not available)
- Authenticated connections: not available

All procedures live in the `SETUP` schema of the Geo Data Connector app database. The app database name varies per installation (e.g., SDH_GEO_DATA_CONNECTOR, MY_GDC_APP) — it is unknown until you detect or ask for it. **Calling any procedure without the correct database context WILL FAIL.**

## MANDATORY: Set Database Context Before ANY Procedure Call

**You MUST know the GDC app database name before calling ANY procedure. If the database name has not been established in this conversation, you MUST either auto-detect it or ASK the user — do NOT guess, do NOT attempt calls without it, do NOT skip this step.** The database name is chosen by the consumer at install time and cannot be predicted.

**If the user tells you which database to use** (e.g., "use MY_GDC_APP"), store that name and use it as the fully-qualified prefix for all procedure calls (e.g., `CALL MY_GDC_APP.SETUP.GDC_TASK(...)`). Use the **exact text the user provided** — do NOT interpret, map, or fuzzy-match their input to other database names.

**Otherwise, auto-detect** by running:

```sql
SHOW APPLICATIONS;
SELECT "name", "source", "version"
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
WHERE "source" LIKE 'SDH_GDC_APP_PKG%';
```

Then follow this logic:

1. **One result:** Store the `"name"` value and use it as the fully-qualified prefix for all procedure calls (e.g., `CALL <name>.SETUP.GDC_TASK(...)`). Proceed.
2. **Multiple results:** List all results and ask the user which one to use. **STOP here and wait for the user's response.** Do NOT pick one yourself. Only after the user responds, use the **exact text the user provided** as the database prefix — do NOT interpret, map, or fuzzy-match their response to the auto-detected list. The user may provide a database name that is not in the list (e.g., a dev/test database) — use it as-is.
3. **No results:** Tell the user no Geo Data Connector installation was found. **STOP here and ask the user for the database name.** Do NOT guess or proceed without it.

**NEVER execute a `CALL` statement against a `SETUP.*` procedure until you have confirmed the database name — either from the user or from a single auto-detect result. NEVER skip this step.** Even if you think you know the database name from a previous conversation, run the detection query to verify. Always use the database name as a fully-qualified prefix — do NOT rely on `USE DATABASE` persisting across tool calls.

### Calling Convention

**Always use fully-qualified names** to avoid database context issues. `USE DATABASE` does NOT persist across separate SQL tool calls — each call runs in its own session. Fully-qualified names work reliably every time:

```sql
CALL <gdc_app_database>.SETUP.<procedure>('<action>', <params>);
-- Example: CALL SDH_GEO_DATA_CONNECTOR.SETUP.GDC_TASK('list', NULL);
```

> **Note:** SQL examples below use `SETUP.<procedure>` for brevity. In practice, always prefix with the database name: `<gdc_app_database>.SETUP.<procedure>`.

- `action` is a STRING identifying the operation.
- `params` is a VARIANT (JSON object) with action-specific parameters, or NULL when none are needed.
- Every call returns a JSON string: `{"ok": true, "action": "...", "data": {...}, "error": null}`.
- Use `PARSE_JSON()` to extract fields from the result.

### Available Procedures

There are exactly **four** procedures. No other procedures exist — do NOT call any procedure not listed here:

| Procedure | Purpose |
|-----------|---------|
| `GDC_CONFIG` | Application configuration and settings |
| `GDC_CONNECTION` | Saved data source connections |
| `GDC_TASK` | Task lifecycle, status, run history, and table info |
| `GDC_DISCOVER` | Data source discovery and search |

### Output Format

All procedures support an optional third `format` parameter for tabular output:

| Call | Returns |
|------|---------|
| `CALL SETUP.GDC_TASK('list', NULL)` | JSON string |
| `CALL SETUP.GDC_TASK('list', NULL, 'table')` | Result set (tabular) |

**Always use the JSON format (2-arg) by default.** JSON is reliable across all procedures and easy to parse programmatically. Only use the table format (3-arg with `'table'`) when the user explicitly requests tabular output.

`sortorder` (where applicable): valid values are `asc` (default) or `desc`.

If `page`, `length`, `sortorder` or `sortkey` cannot be used, the procedure answers `INVALID_PARAMETER`; correct the value and call again.

### Task Names

Task names are auto-generated hashes (e.g., `INGESTION_d29a11586bc041a42c7225f06f275e58`). You cannot guess or construct them. Always obtain task names from:
- `GDC_TASK('list', ...)` — returns `TASK_NAME` column
- `GDC_TASK('create', ...)` — returns `name` in the response data
- `GDC_TASK('get', ...)` — lookup by `name` or by `url`, `type`, and `dataset`

A task name can also be given to `GDC_DISCOVER('navigate', ...)` as `task_name` to browse the data source of that task.

## GDC_CONFIG — Application Configuration

Role: APP_ADMIN

| Action | Parameters | Description |
|--------|-----------|-------------|
| `list_settings` | none | List user-facing configuration settings |
| `get_setting` | `key` | Get a specific setting by key |
| `set_setting` | `key`, `value` | Create or update a setting |
| `get_warehouse_status` | none | Check whether the warehouse is available (returns `{available: bool}`) |
| `get_eai_status` | none | Check whether External Access Integration is configured (returns `{configured: bool}`) |
| `get_auto_suspend_status` | none | Check auto-suspend configuration |

Readable settings: `ingestion-database`, `notification-email`, `notify-task-success`, `notify-task-failure`, `notify-idle-warning`, `notify-auto-suspend`, `notify-idle-hours`, `auto-suspend-enabled`, `auto-suspend-timeout`, `app-edition`, `app-version`, `instance-id`. Of these, `app-edition`, `app-version`, and `instance-id` are read-only and cannot be changed via `set_setting`.

```sql
CALL SETUP.GDC_CONFIG('list_settings', NULL);
CALL SETUP.GDC_CONFIG('get_setting', PARSE_JSON('{"key": "ingestion-database"}'));
CALL SETUP.GDC_CONFIG('set_setting', PARSE_JSON('{"key": "ingestion-database", "value": "MY_GDC_DATA"}'));
SELECT PARSE_JSON(SETUP.GDC_CONFIG('get_warehouse_status', NULL)):data:available::BOOLEAN;
```

## GDC_CONNECTION — Saved Connections

Role: APP_USER

| Action | Parameters | Description |
|--------|-----------|-------------|
| `count` | none | Count saved connections |
| `list` | `page`, `length`, `sortkey`, `sortorder` | List connections with pagination. Valid `sortkey` values: `URI`, `TYPE`, `NAME_SERVICE`, `NAME`, `DATASET_COUNT`, `ACCESSED`, `CREATED`, `MODIFIED`. Default: `NAME`. |
| `upsert` | `uri`, `type`, `name_service`, `description`, `dataset_count`, `auth_method`, `auth_username`, `auth_password` | Create or update a connection. `auth_method`: `none` (default) or `basic`. `auth_username`/`auth_password` are write-only (stored encrypted, never returned by `list`). |
| `delete` | `uri` | Delete a connection |

```sql
CALL SETUP.GDC_CONNECTION('count', NULL);
CALL SETUP.GDC_CONNECTION('list', PARSE_JSON('{"page": 1, "length": 10}'));
CALL SETUP.GDC_CONNECTION('upsert', PARSE_JSON('{"uri": "https://geo.example.com/wfs", "type": "WFS", "name_service": "Example WFS"}'));
-- Connection with authentication (API key or username/password)
-- auth_method "basic" covers both API key and password-based authentication
CALL SETUP.GDC_CONNECTION('upsert', PARSE_JSON('{"uri": "https://geo.example.com/wfs", "type": "WFS", "name_service": "Example Authenticated WFS", "auth_method": "basic", "auth_username": "your-api-key"}'));
CALL SETUP.GDC_CONNECTION('delete', PARSE_JSON('{"uri": "https://geo.example.com/wfs"}'));
```

**Authenticated Connections**
- **Remove credentials:** call `upsert` with `auth_method: 'none'` — this clears stored credentials and reverts the connection to unauthenticated.
- **Partial update:** omit `auth_username` and/or `auth_password` from `upsert` to keep the current stored values unchanged.
- **Free edition restriction:** connections with `auth_method: 'basic'` are rejected with error code `FREE_TIER_RESTRICTED` on the Free edition. Authenticated connections require the paid edition.
- **`list` response:** returns `AUTH_METHOD` only — stored credentials are never returned (write-only storage).

## GDC_TASK — Task Lifecycle and Information

Role: APP_USER. Requires External Access Integration.

Where an action takes a task `name`, use a name returned by the `list` action; any other value is refused with `INVALID_PARAMETER`.

### Task Lifecycle Actions

| Action | Parameters | Description |
|--------|-----------|-------------|
| `create` | `url` (or `source_id` and `dataset_id` from a search result), `type`, `dataset`, `schedule` (optional — omit for On-demand), `scope` (optional — geographic area and/or resolution), `rescope_origin` (optional, only with `scope` — name of the enabled task to replace) | Create an ingestion task. Omitting `schedule` creates an On-demand task that runs once immediately. Returns `{"name": "INGESTION_...", "enabled": true}`; a scoped create additionally returns `scope_hash` and `effective_estimate`, and a re-scope create returns `rescope_pause_status`. |
| `delete` | `name` OR (`url`, `type`, `dataset`) | Delete a task |
| `suspend` | `name` | Suspend a scheduled task |
| `resume` | `name`, `schedule` (optional) | Resume a suspended task. Resuming does not start an immediate run — the next run occurs at the schedule's next regular time |
| `set_schedule` | `name`, `schedule` | Change a task's schedule. Changing a schedule does not start an immediate run — the next run occurs at the new schedule's next regular time |
| `unset_schedule` | `name` | Remove a task's schedule |
| `execute` | `name` | Run a task immediately. Running a suspended task runs it once and leaves it suspended (its schedule is not restarted); if that run fails, it is not retried automatically and the task shows FAILED (an on-demand task is still retried within minutes). A task that is no longer set up is switched off instead: its status is INACTIVE and `STATUS_NOTE` says it is no longer set up and no ingestion run was started; `resume` it to try again, and if that does not work, delete the task and create it again |

**Parameter names for `create`:** `url` (data source URL; alternatively `source_id` and `dataset_id` exactly as a search result or a discovery item returns them, in which case `url` is left out), `type` (service type, e.g. `WFS`), `dataset` (dataset name within the service), `scope` (optional — an object limiting the ingestion to a geographic area and/or a coarser resolution; see Scoped subscriptions below), `rescope_origin` (optional — see Re-scoping below).

**Scoped subscriptions.** Geo Data Connector also supports *scoped* ingestion — limiting a subscription to a smaller geographic area and/or a coarser resolution, useful for datasets too large to ingest in full or that exceed the Free edition's row limit (see the free-tier rules above). Scoped ingestion is currently available for coverage-type (WCS, OGC API Coverages), image-type (WMS, OGC API Maps), tile (OGC API Tiles vector tiles; WMTS and OGC API Tiles map tiles on geographic latitude/longitude tile grids), and vector-type (WFS, OGC API Features) data sources; other data source types report that scoped ingestion is not yet available for them, with support for further types planned. `GDC_TASK('create', ...)` accepts an optional `scope` parameter: an object with a geographic area (west/south/east/north boundaries in WGS 84 longitude/latitude) and, for some data source types, a resolution setting — for example `{"scope": {"bbox": {"west": 12.3, "south": 55.5, "east": 12.6, "north": 55.8}}}`. The size of the scoped subset is checked when the task is created: if the selected area or resolution cannot be scoped, the create is rejected with an explanatory message — some sources cannot be scoped because of their source type or tile grid, and on the Free edition a scope that still exceeds the row limit is rejected with the estimated size. Scoped subscriptions created in the Geo Data Connector application or through the web API also appear in `GDC_TASK('list', ...)` and `GDC_TASK('get', ...)` results alongside regular tasks, identified by their scoped dataset name. A scoped subscription is immutable once created — re-scoping means creating a new subscription with a different area and/or resolution. **Re-scoping.** To replace an existing enabled task with a re-scoped one in a single step, pass `rescope_origin` (the existing task's name) together with `scope` on `create`: the new task is created and the previous task is paused automatically. The create response then includes `rescope_pause_status`: `"paused"` when the previous task was paused, or `"failed"` when it could not be paused — in that case disable the previous task manually (`suspend`). The new task is never affected by a pause failure. `rescope_origin` is valid only together with `scope` and must name an existing enabled ingestion task. If a scoped subscription's selected area turns out to contain no data (for example, it covers only cells the dataset has no values for), the run completes as skipped with an explanatory reason — not as a failure — and the task stays enabled; to get data, create a new subscription with a different area, or ingest the full dataset.

**`delete` accepts either:** `name` alone, OR all three source identifiers (`url`, `type`, `dataset`).

Valid `type` values: `WFS`, `WMS`, `WMTS`, `WCS`, `OGC API Features`, `OGC API Tiles`, `OGC API Maps`, `OGC API Coverages`. Must match what discovery returns (case-sensitive).

Valid `schedule` values: `On-demand`, `Daily`, `Weekly`, or `Monthly` (case-insensitive). `On-demand` is the default — omitting `schedule` creates an On-demand task. On-demand tasks run once immediately on creation; use the `execute` action to run them again. On-demand tasks have no recurring schedule so `NEXT_RUN` is always "N/A".

A bare create with only `url`, `type`, and `dataset` is valid and creates an On-demand task that runs immediately:

```sql
-- Bare create (no schedule) → On-demand task, runs immediately (recommended for AI agents)
CALL SETUP.GDC_TASK('create', PARSE_JSON('{"url": "https://geo.example.com/wfs", "type": "WFS", "dataset": "protected_areas"}'));
-- Response: {"ok": true, "action": "create", "data": {"name": "INGESTION_d29a11586bc041a42c7225f06f275e58", "enabled": true}}
-- SAVE the returned name — you need it for all subsequent operations on this task.

-- Create an on-demand ingestion task (explicit schedule; same as bare create)
CALL SETUP.GDC_TASK('create', PARSE_JSON('{"url": "https://geo.example.com/wfs", "type": "WFS", "dataset": "protected_areas", "schedule": "On-demand"}'));
-- Response: {"ok": true, "action": "create", "data": {"name": "INGESTION_d29a11586bc041a42c7225f06f275e58", "enabled": true}}
-- SAVE the returned name — you need it for all subsequent operations on this task.

-- Create a daily ingestion task
CALL SETUP.GDC_TASK('create', PARSE_JSON('{"url": "https://geo.example.com/wfs", "type": "WFS", "dataset": "protected_areas", "schedule": "Daily"}'));
-- Response: {"ok": true, "action": "create", "data": {"name": "INGESTION_d29a11586bc041a42c7225f06f275e58", "enabled": true}}
-- SAVE the returned name — you need it for all subsequent operations on this task.
```

`create` always returns the task's final outcome directly — it does not return a temporary or in-progress state, and you never need to poll or re-check after a `create` call to see whether it finished.

`create` can also return `{"ok": false, "error": {"code": "...", "message": "..."}}` if the ingestion task could not be fully set up — a task record is still created (disabled, status FAILED) so you can inspect it via `get`/`list`, but no data will be retrieved until the underlying issue is resolved. Delete and recreate the task, or resume it once the issue clears:

```sql
CALL SETUP.GDC_TASK('create', PARSE_JSON('{"url": "https://geo.example.com/wfs", "type": "WFS", "dataset": "protected_areas", "schedule": "Daily"}'));
-- Response: {"ok": false, "action": "create", "data": {"name": "INGESTION_d29a11586bc041a42c7225f06f275e58", "enabled": false}, "error": {"code": null, "message": "The Connector could not reach the data service. The ingestion task was created but is disabled — you can enable it once the service is available."}}

-- Run a task now
CALL SETUP.GDC_TASK('execute', PARSE_JSON('{"name": "INGESTION_d29a11586bc041a42c7225f06f275e58"}'));

-- Suspend a task
CALL SETUP.GDC_TASK('suspend', PARSE_JSON('{"name": "INGESTION_d29a11586bc041a42c7225f06f275e58"}'));

-- Delete by name
CALL SETUP.GDC_TASK('delete', PARSE_JSON('{"name": "INGESTION_d29a11586bc041a42c7225f06f275e58"}'));

-- Delete by source identifiers
CALL SETUP.GDC_TASK('delete', PARSE_JSON('{"url": "https://geo.example.com/wfs", "type": "WFS", "dataset": "protected_areas"}'));
```

**Tasks that show `PROVISIONING`.** Ingestion tasks can also be created directly from the Geo Data Connector user interface, not only via `GDC_TASK('create', ...)`. A task created that way may briefly show status `PROVISIONING` ("being set up") on `list`/`get` while the Connector finishes preparing it, and can end up as `CREATE_FAILED` ("setup failed") or `CREATE_REJECTED` ("not created") if setup did not succeed — see the status table below. A SQL `create` call returns its final outcome directly and you do not need to poll it; while it is still running, another session listing tasks may see the task as `PROVISIONING`. If a `create` could not finish cleanly, the task stays in that state for up to about an hour (its `STATUS_NOTE` says so) and is then marked as failed (`CREATE_FAILED`); you can then delete it and create it again. If `create` is called for a task that is currently being set up, it is rejected immediately with `{"ok": false, "error": {"code": "TASK_PROVISIONING", "message": "This ingestion task is still being set up — try again shortly."}}` rather than starting a second, conflicting setup — try again once the existing setup finishes. If the task could not finish setting up cleanly, the message instead says it will be marked as failed within about an hour and that you can then delete it and create it again.

**A task for this dataset already exists.** The Connector does not create a second ingestion task for a dataset that already has one, even when the service address is written a little differently (for example with or without extra text at the end of the address). If a task for the same data source, type and dataset exists, `create` returns `{"ok": false, "error": {"code": "TASK_ALREADY_EXISTS", "message": "An ingestion task already exists for this dataset (task INGESTION_...). No new task was created — use the existing task, or delete it first to re-create it."}}` and creates nothing. Tell the user the task already exists, give them the task name from the message, and offer to use that task or to delete it and create it again. For a task limited to an area the message says "for this dataset and area", and only a task for the same area counts. Creating again with exactly the same address as before is not affected. If the Connector cannot check for an existing task at that moment, `create` returns `INTERNAL_ERROR` asking the user to try again and creates nothing; it is safe to retry.

**A refused `create` can say what to do next.** When a `create` for a task limited to an area is refused because the size of the dataset could not be verified, the answer's `error` can carry a `details` object next to `code` and `message`, for example `"details": {"create_reject_next_step": "retry_after_wait", "retry_after_seconds": 120}`. `create_reject_next_step` is one of `retry_after_wait`, `retry_after_cooldown`, `retry_once`, `change_request` or `do_not_retry`; `retry_after_seconds` is present only for the first two. A refusal without `details` looks exactly as before: follow its `message`. What to do for each value is in "What to do after a refused create", under "Ingestion Task Statuses".

`resume`, `suspend`, `delete`, `set_schedule`, and `unset_schedule` can also
return `{"ok": false, "error": {"code": "...", "message": "..."}}` (or, for
`resume`, `{"ok": true, "data": {"enabled": false}, "error": {...}}`) when
the data service could not be reached to confirm the change:

- **`resume` failure:** the task stays disabled (status FAILED), and
  `STATUS_NOTE`/`ERROR_MESSAGE` on the next `list`/`get` explains why. Try
  `resume` again once the data service is reachable.
- **`execute` or `resume` could not complete:** if a manual run or a resume could not start, the task may be shown as suspended (`ENABLED` false, status `INACTIVE`) with its schedule stopped — this is the true state. Use `resume` to turn it back on.
- **`resume` on a task without a schedule:** the task is not resumed and the
  call returns `NO_SCHEDULE`; set a schedule first with `set_schedule`, then
  `resume`.
- **`delete` failure:** the task is **not deleted** when the data service
  could not be reached or did not accept the removal; it is kept so you
  can retry — call `delete` again. The task is normally suspended meanwhile;
  check its state with `get` and `resume` it if you want to keep running it.
- **`delete` declined while a run is finishing:** if the task is still
  finishing its current run, the call returns `{"ok": false, "error": {"code": "TASK_RUN_FINISHING", ...}}` and the task is **not deleted**. This is temporary: wait a short while (not immediately) and call `delete` again, and stop after a few tries.
- **`suspend`/`set_schedule`/`unset_schedule` failure:** the change still
  applies within the Connector itself; retry if the response includes an
  `error` (also when the data service did not accept the change).
- **`suspend`/`resume`/`set_schedule`/`unset_schedule`/`execute` on a task that is still being set up, or whose setup failed or was rejected:** these actions are not available while a task shows status `PROVISIONING`, `CREATE_FAILED`, or `CREATE_REJECTED` — the call returns `{"ok": false, "error": {...}}` explaining that the task is not ready for that action. `delete` remains available for `CREATE_FAILED`/`CREATE_REJECTED` tasks (but not while still `PROVISIONING` — try again shortly). Deleting a task that was not created removes only that task; other tasks for the same dataset are not affected.

**After successful task creation:** Confirm the task was created with its name, schedule, and enabled status. Then ask: "Would you like me to monitor the ingestion progress?" Do NOT ask "Would you like me to run it now?" — a created task with any schedule (including On-demand) is already enabled and its first ingestion run starts automatically on creation. The `execute` action should only be offered when the user explicitly asks to run again, when resuming a suspended task, or when re-ingesting to refresh existing data. Running a suspended task executes it once and keeps it suspended — use `resume` to turn its schedule back on.

**Workflow for suspend/resume/delete:** Call `GDC_TASK('list', ...)` first to get the task's `TASK_NAME`, then pass it to the lifecycle action.

### Task Information Actions (Read-Only)

| Action | Parameters | Description |
|--------|-----------|-------------|
| `count` | none | Count ingestion tasks |
| `list` | `page`, `length`, `sortkey`, `sortorder`, `filter`, `status`, `enabled` | List tasks with pagination. Valid `sortkey` values: `TASK_NAME`, `SOURCE_TYPE`, `DATA_SOURCE`, `DATASET`, `TARGET_TABLE`, `STATUS`, `NEXT_RUN`, `ENABLED`, `SCHEDULE`, `CREATED`, `LAST_RUN`. Default: `TASK_NAME`. Optional `filter`: exact task name (case-insensitive). Optional `status`: `SUCCESS`, `FAILED`, `RETRYING`, `IN PROGRESS`, `SKIPPED`, `INACTIVE`, `PROVISIONING`, `CREATE_FAILED`, `CREATE_REJECTED` (`PROVISIONING` and `CREATE_FAILED` can also be seen for a task created with `create`, and `CREATE_REJECTED` for a task re-created with `create` after it failed while another task for the same dataset exists — see the status table below). Optional `enabled`: `true` or `false`. |
| `get` | `name` OR (`url`, `type`, `dataset`) | Get a single task (same columns as `list`). Does NOT include run history. |
| `runs` | `name` | Get **ingestion run history** — timestamps, status (succeeded/failed), duration. Use this when the user asks about task runs, ingestion status, or when the last ingestion happened. |
| `table_info` | `name` | Describe the ingested table (columns, row count, sample) |
| `metadata` | `name` | Get raster metadata (WMS, WMTS, WCS, OGC API Maps, OGC API Coverages) |
| `stage_file_info` | `name` | Get staged image file info (WMS, WMTS) |

**When the user asks about a task, call both `get` and `runs`** to show the full picture (configuration + execution history).

**`list`/`get` response columns:** `TASK_NAME`, `SOURCE_TYPE`, `DATA_SOURCE`, `DATASET`, `TARGET_TABLE`, `STATUS`, `STATUS_NOTE`, `NEXT_RUN`, `LAST_RUN`, `CREATED`, `ENABLED`, `SCHEDULE` — plus, on scoped tasks only: `SCOPE` (the geographic area requested for the task; once the task is set up, the area the Connector applies, which can be smaller than the area requested), `SCOPE_HASH` (on a task that was set up, the scope's identity; the ingested table name carries a matching suffix so multiple scopes of the same dataset land in distinct tables), and `EFFECTIVE_ESTIMATE` (the size estimate frozen when the subscription was created). A task that was not created (`CREATE_FAILED` / `CREATE_REJECTED`) shows `SCOPE` only, the area that was requested. Every row also carries `TASK_SOURCE_TYPE_CHECK` (see below). A `CREATE_REJECTED` row can also carry `CREATE_REJECT_NEXT_STEP` (see "What to do after a refused create" below); every other row leaves that key out.

- `DATA_SOURCE`: The title of the data source. When no title is available it shows the provider name, and when that is not available either, the dataset name.
- `STATUS`: One of `SUCCESS`, `FAILED`, `RETRYING`, `IN PROGRESS`, `SKIPPED`, `INACTIVE`, `PROVISIONING`, `CREATE_FAILED`, or `CREATE_REJECTED` (`PROVISIONING` and `CREATE_FAILED` can also be seen for a task created with `create`, and `CREATE_REJECTED` for a task re-created with `create` after it failed while another task for the same dataset exists — see the status table below).
- `STATUS_NOTE`: Context for the current status. While ingestion is running, shows the current execution phase (e.g., "3/6 Retrieving") — or, if the data source is temporarily unavailable, a message indicating the Connector is waiting for it to become available. When the task has failed, contains the failure description. When retrying, shows either "Retrying shortly" (a quick retry within minutes) or the retry count (e.g., "Retry 1/2" for a retry on a later day), followed by the error (e.g., "Retrying shortly — timeout" or "Retry 1/2 — timeout"); the next-retry time is in `NEXT_RUN`. When the most recent run was skipped, contains the reason (the Free edition daily limit; a scoped subscription whose selected area contains no data; or a response the Connector could not use while preparing to load the run's data — nothing was changed and the task stays enabled). For a task still being set up, or one whose setup failed or was rejected, contains an explanation of what happened. For an `INACTIVE` task that the Connector switched off because it is no longer set up, says so and what to do (resume it, or delete the task and create it again). Null when not applicable.
- `CREATE_REJECT_NEXT_STEP`: Present only on a `CREATE_REJECTED` task whose refusal came with guidance on what to do next: one of `retry_after_wait`, `retry_after_cooldown`, `retry_once`, `change_request` or `do_not_retry`. For the first four values `STATUS_NOTE` already ends with one sentence on it. A task row does not carry the number of seconds to wait. Steer on it as described in "What to do after a refused create".
- `NEXT_RUN`: The next scheduled run time (trigger time) with a relative suffix (e.g., "2026-04-08 06:00:00 (in 12 hours)"), or "N/A" for on-demand or disabled tasks.
- `TARGET_TABLE`: Fully qualified Snowflake table name (e.g., `MY_DB.SCHEMA.TABLE`), or "N/A" if ingestion has not completed.
- `ENABLED`: "Enabled" or "Disabled".
- `TASK_SOURCE_TYPE_CHECK`: Whether the task's data source address matches the task's data source type. `Review` means the address asks for a different kind of service than the task's type (for example a WMS task whose address asks for a WFS service), so the task may be pointing at the wrong data source. `No issue found` means the address and the type agree; this is a consistency check only, not a guarantee that the address is correct. `null` means the check cannot tell (for example the address does not name a service type, or the data source type is not covered), which is not a problem on its own. For a `Review` task, suggest opening the task in the Geo Data Connector user interface and choosing **Check data source**; if it reports that the dataset was not found, or that the data source may be a different one, suggest suspending the task first (`suspend`: it stops running and keeps its run history and its table), then adding the dataset again from the correct data source, and, when the new task works, removing the old task (removing also deletes the task's run history; data it already delivered is kept; note the old task's `TARGET_TABLE` first). If the new task's `TARGET_TABLE` has a different name, the old table is kept but no longer updated; if the name is the same, there is nothing to update and nothing to drop. If you add the dataset from exactly the same address, with the same area and resolution, the suspended task is switched back on and there is no old task to remove. If adding the dataset is refused because a task already exists for it, remove the suspended task first and add the dataset again. If adding the dataset is still refused because a limit has been reached after you suspended the old task, remove the suspended task; removing it frees its place. When that check says the task's data source address leads to its dataset, the warning is cleared in the user interface for the current session only; this column keeps showing `Review` for as long as the task exists.
- `SCHEDULE`: "On-demand", "Daily", "Weekly", "Monthly", or "N/A". "On-demand" means the task runs once on creation and again only when triggered manually via `execute`.

**`runs` response columns:** `NAME`, `START_TIME`, `END_TIME`, `STATUS`, `STATUS_NOTE`, `ERROR_MESSAGE`, `DURATION`, `TRIGGER`, `ROWS_LOADED`, `DATA_UPDATED`.

**`DATA_UPDATED` vs `END_TIME` - they answer different questions.** `END_TIME` is when the run finished; `DATA_UPDATED` is when the data was produced. They differ when a re-run shortly after a successful run reuses that run's results instead of fetching again: `START_TIME`/`END_TIME` advance, `DATA_UPDATED` does not. If a user asks whether their data is current, or why a re-run changed nothing, compare the two - matching values mean fresh data, an older `DATA_UPDATED` means the previous run's data was reused. `N/A` on any run that did not succeed, since nothing was produced.

- `STATUS`: Run outcome — `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `SKIPPED`, `CANCELLED`, or `POSTPONED`. `PENDING` means the run has been started and is waiting for its first status update: right after a run is started you may see one `PENDING` line with `STATUS_NOTE` "Starting" and an empty `NAME`; it has no name yet and is replaced by the run's own line (with its name and start time) within a minute. `CANCELLED` means the ingestion task was disabled while this run was in progress; re-enable the task — and for an on-demand task, run it again — to resume tracking, after which the run completes normally (the row then shows its final outcome). `SKIPPED` means the run completed without ingesting data, for one of three reasons (given in `STATUS_NOTE`): the Free edition daily run limit (10 per day) was reached — the counter resets at midnight UTC; a scoped subscription's selected area contained no data, in which case try a different area or subscribe to the full dataset; or the Connector received a response it could not use while preparing to load the run's data — nothing was changed on the task, so there is nothing to re-create or re-scope; the task stays enabled and tries again at its next run, and an on-demand task is simply run again later (if the problem persists, contact support). A skipped run, for any reason, still counts toward the Free edition daily run limit, as does a run that starts and then fails; deleting an ingestion task does not give back the runs it started that day. `POSTPONED` means the data source was temporarily unavailable when the run started; for scheduled tasks the Connector retries automatically (the interval is determined by data-source conditions and is not fixed), for on-demand tasks the task returns to inactive and can be run again manually. After the data source remains unavailable through repeated postponements, the task is automatically disabled and the STATUS becomes `FAILED`. The `STATUS_NOTE` column contains a brief explanation.
- `STATUS_NOTE`: Execution phase at the time of the status update (e.g., "3/6 Retrieving"), or an explanatory note for `SKIPPED`/`CANCELLED` runs. Null when not applicable.
- Run history covers the most recent 90 days (up to the last 100 runs); older records are cleaned up automatically.
- `ERROR_MESSAGE`: Failure description for failed runs. Null for succeeded runs.
- `DURATION`: Formatted duration string (e.g., "2m 30s").
- `TRIGGER`: How the run was started (e.g., "SCHEDULED", "MANUAL", "INITIAL" for a new task’s first run).

**`table_info` response:** `table` (fully qualified name), `column_count`, `row_count`, `columns` (list of `{name, type}`), `sample` (up to 10 rows).

```sql
-- Count tasks
SELECT PARSE_JSON(SETUP.GDC_TASK('count', NULL)):data:count::INT AS task_count;

-- List tasks sorted by most recent run (tabular output)
CALL SETUP.GDC_TASK('list', PARSE_JSON('{"page": 1, "length": 10, "sortkey": "LAST_RUN", "sortorder": "desc"}'), 'table');

-- List tasks (JSON output for parsing)
CALL SETUP.GDC_TASK('list', PARSE_JSON('{"page": 1, "length": 10, "sortkey": "TASK_NAME"}'));

-- Get a task by name
CALL SETUP.GDC_TASK('get', PARSE_JSON('{"name": "INGESTION_d29a11586bc041a42c7225f06f275e58"}'));

-- Get a task by source identifiers
CALL SETUP.GDC_TASK('get', PARSE_JSON('{"url": "https://geo.example.com/wfs", "type": "WFS", "dataset": "protected_areas"}'));

-- Get run history
CALL SETUP.GDC_TASK('runs', PARSE_JSON('{"name": "INGESTION_d29a11586bc041a42c7225f06f275e58"}'), 'table');

-- Describe ingested table
CALL SETUP.GDC_TASK('table_info', PARSE_JSON('{"name": "INGESTION_d29a11586bc041a42c7225f06f275e58"}'));
```

### Ingestion Task Statuses

| Status | Meaning | Task State |
|--------|---------|------------|
| **IN PROGRESS** | Ingestion is actively running. Check `STATUS_NOTE` for current phase (e.g., "3/6 Retrieving"). | Enabled |
| **SUCCESS** | Last ingestion completed successfully | Enabled |
| **RETRYING** | Ingestion failed but will automatically retry. Depending on the failure, the Connector may first retry within minutes ("Retrying shortly"); scheduled tasks are then retried on the following days ("Retry 1/2", "Retry 2/2") before being marked FAILED, while on-demand tasks are marked FAILED after any retries within minutes. Check `STATUS_NOTE` for retry details. | Enabled |
| **FAILED** | Ingestion failed and all retry attempts are exhausted, or the data source remained unavailable through repeated postponements; task auto-disabled. Check `STATUS_NOTE` for failure reason. A task whose `STATUS_NOTE` says the dataset type does not support ingestion cannot be fixed by retrying: delete it and choose a supported dataset. | Disabled |
| **INACTIVE** | Manually suspended by user | Disabled |
| **PROVISIONING** | Being set up. Seen for a task created through the Geo Data Connector application and, briefly, while a SQL `create` is still running. If a `create` could not finish cleanly it stays in this state for up to about an hour (its `STATUS_NOTE` says so) and is then marked `CREATE_FAILED`. | Enabled |
| **CREATE_FAILED** | Setup failed — the task could not be fully set up. Check `STATUS_NOTE` for the reason. Can follow a task created through the Connector's user interface or a `create` that could not finish cleanly; delete it and create it again. | Disabled |
| **CREATE_REJECTED** | Not created — the requested configuration could not be applied (for example, an invalid geographic area or resolution). Check `STATUS_NOTE` for the reason. Seen for a task created through the Geo Data Connector user interface, and for a task re-created with `create` after it failed while another task for the same dataset already exists (then use that existing task; creating again is refused). When the refusal came with guidance, `STATUS_NOTE` ends with one sentence on what to try next and `CREATE_REJECT_NEXT_STEP` names it (see below). | Disabled |

**What to do after a refused create.** When a task is refused because the size of the dataset could not be verified, the Connector can say what to do next: as `error.details.create_reject_next_step` in the `create` answer, and as the `CREATE_REJECT_NEXT_STEP` key of `list`/`get` for a `CREATE_REJECTED` task. Steer on the value like this:

| Value | What to do |
|-------|------------|
| `retry_after_wait` | Wait at least `retry_after_seconds`, then repeat the same create once. If it is refused again, stop and tell the user. |
| `retry_after_cooldown` | Do not repeat before `retry_after_seconds` have passed; tell the user when they can try again. |
| `retry_once` | Wait a short while and repeat at most once. If it is refused again, do not change the area: tell the user the dataset size could not be verified and suggest a different dataset. |
| `change_request` | Do not repeat the same request; adjust the area or resolution, or choose another dataset. |
| `do_not_retry` | Choose a different dataset. |
| missing, or any other value | Follow the message; try at most once more. |

`retry_after_seconds` appears in the `create` answer only. It counts from the moment of the refusal and is a minimum: wait at least that long; trying again after it is not a promise of success. A task row (`list`/`get`) carries the value but not the number.

**Key behaviors:**
- **Automatic retry on failure:** When a task fails, the Connector automatically retries it up to 2 times (configurable) with increasing delays before marking it as permanently FAILED.
- **Auto-disable after retries exhausted:** When all retry attempts are exhausted, the Connector disables the task. The user must manually re-enable it (via `resume`).
- **Private or local data source address:** A task whose data source address points to a private or local network is marked FAILED on its first run, without retries, and disabled. `STATUS_NOTE` and the run's `ERROR_MESSAGE` end with "Use the public web address of the data service." This is permanent: `resume` or `execute` fails the same way. See Common Causes and Recommendations under Troubleshooting Failed Ingestions.
- **Schedule required:** A task created without a schedule is disabled and never runs. Always include `schedule` when creating tasks.
- **On-demand tasks:** Created with `schedule: "On-demand"` — runs once immediately on creation (status goes IN PROGRESS). `NEXT_RUN` is always "N/A". Re-run at any time using `execute`. On-demand tasks do not retry on failure; they go directly to FAILED.
- **State transitions:** Create (with schedule) → IN PROGRESS → SUCCESS or RETRYING → FAILED. Suspend → INACTIVE. Resume from FAILED or RETRYING → resets to IN PROGRESS (new ingestion starts). A task can also reach FAILED after repeated postponements while the data source stays unavailable, not only from ingestion failures.

## GDC_DISCOVER — Data Source Discovery

Role: APP_USER. Requires External Access Integration.

| Action | Parameters | Description |
|--------|-----------|-------------|
| `navigate` | `url` OR `source_id` OR `dataset_id` OR `task_name`, `page`, `node_id`, `number`, `item_number` (deprecated), `q` | Browse an OGC service tree (10 items per page). `source_id`: the value from a search result or a discovery item. `dataset_id`: the value from a search result or a discovery item, for a result that carries no `source_id`. `task_name`: the `TASK_NAME` of an existing task, to browse that task's data source. When `url` is given it is used. `item_number` is deprecated. It does not open a dataset or a data source. Do not send it. A call that sends it may receive an `ignored_arguments` note saying so. |
| `status` | `ticket_id` | Poll async discovery ticket until completed |
| `search` | `q`, `bbox`, `filters`, `full_descriptions` | Search indexed datasets by keyword. The answer holds the best-matching datasets, ranked by relevance; the number of results cannot be set and there are no pages. To narrow them, use `filters`. `bbox` ranks datasets in that area higher; datasets outside it can still be returned. Descriptions in the answer may be shortened, without a mark. To read longer descriptions, pass `full_descriptions` as `true`. Each description then comes as fully as search holds it, up to 5,000 characters, and a description cut at 5,000 characters, or cut to keep the answer within its size limit, ends with ` […]`. Some descriptions are held only in short form until their data source is next refreshed. That answer can be much larger, up to about 5,000 characters of description for every result, so ask for it only when choosing between results depends on text the short descriptions do not show. |

**URL credential restriction:** Do not include a user name, password or access key in the `url` parameter of `navigate` or `create`, with or without `node_id`. An address that carries one (a value for `apikey`, `token`, `key`, `login` or `sig`, or a user name before the host name) is refused and nothing is created. An empty value is accepted. If the source needs a user name and password, use `GDC_CONNECTION('upsert', ...)` with `auth_method` and `auth_username` to save them for the connection instead. Do not ask the user for a key or password to put in the address; sources that accept only an access key in the address are not supported. Open a source found by search with its `source_id` instead of an address.

```sql
-- Browse a WFS service (may return data directly or a ticket)
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://geo.example.com/wfs", "page": 1}'));

-- Browse a CSW service (URL with & query parameters works as-is in Snowsight)
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://www.geonorge.no/geonetwork/srv/nor/csw?service=CSW&request=GetCapabilities", "page": 1}'));

-- If the response contains type='ticket', poll until completed:
CALL SETUP.GDC_DISCOVER('status', PARSE_JSON('{"ticket_id": "abc-123"}'));
-- Repeat status calls until response has status='completed'

-- Search for datasets (returns results directly, no ticket)
CALL SETUP.GDC_DISCOVER('search', PARSE_JSON('{"q": "elevation data finland"}'));

-- Search with filters (country and/or service type)
CALL SETUP.GDC_DISCOVER('search', PARSE_JSON('{"q": "geology", "filters": {"country": "FI", "type": "WFS"}}'));

-- Drill into a specific layer
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://geo.example.com/wfs", "node_id": "protected_areas"}'));

-- number selects the source; the items of that source are listed.
-- Level 1: items within source 1
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://geo.example.com/wfs", "number": 1}'));
-- Open one dataset of a service such as WFS: the same url and number, and node_id set to the
-- dataset's name from the items list. The answer is the dataset plus its column schema.
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://geo.example.com/wfs", "number": 1, "node_id": "protected_areas"}'));

-- Open an entry of a catalog such as CSW: the catalog's url, no number, and node_id set to the
-- entry's node_id from the items list. The answer lists the data source(s) the entry links,
-- each with a source_id.
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://geo.example.com/csw", "node_id": "a1b2c3d4-0000-4000-8000-000000000001"}'));
-- Open one of those data sources: its source_id, no url.
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"source_id": "gdc:src:0123456789abcdef"}'));
```

`item_number` is deprecated. It does not open a dataset or a data source. Do not send it. A call that sends it may receive an `ignored_arguments` note saying so. To open one dataset of a service, call `navigate` with the same `url`, the source's `number` (when the list showed one source, its number is 1), and `node_id` set to the dataset's `name` as the items list shows it. For an address that lists several sources, select the source with `number` first; the dataset call carries that same `number`. To open an entry of a catalog (CSW, OGC API Records), call `navigate` with the catalog's `url`, no `number`, and `node_id` set to the entry's `node_id` as the items list shows it. The answer lists the data source the entry links as `source`, or the data sources it links as `sources` (a `source` shown beside `sources` is the catalog itself), each with a `source_id`. To open one, call `navigate` with that `source_id` and no `url`. An entry whose `node_id` is empty or null, and a data source whose `source_id` is null, cannot be opened this way.

**URLs with `&` characters:** URLs containing query parameters (e.g., `?service=CSW&request=GetCapabilities`) work as-is in Snowsight. If using a SQL client that interprets `&` as variable substitution, escape with `&&`:

```sql
-- Use && if your SQL client treats & as variable substitution
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://example.com/csw?service=CSW&&request=GetCapabilities"}'));
```

### Async Discovery Pattern

The `navigate` action uses an async pattern:
- **Immediate**: Returns discovery data directly (fast, ~1-2s)
- **Deferred**: Returns `{"type": "ticket", "ticket_id": "...", "status": "processing"}`. Poll with the `status` action until `status` is `completed` (typically 5-30s).

When polling, check the response:
- `status: 'completed'` — discovery data is in the response
- `status: 'processing'` — wait 2-4 seconds and poll again
- `status: 'failed'` — discovery failed, check `error` field. If `error_code` is `DISCOVERY_AUTH_FAILED`, the service requires authentication — configure credentials via the Connections page or `GDC_CONNECTION('upsert', ...)`

The `search` action always returns results directly (no ticket).

### Discovery Response Structure

Discovery responses contain one or more of the following keys, depending on what was found:

- `source` — a single data source with its details (appears at the service overview level)
- `sources` — an array of data sources (appears when a URL resolves to multiple services)
- `items` — an array of items within a source (see item kinds below). Each item has a 1-based `number` field for drill-down
- `item` — a single item's detail (appears at the item drill-down level)
- `columns` — an array of columns for the selected item
- `source_count`, `service_health`, `search_capabilities` — top-level metadata (only present when they have a value)
- `status_note` — present when a single-service drill-down could not fully load its datasets (see "Partial Single-Service Drill-down" below); absent on full results

**`source` object fields (service overview / single-source detail):**

| Field | Description |
|-------|-------------|
| `title` | Data source title |
| `description` | Data source description |
| `type` | Service type (e.g., `WFS`, `WMS`, `CSW`) |
| `source_id` | Identifier of the data source — use it as `source_id` in `navigate`, and in `create` together with a dataset's `dataset_id` |
| `provider` | Name of the provider of the data source when it reports one; `null` otherwise |
| `dataset_count` | Number of datasets available from this source (0 when source could not be fully loaded) |
| `data_source_count` | Number of nested data sources (catalog entries), when the source is a catalog |
| `status_note` | `null` when the source loaded normally; a user-facing message (e.g., `"Couldn't load - try again"`) when the source could not be fully loaded |
| `keywords` | List of descriptive terms provided in the service metadata, or `null` |
| `crs_epsg_code` | Default coordinate reference system reported by the service (e.g., `"EPSG:4326"`), or `null` |
| `other_crs` | List of all coordinate reference systems the service supports, or `null` |
| `data_formats` | List of output formats the service supports, or `null` |
| `fees` | Fee information as reported in the service metadata, or `null`. This text is provided by the data source owner — the user is responsible for reviewing any applicable conditions. |
| `access_restrictions` | Usage terms as reported in the service metadata, or `null`. This text is provided by the data source owner — the user is responsible for reviewing and complying with any restrictions. |

These service-detail fields (`keywords`, `crs_epsg_code`, `other_crs`, `data_formats`, `fees`, `access_restrictions`) appear on the single `source` object only, not on `sources` list items.

**Table format — listing datasets or catalog records.** In the `'table'` format, calling `navigate` with only a `url` returns **a single row describing the data source** (its title, type, dataset counts). It does **not** list the datasets or catalog records as rows. To get those as rows, add `"number": 1` (or the row number of the source you want to expand when the URL returned multiple sources):

```sql
-- Table format: just the service summary (one row)
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://example.com/wfs"}'), 'table');
-- Table format: list the service's datasets as rows
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://example.com/wfs", "number": 1}'), 'table');
```

In the `'json'` format, the same `{url}` call already returns both the source summary and the items list together, so `number` is only needed when the URL exposes multiple sources and you want to select one.

**Two item kinds.** Items are either **nested data sources** (when browsing a catalog such as CSW or OGC API Records) or **datasets** (when browsing a dataset-providing service such as WFS, WMS, WCS, WMTS, OGC API Features). The available fields and how an item is opened differ:

| Item kind | Typical services | Fields | Opening an item |
|-----------|------------------|--------|-----------------|
| Nested data source | CSW, OGC API Records | `number, title, description, type, source_id, provider, data_source_count, dataset_count, status_note, node_id` | Call `navigate` with the catalog's `url`, no `number`, and `node_id` set to the entry's `node_id`: the answer lists the data source the entry links as `source`, or the data sources it links as `sources` (a `source` shown beside `sources` is the catalog itself), each with a `source_id`. Open one by calling `navigate` with that `source_id` and no `url`. An entry whose `node_id` is empty or null, and a data source whose `source_id` is null, cannot be opened this way. |
| Dataset | WFS, WMS, WCS, WMTS, OGC API Features/Maps/Tiles/Coverages | `number, name, title, description, type, source_type, source_id, dataset_id, provider, bbox_wgs84, crs_epsg_code, crs_name, native_crs_epsg_code, native_crs_name, column_count, row_count, row_estimate, row_estimate_at, row_estimate_kind, is_ingestible, ingestibility_note, column_schema_note, fit` | Call `navigate` with the same `url`, the source's `number` and `node_id` set to the dataset's `name`: the answer is the selected dataset plus a `columns` list describing its column schema (`{item, columns, ...}`). `type` is always `dataset`; `source_type` names the protocol (`WFS`, `WMS`, `OGC API Features`, …). |

### Empty Discovery Responses

When `navigate` or `status` returns `completed` but the response contains no `source`, `sources`, or `items`, the Connector reached the URL but found no geospatial data sources. The response normally includes a `service_health` object; when it is absent, the health of the service could not be read this time (the service itself may be working normally).

Common reasons for an empty response:
- **Incorrect URL** — The URL does not point to a valid OGC service.
- **Decommissioned service** — The service was previously available but has been taken offline or moved.
- **Unsupported service version** — The service uses an OGC protocol version the Connector does not support.
- **Network or access restrictions** — The service requires authentication or blocks external access.

Check `service_health.status`: `HEALTHY` or `DEGRADED` means the service answered but returned no datasets; `DOWN` means that at its last check the service could not be reached, answered with a server error, refused the standard request for its contents, did not list any layers or datasets, or answered "not found" at every address the Connector holds for it; `UNKNOWN` means the service has not been checked yet, which is not a failure.

### Service Health in Discovery Responses

A discovery response normally includes a `service_health` object at the top level. When it is left out, the health of the service could not be read this time; that does not mean the service is down, and it may be working normally.

When `service_health` is present it contains:

| Field | Description |
|-------|-------------|
| `status` | `HEALTHY`, `DEGRADED`, `DOWN`, `HALF_OPEN`, or `UNKNOWN` |
| `last_probe` | ISO 8601 timestamp of last health check (null if never checked) |
| `basis` | What the last check could tell: `content_check` (shown as "Content check": the check read the service's own list of layers or datasets) or `reachability_check` (shown as "Reachability check": the check could only tell whether the server responds). Absent when the service has never been checked |
| `response_time_ms` | The time in ms until the service started to answer the request of its most recent health check (null if never checked) |
| `uptime_pct_7d` | Share of the last 7 days' time the service was up, in percent, counted on checks made since the release; null while those 7 days hold no such check, which is not a fault |
| `uptime_pct_30d` | The same over the last 30 days; null while those 30 days hold no such check |
| `avg_response_ms_7d` | Mean response time in ms over the same checks of the last 7 days; null while there is none |
| `last_success` | ISO 8601 timestamp of the last check the service passed (null if it has none on record) |
| `availability` | `available`, `temporarily_unavailable`, or `permanently_unavailable` (null if never checked) |
| `tracked_since` | ISO 8601 timestamp of when the Connector began tracking the health of this service |
| `history` | The service's health history over the last 90 days: `first_probe_at` (the oldest check held), `months` (per month and `basis`: `month`, `probes`, `healthy`, `uptime_pct`, `avg_response_ms`, `p95_response_ms`, `first_probe_at`) and `changes` (each status change: `at`, `from`, `to`, `basis`) |

Use this to warn users about unhealthy services before they attempt ingestion.

Health status reflects what the last check could tell (`basis`) — not data quality. On a `reachability_check` an available service is not proof that the service works: services behind authentication, for example, show `HEALTHY` because the server responds, even though it returns an access-denied response. `UNKNOWN` means the service has not been checked yet (the user interface shows "Not checked yet"); `HALF_OPEN` means the service is recovering after a recent failure.

### Dataset Row Counts and Coordinate Systems

`row_count` is the current number of rows the Connector read from the data source. It is the only size the Connector uses for plan limits and for `create`: a dataset whose current size cannot be read is never treated as small enough because an earlier count exists. For tile services (WMTS, OGC API Tiles) and raster datasets the figure is an estimate and is shown with a `~` prefix (for example `~1,234`).

A single dataset (`item`) also carries the last count the Connector stored for it: `row_estimate` (number of rows), `row_estimate_at` (ISO 8601 time that count was obtained) and `row_estimate_kind` (`counted`: counted by the data source's server; `estimated`: estimated from the size of a map). Each is `null` when the dataset has no stored count. Read them when `row_count` is `N/A` and a user asks roughly how large the dataset is; say when it was counted, and say that the figure may be out of date.

`crs_epsg_code` and `crs_name` are the service's default coordinate reference system. `native_crs_epsg_code` and `native_crs_name` are the coordinate system the publisher stores the data in, where the service declares one (the code can be an EPSG code or `OGC:CRS84`); they are `null` when the service does not declare one, in which case `crs_epsg_code` is the service's default.

### Dataset Ingestibility

Each dataset in a discovery response includes `is_ingestible` (true/false). When false, `ingestibility_note` provides a human-readable explanation: unsupported dataset type, invalid coordinate reference system, pixel count exceeding the limit, feature count exceeding the limit, file size exceeding the limit, or a temporarily unreachable ingestion URL. When true, the dataset can be used to create an ingestion task.

### Ingestion-Fit Advisory (`fit`)

Dataset items may also carry a read-only size advisory: `fit: {verdict, confidence, estimated_size, capacity_limit, assessed_at}`. `verdict` is one of `fits_full`, `never_fits_full`, or `n_a` today — treat the set as OPEN and interpret any unknown value as `n_a` (future versions add more verdicts). `estimated_size` is `{metric, value, unit}` (for example `feature_count`/`features` or `pixel_count`/`pixels`) or `null` when no estimate could be computed; `capacity_limit` is the ingestion capacity in the SAME unit as `estimated_size.unit`, or `null`. `confidence` (`exact`/`estimated`/`n_a`) qualifies the estimate and is independent of `row_count` formatting. The field may be absent — treat absence as "no advisory", never as an error. When `verdict` is `never_fits_full` on a dataset that is otherwise ingestible, warn the user BEFORE creating a task that the dataset's estimated size exceeds the ingestion capacity; the advisory is informational — the ingestion process itself remains the final authority.

### Partial Source Load

Nested data source items (returned when browsing a catalog such as CSW or OGC API Records) include a `status_note` field. When `null`, the source loaded normally. When non-null (for example, `"Couldn't load - try again"`), the Connector detected the data source but was unable to fully load it during this discovery request. In that case, `data_source_count` and `dataset_count` will be `0` even though the source exists.

When a source item has a non-null `status_note`, convey that the source could not be fully loaded and suggest retrying discovery for the same URL. Do not treat the source as empty or missing — it was detected but requires another attempt.

### Partial Single-Service Drill-down

When drilling into a specific service (by URL), the response may carry a top-level `status_note` field. When present, the Connector was unable to fully load that service's datasets during this request — the dataset list may be incomplete. Convey this to the user and suggest retrying discovery for the same URL with the same parameters. The `status_note` is a user-facing message (for example, `"Couldn't fully load this service's datasets — try again"`); use it as-is or paraphrase it naturally. Do not expose any internal status codes. When `status_note` is absent, the drill-down returned a complete dataset list.

### Dataset Drill-down Load Failure

When drilling into a specific dataset (a dataset-level `navigate` call, by `node_id`), the response may carry a top-level `discovery_error` field. When present, the Connector could not retrieve that dataset's schema and sample data from the source during this request — treat the dataset as detected but not fully described, never as missing or empty. If the same response also carries `status_note` (see "Partial Single-Service Drill-down" above), the failure is likely temporary — convey the message and suggest retrying the same drill-down. If `status_note` is absent, treat the failure as unlikely to resolve on retry — relay the `discovery_error` message as-is (it is already a user-facing sentence) without suggesting a retry. A dataset that is currently returning no data from the source follows the same pattern: its `discovery_error` message says so directly, and it always arrives together with `status_note` — so it is retry-worthy, not unavailable. Do not expose any internal status codes or classification labels. When `discovery_error` is absent, the drill-down returned complete dataset details.

### Dataset Schema Availability

Some datasets may include a `column_schema_note` field indicating the column schema could not be resolved during discovery — typically because the data source uses an external schema definition that is not publicly accessible. Ingestion may still succeed for these datasets.

### Presenting Search Results

The `search` action returns `results` (array), `total` (the number of results returned), and `query_info` (execution metadata). The `query_info` object includes `query` (the original search query) and `execution_time_ms` (query duration in milliseconds). When the query mentions a geographic region, the Connector automatically uses spatial context to improve relevance. Each result contains these fields:

| Field | Content | Example |
|-------|---------|---------|
| `title` | Dataset name | "UKContShelf BGS 1:1M Seabed Sediments" |
| `provider` | Name of the provider of the data source, or `null` when the data source does not report one | "British Geological Survey" |
| `source_id` | Identifier of the data source — use it with `navigate`; empty for a result offered through several service types (use `service_ids` for those) | |
| `dataset_id` | Identifier of the dataset — use it with `create` together with `source_id` | |
| `service_ids` | Identifiers of the data source per service type, for results offered through several service types | |
| `dataset_ids` | Identifiers of the dataset per service type (same type keys as `service_ids`) — for a result offered through several service types, create with the `source_id` and `dataset_id` of the same type | |
| `type` | Service type | WFS, WMS, WMTS, WCS |
| `score` | Relevance score (display-ready) | 0.54 |
| `description` | Dataset description — show first sentence | "Seabed sediment data from..." |
| `discovered` | Human-readable relative time | "2 days ago", "today" |
| `verified` | Human-readable relative time since the dataset's information was last checked against the source; `-` if not yet checked | "3 days ago", "today", "-" |
| `health_status` | Health of the services that offer this result: `available`, `degraded`, `unavailable`, `recovering`, or `not_checked`. It is the worst status among the result's checked types (unavailable, then degraded, recovering, available); it is `not_checked` only when none of its types has been checked yet. Absent when the health could not be read for this answer, which says nothing about the service | `available` |
| `health` | Health per service type (the same type keys as `service_ids`): `status` (the same five words), `probed_at` (time of the last check), `basis` (`content_check` or `reachability_check`, see "Service Health in Discovery Responses"), `last_success` (time of the last check the service passed), `tracked_since`, and `uptime_pct_7d` and `avg_response_ms_7d` (null while the service has no check in the last 7 days since the release, which is not a fault). A type is missing when its health could not be read for this answer | |

**Using search-result health.** Never drop a result or rank it lower because of its health. Mention an `unavailable` or `degraded` service as a risk, together with the time of its last check (`probed_at`). `not_checked` means the service has had no completed check yet; some services are not checked at all, and that is not a failure. An `available` on a `reachability_check` is not proof that the service works: that check could only tell that the server responds.

**You MUST show exactly these 8 columns. Do NOT omit any column.**

| # | Column | Source field | Notes |
|---|--------|------------|-------|
| 1 | # | row number | |
| 2 | Title | `title` | |
| 3 | Score | `score` | Show as percentage (e.g., 0.54 → "54%") |
| 4 | Type | `type` | WFS/WMS/etc. |
| 5 | Provider | `provider` | leave the cell empty when `null` |
| 6 | Discovered | `discovered` | already formatted, show as-is |
| 7 | Checked | `verified` | already formatted, show as-is (including `-` when not yet checked) |
| 8 | Health | `health_status` | show `available` as Healthy, `degraded` as Degraded, `unavailable` as Down, `recovering` as Recovering and `not_checked` as Not checked yet; leave the cell empty when absent |

**Following up on a result.** To look inside a result, call `GDC_DISCOVER('navigate', ...)` with its `source_id`. To ingest a dataset from a result, call `GDC_TASK('create', ...)` with the result's `source_id` and `dataset_id` plus `type` and `dataset`:

```sql
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"source_id": "<source_id from the result>", "page": 1}'));
CALL SETUP.GDC_TASK('create', PARSE_JSON('{"source_id": "<source_id>", "dataset_id": "<dataset_id>", "type": "WFS", "dataset": "<dataset name>", "schedule": "Daily"}'));
```

**After the table, always state:** "Showing N of M total results in Xms." (use `query_info.execution_time_ms` for the duration). If `total` > number shown, add: "Say 'show more' to see the rest of these results, or refine your search."

The `filters` parameter accepts an object with optional `country` (ISO 2-letter code) and `type` (service type like WFS, WMS). Example: `{"country": "FI", "type": "WFS"}`. Use filters when the user asks for data from a specific country or service type.

---

## Configuration Prerequisites

Before creating ingestion tasks, verify these prerequisites. If any check fails, task creation or ingestion will not work.

```sql
-- 1. Warehouse available?
SELECT PARSE_JSON(SETUP.GDC_CONFIG('get_warehouse_status', NULL)):data:available::BOOLEAN AS warehouse_ok;

-- 2. External Access Integration configured?
SELECT PARSE_JSON(SETUP.GDC_CONFIG('get_eai_status', NULL)):data:configured::BOOLEAN AS eai_ok;

-- 3. Ingestion target database set?
SELECT PARSE_JSON(SETUP.GDC_CONFIG('get_setting', PARSE_JSON('{"key": "ingestion-database"}'))):data:VALUE::STRING AS ingestion_db;
```

- **Warehouse = FALSE:** The Connector needs an active warehouse. The user must grant warehouse access via Snowsight.
- **EAI = FALSE:** External Access Integration is required for the Connector to reach external data sources. The user must grant this permission via Snowsight.
- **Ingestion database = NULL:** The user must set a target database name via `GDC_CONFIG('set_setting', ...)` or through the Connector's Settings view.

---

## Ingested Data Schema

All datasets ingested by Geo Data Connector follow a consistent schema. Understanding this schema is essential for writing correct queries.

**Why ingest through the Connector.** All datasets delivered by Geo Data Connector — vector and raster/image sources alike — arrive as standardized tables sharing the same geometry columns (`GEOM_WGS84_GEOMETRY` as Snowflake's native `GEOMETRY` type and `geom_wgs84` as GeoJSON text) and precomputed H3 indexing (raster arrives as a pixel table — see Raster Pixel Tables below). Because every ingested dataset shares this same geometry and indexing, datasets from different sources combine directly with no coordinate system or spatial index reconciliation. This is why ingesting through the Connector is preferable to querying a data source directly: a direct query returns the source's own native, unindexed data, while the Connector's ingested tables are already standardized and ready to combine with each other.

### Supported Data Source Types

| Type | Sources | Output Artifacts |
|------|---------|-----------------|
| Vector | WFS, OGC API Features, OGC API Tiles (vector tiles) | Single feature table with native `GEOMETRY` and GeoJSON text geometry + source attributes |
| Raster/Image | WMS, WMTS, WCS, OGC API Maps, OGC API Coverages, OGC API Tiles (map tiles) | Pixel data table + `__metadata` companion table |
| Image sources | WMS, WMTS, OGC API Maps, OGC API Tiles (map tiles) | Additionally: Snowflake stage with downloadable georeferenced image files |
| Catalog | CSW, OGC API Records | Discovery and browsing only (not ingestible). A create for such a dataset is refused: "This dataset type does not support ingestion. Please choose a different dataset." |

### Target Table Naming

Ingested data is written to: `<ingestion_database>.<schema>.<table>`

- **Database**: The ingestion target database from application settings (see Configuration Prerequisites above)
- **Schema**: Auto-generated from the data source domain (e.g., `geo.stat.fi` → `FI_STAT`)
- **Table**: Derived from source type and dataset name with a unique suffix (e.g., `WFS__PROTECTED_AREAS_A1B2C3D4`)

To find a task's target table: use `GDC_TASK('table_info', ...)` which returns the table schema, row count, and sample data. The `GDC_TASK('get', ...)` response also includes the `TARGET_TABLE` field.

### Vector Tables (WFS, OGC API Features, OGC API Tiles vector tiles)

Ingested vector feature tables contain source attributes alongside these system columns:

| Column | Type | Description |
|--------|------|-------------|
| `geom_wgs84` | STRING | GeoJSON geometry (Point, LineString, Polygon, Multi*) |
| `GEOM_WGS84_GEOMETRY` | GEOMETRY | The same geometry as Snowflake's native `GEOMETRY` type in WGS 84 (EPSG:4326), ready for spatial functions and joins; NULL where a row has no usable geometry. Present in tables ingested by the Connector version that introduced it or later. A feature whose geometry is empty has NULL in `GEOM_WGS84_GEOMETRY`; `geom_wgs84` keeps the source text. |
| `h3_indices` | ARRAY | Pre-computed H3 hexagonal cell indices at fine resolution, covering the feature geometry |
| `h3_resolution` | INT | H3 resolution level used for `h3_indices` (automatically selected based on dataset extent) |
| `h3_indices_coarse` | ARRAY | Pre-computed H3 cell indices at coarse resolution for regional aggregation |
| `h3_resolution_coarse` | INT | H3 resolution level for coarse indices |

Source-specific attribute columns (e.g., `ROCK_TYPE`, `AREA_NAME`, `STATUS`) vary by dataset.

**Check the columns before you query.** Every geometry table ingested by the Connector version that introduced `GEOM_WGS84_GEOMETRY`, or a later version, has it. A table ingested earlier has `geom_wgs84` only, and gains `GEOM_WGS84_GEOMETRY` the next time its dataset is ingested after the Connector has been upgraded. `GDC_TASK('table_info', ...)` lists a table's columns; when `GEOM_WGS84_GEOMETRY` is missing, build the geometry from the text in the query (see Converting Geometry).

**Attribute-only tables:** Some datasets have no geometry. These tables omit `geom_wgs84` and `GEOM_WGS84_GEOMETRY` entirely.

### Raster Pixel Tables (WMS, WMTS, WCS, OGC API Maps, OGC API Coverages)

All raster and image sources produce a pixel data table with one row per pixel:

| Column | Type | Description |
|--------|------|-------------|
| `pixel_id` | INT | Unique pixel identifier (row * width + col) |
| `x` | DECIMAL | Pixel center X coordinate in native CRS |
| `y` | DECIMAL | Pixel center Y coordinate in native CRS |
| `row` | INT | Pixel row index (0-based from top) |
| `col` | INT | Pixel column index (0-based from left) |
| `geom_wgs84` | STRING | GeoJSON Point for pixel center in native CRS coordinates |
| `GEOM_WGS84_GEOMETRY` | GEOMETRY | The same pixel-center point as Snowflake's native `GEOMETRY` type. Present in tables ingested by the Connector version that introduced it or later |
| `band_1`, `band_2`, ... | DECIMAL | Raster band values (one column per band in the source) |

### Metadata Tables

Every raster/image ingestion produces a companion metadata table named `<table_name>__metadata` with image properties including: `source_type`, `crs`, `width`, `height`, `bands`, `band_names`, `band_units`, `band_value_range`, `band_nodata`, `pixel_size_x`, `pixel_size_y`, `pixel_value_type`, `pixel_count`, `file_size`, `file_location`, and geographic extent coordinates in both native CRS and WGS84.

> **Note:** A time-enabled coverage (a WCS or OGC API Coverages coverage that publishes a time dimension) delivers an unlabelled default time slice that may change between runs: the ingested tables do not record which point in time the data represents, so a later run can deliver a different time slice.

### Image Stages (WMS, WMTS)

WMS and WMTS ingestions also produce georeferenced image files in a Snowflake stage. WCS and OGC API Coverages deliver raw raster data and do not produce an image stage.

---

## Geospatial Query Patterns

### Converting Geometry

GDC delivers geometry twice: `GEOM_WGS84_GEOMETRY` is Snowflake's native `GEOMETRY` type in WGS 84 (EPSG:4326), already converted, and `geom_wgs84` is the same geometry as GeoJSON text. Use `GEOM_WGS84_GEOMETRY` for analysis:

```sql
-- GEOMETRY for topological operations (planar): use the column directly
SELECT ST_ISVALID(GEOM_WGS84_GEOMETRY) AS is_valid
FROM my_db.provider.wfs__dataset;

-- TO_GEOGRAPHY for distance and area calculations (spherical, meters)
SELECT ST_AREA(TO_GEOGRAPHY(GEOM_WGS84_GEOMETRY, TRUE)) / 1e6 AS area_sq_km
FROM my_db.provider.wfs__dataset;
```

Always pass `TRUE` as the last argument of `TO_GEOGRAPHY` to allow slightly invalid geometries without errors.

If the table has no `GEOM_WGS84_GEOMETRY` column (it was ingested by an earlier Connector version), convert the text in the query instead, passing `4326` and `TRUE`:

```sql
SELECT ST_ISVALID(TO_GEOMETRY(geom_wgs84, 4326, TRUE)) AS is_valid
FROM my_db.provider.wfs__dataset;
```

### Filtering Null Geometries

Always filter before spatial operations:

```sql
WHERE GEOM_WGS84_GEOMETRY IS NOT NULL
```

For a table without `GEOM_WGS84_GEOMETRY`, filter the text instead:

```sql
WHERE geom_wgs84 IS NOT NULL
  AND ARRAY_SIZE(PARSE_JSON(geom_wgs84):coordinates) > 0
```

### Proximity Search

Find features within a distance of a point:

```sql
SELECT
    feature_name,
    ROUND(ST_DISTANCE(
        TO_GEOGRAPHY(GEOM_WGS84_GEOMETRY, TRUE),
        ST_MAKEPOINT(24.94, 60.17)  -- longitude, latitude (Helsinki)
    ) / 1000, 1) AS distance_km
FROM my_db.provider.wfs__monitoring_stations
WHERE GEOM_WGS84_GEOMETRY IS NOT NULL
  AND ST_DISTANCE(
        TO_GEOGRAPHY(GEOM_WGS84_GEOMETRY, TRUE),
        ST_MAKEPOINT(24.94, 60.17)
    ) < 50000  -- 50 km in meters
ORDER BY distance_km;
```

### Area Calculation

```sql
SELECT
    region_name,
    ROUND(ST_AREA(TO_GEOGRAPHY(GEOM_WGS84_GEOMETRY, TRUE)) / 1e6, 2) AS area_sq_km
FROM my_db.provider.wfs__administrative_regions
WHERE GEOM_WGS84_GEOMETRY IS NOT NULL
ORDER BY area_sq_km DESC;
```

### H3 Spatial Join (Fast)

Use pre-computed H3 indices to pre-filter spatial joins instead of running geometry
operations on every row pair. **IMPORTANT — always normalize H3 cells to a common
resolution before joining across datasets:** each dataset carries its own H3 resolution
(`h3_resolution` differs per dataset), and cell arrays can contain mixed resolutions
(coverings are compacted). Direct equality on un-normalized cells silently loses matches.
Normalize with `H3_CELL_TO_PARENT(cell, <common_resolution>)`, using the coarsest
resolution present in either dataset's `h3_indices_coarse`
(`SELECT MIN(H3_GET_RESOLUTION(h3.value::BIGINT)) FROM t, LATERAL FLATTEN(h3_indices_coarse) h3`;
3 is a safe default), then verify candidates with an exact geometry predicate:

```sql
-- Find which region each monitoring station falls in (two-stage: H3 prefilter + exact verify)
WITH stations AS (
    SELECT station_name, GEOM_WGS84_GEOMETRY,
           H3_CELL_TO_PARENT(h3.value::BIGINT, 3) AS h3_norm
    FROM my_db.fi_syke.wfs__monitoring_stations, LATERAL FLATTEN(h3_indices_coarse) AS h3
), regions AS (
    SELECT region_name, GEOM_WGS84_GEOMETRY,
           H3_CELL_TO_PARENT(h3.value::BIGINT, 3) AS h3_norm
    FROM my_db.fi_nls.wfs__administrative_regions, LATERAL FLATTEN(h3_indices_coarse) AS h3
), candidates AS (
    SELECT DISTINCT s.station_name, s.GEOM_WGS84_GEOMETRY AS sg, r.region_name, r.GEOM_WGS84_GEOMETRY AS rg
    FROM stations s JOIN regions r ON s.h3_norm = r.h3_norm
)
SELECT station_name, region_name
FROM candidates
WHERE ST_WITHIN(TO_GEOGRAPHY(sg, TRUE), TO_GEOGRAPHY(rg, TRUE));
```

### H3 Regional Aggregation

Group features by coarse H3 cells for regional summaries:

```sql
SELECT
    h3.value::STRING AS h3_cell,
    COUNT(*) AS feature_count,
    ROUND(AVG(attribute_value), 2) AS avg_value
FROM my_db.provider.wfs__features,
    LATERAL FLATTEN(h3_indices_coarse) AS h3
WHERE GEOM_WGS84_GEOMETRY IS NOT NULL
GROUP BY h3_cell
ORDER BY feature_count DESC;
```

### Cross-Dataset Spatial Join

Join two ingested datasets from different providers — same two-stage pattern
(normalized-H3 prefilter, then exact geometry). To roll values up into containing
areas WITHOUT double counting, test the delivered `geom_centroid` so each feature
counts toward exactly one area:

```sql
-- Total grid population per administrative region (each square counted once)
WITH squares AS (
    SELECT population, geom_centroid,
           H3_CELL_TO_PARENT(h3.value::BIGINT, 3) AS h3_norm
    FROM my_db.fi_stat.wfs__population_grid, LATERAL FLATTEN(h3_indices_coarse) AS h3
), regions AS (
    SELECT region_name, GEOM_WGS84_GEOMETRY,
           H3_CELL_TO_PARENT(h3.value::BIGINT, 3) AS h3_norm
    FROM my_db.fi_nls.wfs__administrative_regions, LATERAL FLATTEN(h3_indices_coarse) AS h3
), candidates AS (
    SELECT DISTINCT s.population, s.geom_centroid, r.region_name, r.GEOM_WGS84_GEOMETRY
    FROM squares s JOIN regions r ON s.h3_norm = r.h3_norm
)
SELECT region_name, SUM(population) AS total_population
FROM candidates
WHERE ST_CONTAINS(TO_GEOGRAPHY(GEOM_WGS84_GEOMETRY, TRUE), TO_GEOGRAPHY(geom_centroid, TRUE))
GROUP BY region_name
ORDER BY total_population DESC;
```

For a quick approximate overlap count (exploratory work), the H3 prefilter alone can
be used without the geometry stage — accept that features near cell boundaries may
match neighbouring cells, and note per-feature cell counts are not comparable across
datasets (resolutions differ).

### Raster-Vector Overlay

Join raster pixel data with vector boundaries:

```sql
SELECT
    regions.region_name,
    COUNT(*) AS pixel_count,
    ROUND(AVG(pixels.band_1), 2) AS avg_band_1
FROM my_db.provider.wms__landcover AS pixels
JOIN my_db.provider.wfs__administrative_regions AS regions
    ON ST_WITHIN(
        ST_MAKEPOINT(pixels.x, pixels.y),
        regions.GEOM_WGS84_GEOMETRY
    )
WHERE regions.GEOM_WGS84_GEOMETRY IS NOT NULL
GROUP BY regions.region_name
ORDER BY pixel_count DESC;
```

### Geographic Extent Filter

Filter features within a geographic area:

```sql
SELECT *
FROM my_db.provider.wfs__features
WHERE GEOM_WGS84_GEOMETRY IS NOT NULL
  AND ST_WITHIN(
    TO_GEOGRAPHY(GEOM_WGS84_GEOMETRY, TRUE),
    TO_GEOGRAPHY('POLYGON((24.5 60.0, 25.5 60.0, 25.5 60.5, 24.5 60.5, 24.5 60.0))')
  );
```

### Coverage / Gap Analysis

Find where one dataset is NOT covered by another — for example, administrative
regions with no monitoring station. Same two-stage approach as the spatial joins
(normalized-H3 prefilter, then exact geometry verify — see the H3 Spatial Join
normalization rules), inverted into an anti-join: first establish which regions
ARE covered, then keep the rest:

```sql
-- Administrative regions with no monitoring station inside them (coverage gap)
WITH stations AS (
    SELECT GEOM_WGS84_GEOMETRY,
           H3_CELL_TO_PARENT(h3.value::BIGINT, 3) AS h3_norm
    FROM my_db.fi_syke.wfs__monitoring_stations, LATERAL FLATTEN(h3_indices_coarse) AS h3
    WHERE GEOM_WGS84_GEOMETRY IS NOT NULL
), regions AS (
    SELECT region_name, GEOM_WGS84_GEOMETRY,
           H3_CELL_TO_PARENT(h3.value::BIGINT, 3) AS h3_norm
    FROM my_db.fi_nls.wfs__administrative_regions, LATERAL FLATTEN(h3_indices_coarse) AS h3
    WHERE GEOM_WGS84_GEOMETRY IS NOT NULL
), covered AS (
    SELECT DISTINCT r.region_name
    FROM regions r
    JOIN stations s ON r.h3_norm = s.h3_norm
    WHERE ST_CONTAINS(TO_GEOGRAPHY(r.GEOM_WGS84_GEOMETRY, TRUE), TO_GEOGRAPHY(s.GEOM_WGS84_GEOMETRY, TRUE))
)
SELECT DISTINCT
    r.region_name,
    ROUND(ST_AREA(TO_GEOGRAPHY(r.GEOM_WGS84_GEOMETRY, TRUE)) / 1e6, 2) AS area_sq_km
FROM regions r
WHERE r.region_name NOT IN (SELECT region_name FROM covered)
ORDER BY area_sq_km DESC;
```

---

## Cortex AI Functions with Geospatial Data

Snowflake Cortex AI functions can enrich, classify, translate, and summarize ingested geospatial data directly in SQL.

### Translate Feature Descriptions

European OGC services often have descriptions in Finnish, French, German, etc.:

```sql
SELECT
    dataset_name,
    description AS original,
    AI_TRANSLATE(description, 'fi', 'en') AS english_description
FROM my_db.fi_syke.wfs__monitoring_stations;
```

### Classify Features by Category

```sql
SELECT
    feature_name,
    feature_type,
    AI_CLASSIFY(
        feature_type || ': ' || COALESCE(description, ''),
        ['residential', 'commercial', 'industrial', 'agricultural',
         'forest', 'wetland', 'water body', 'transport infrastructure']
    ) AS land_use_category
FROM my_db.provider.wfs__topographic_features;
```

### Extract Structured Metadata

```sql
SELECT
    dataset_name,
    AI_EXTRACT(
        description,
        'Extract: spatial resolution, temporal coverage, update frequency, data provider'
    ) AS structured_metadata
FROM dataset_catalog;
```

### Summarize Features by Region

Combine H3 aggregation with AI summarization:

```sql
SELECT
    h3.value::STRING AS h3_cell,
    COUNT(*) AS feature_count,
    AI_AGG(
        description,
        'Summarize the types of features found in this area in one sentence'
    ) AS area_summary
FROM my_db.uk_bgs.wfs__geology_625k,
    LATERAL FLATTEN(h3_indices_coarse) AS h3
WHERE description IS NOT NULL
GROUP BY h3_cell
ORDER BY feature_count DESC
LIMIT 20;
```

### Sentiment on Status Descriptions

```sql
SELECT
    station_name,
    status_description,
    AI_SENTIMENT(status_description) AS condition_score
FROM my_db.fi_syke.wfs__environmental_stations
WHERE status_description IS NOT NULL;
```

---

## Common Patterns

### Parse a scalar result
```sql
SELECT PARSE_JSON(SETUP.GDC_TASK('count', NULL)):data:count::INT;
```

### Check if a call succeeded
```sql
SELECT PARSE_JSON(SETUP.GDC_CONFIG('get_warehouse_status', NULL)):ok::BOOLEAN;
```

### End-to-end workflow: discover, connect, ingest, analyze (paid edition)

```sql
-- 1. Search for datasets about a topic
CALL SETUP.GDC_DISCOVER('search', PARSE_JSON('{"q": "geological survey bedrock"}'));

-- 2. Browse the service to see available layers
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://geo.example.com/wfs", "page": 1}'));

-- 3. Save the connection (with authentication if needed)
CALL SETUP.GDC_CONNECTION('upsert', PARSE_JSON('{"uri": "https://geo.example.com/wfs", "type": "WFS", "name_service": "Example WFS"}'));
-- For authenticated services, include credentials:
-- CALL SETUP.GDC_CONNECTION('upsert', PARSE_JSON('{"uri": "https://geo.example.com/wfs", "type": "WFS", "name_service": "Example WFS", "auth_method": "basic", "auth_username": "your-api-key"}'));

-- 4. Create an ingestion task with a daily schedule
CALL SETUP.GDC_TASK('create', PARSE_JSON('{"url": "https://geo.example.com/wfs", "type": "WFS", "dataset": "bedrock_geology", "schedule": "Daily"}'));

-- 5. Check task status (wait for ingestion to complete)
CALL SETUP.GDC_TASK('list', PARSE_JSON('{"page": 1, "length": 5}'));

-- 6. Inspect the ingested table schema
CALL SETUP.GDC_TASK('table_info', PARSE_JSON('{"name": "INGESTION_d29a11586bc041a42c7225f06f275e58"}'));

-- 7. Query the ingested data
SELECT rock_type,
       COUNT(*) AS feature_count,
       ROUND(SUM(ST_AREA(TO_GEOGRAPHY(GEOM_WGS84_GEOMETRY, TRUE)) / 1e6), 1) AS total_area_sq_km
FROM my_db.provider.wfs__bedrock_geology
WHERE GEOM_WGS84_GEOMETRY IS NOT NULL
GROUP BY rock_type
ORDER BY total_area_sq_km DESC;

-- 8. Enrich with AI
SELECT rock_type,
       AI_CLASSIFY(rock_type, ['igneous', 'sedimentary', 'metamorphic']) AS classification,
       COUNT(*) AS features
FROM my_db.provider.wfs__bedrock_geology
GROUP BY rock_type
ORDER BY features DESC;
```

---

## Task Creation Workflow

Before creating an ingestion task, always check whether one already exists for the same dataset. This avoids duplicates and surfaces existing data the user can query immediately.

**Step 1 — Look up existing task by source:**

```sql
CALL SETUP.GDC_TASK('get', PARSE_JSON('{"url": "<url>", "type": "<type>", "dataset": "<layer>"}'));
```

A lookup by `url`, `type` and `dataset` also finds a task that was created with the same address written with or without its trailing parameters. Use the returned `name` for any further action; an action given an address uses it exactly as written.

Parse the result. If `ok` is true and `data` contains a task, go to Step 2. If no task exists, skip to Step 6.

**Step 2 — Assess the existing task:**

Collect the task name from Step 1, then run these queries:

```sql
-- Run history (last ingestion time, success/failure)
CALL SETUP.GDC_TASK('runs', PARSE_JSON('{"name": "<task_name>"}'));

-- Ingestion target table existence and row count
CALL SETUP.GDC_TASK('table_info', PARSE_JSON('{"name": "<task_name>"}'));
```

Note from the Step 1 result: `STATUS` (SUCCESS/FAILED/RETRYING/IN PROGRESS/INACTIVE), `SCHEDULE` (Daily/Weekly/Monthly/N/A), and `ENABLED` (Enabled/Disabled).

**Step 3 — Summarize findings to the user:**

Present a concise summary covering:
- Task name and current state (enabled/suspended)
- Schedule (if any)
- Last successful ingestion (date, or "never" if no successful runs)
- Ingestion target table: exists (with row count and column list) or does not exist

**Step 4 — STOP and let the user choose:**

Offer these options based on the findings:
- **If table exists with data:** "Query existing data" (show table name) or "Re-ingest to refresh data" (`execute`)
- **If task exists but never succeeded:** "Run ingestion now" (`execute`) or "Delete and recreate"
- **If task is suspended:** "Resume task" (`resume`) or "Delete and recreate"

Wait for the user's choice before taking any action.

**Step 5 — Verify dataset is ingestible:**

Before creating a task, confirm the dataset supports ingestion. Check the `is_ingestible` field from the discovery response (`GDC_DISCOVER('navigate')` result). If `is_ingestible` is false, inform the user with the reason from `ingestibility_note`. When the note indicates a size limit (too many pixels or features for a full ingestion), also offer a **scoped subscription** — limiting the area or resolution — as an alternative (see Scoped subscriptions above); for any other reason, do not proceed with task creation.

**Step 6 — Create new task (only when no existing task was found):**

**Always include a `schedule` parameter.** A task created without a schedule is disabled and will never run. **STOP and ask the user** for their preferred schedule (On-demand, Daily, Weekly, or Monthly) before creating. Wait for the user's response. Default to `On-demand` only if the user explicitly says they have no preference. Note: if the installation is on the Free edition (see Editions section), only `On-demand` is supported — do not offer or create Daily, Weekly, or Monthly schedules for a Free edition user.

```sql
CALL SETUP.GDC_TASK('create', PARSE_JSON('{"url": "<url>", "type": "<type>", "dataset": "<layer>", "schedule": "Daily"}'));
```

**Step 7 — After successful task creation:**

1. Confirm the task was created: show task name, schedule, and enabled status
2. Ask: "Would you like me to monitor the ingestion progress?"
3. Do NOT ask "Would you like me to run it now?" — an On-demand task runs immediately after creation, and a Daily/Weekly/Monthly task starts automatically at its next scheduled time; no manual start is needed
4. If the user wants monitoring: poll `GDC_TASK('runs', ...)` periodically and report when status changes from IN PROGRESS to SUCCESS, RETRYING, or FAILED
5. When ingestion succeeds: show the target table name and offer to describe or query the ingested data

**Data availability after creating a task:** the ingested table exists only after a run has **completed** — not at task creation. An On-demand task's first run starts immediately on creation and typically takes minutes (large datasets can take longer); a Daily/Weekly/Monthly task's first run happens at its next scheduled time. Before querying the target table, check the task's status and last successful ingestion with `GDC_TASK('info', ...)`. If the table is not there yet, re-check after a few minutes (using the monitoring guidance above) rather than querying in a tight loop.

---

## Troubleshooting Failed Ingestions

When a user reports a failed ingestion task, follow this diagnostic procedure.

> **Just created the task?** A missing target table right after task creation is not a failure — the table appears only after the first run completes, and a Daily/Weekly/Monthly task's first run happens at its next scheduled time. Check the task with `GDC_TASK('info', ...)` and re-check after a few minutes before diagnosing.

### Available Diagnostic Signals

| Signal | How to Get | What It Tells You |
|--------|-----------|-------------------|
| STATUS = RETRYING | `GDC_TASK('list')` | Task failed but will automatically retry |
| STATUS = FAILED | `GDC_TASK('list')` | Task failed after all retries, auto-disabled |
| STATUS_NOTE on list | `GDC_TASK('list')` | Context for current status — phase, failure description, or retry count |
| STATUS_NOTE on run | `GDC_TASK('runs')` | Execution phase at time of status update |
| ERROR_MESSAGE on failed run | `GDC_TASK('runs')` | Failure description when STATUS = FAILED |
| ROWS_LOADED = 0 on failed run | `GDC_TASK('runs')` | Failure before any data retrieved — connectivity, permissions, or size limit |
| ROWS_LOADED > 0 on failed run | `GDC_TASK('runs')` | Partial data retrieved before failure — timeout or data quality issue |
| No successful runs ever | `GDC_TASK('runs')` full history | Likely persistent issue — incompatible dataset, size limit, or non-standard service |
| Previously succeeded, now failed | `GDC_TASK('runs')` full history | Likely transient issue — data source outage. Re-enabling usually works |
| Run STATUS = SKIPPED | `GDC_TASK('runs')` | The run completed without ingesting data — the Free edition daily run limit (10/day) was reached (resets at midnight UTC); a scoped subscription's selected area contained no data (try a different area, or subscribe to the full dataset); or the Connector received a response it could not use while preparing to load the run's data (nothing was changed on the task and it stays enabled — do not re-create or re-scope it; it tries again at its next run, and an on-demand task is simply run again later; if it persists, contact support). A skipped run still counts toward the Free edition daily limit. `STATUS_NOTE` gives the reason. |
| Run STATUS = CANCELLED | `GDC_TASK('runs')` | The ingestion task was disabled while the run was in progress. Re-enable the task — and for an on-demand task, run it again — to resume tracking; the run then completes normally and the row shows its final outcome. |

### Diagnostic Steps

1. **Get the task status and error message:** `GDC_TASK('list')` — check `STATUS` and `STATUS_NOTE`
2. **Get run history:** `GDC_TASK('runs', ...)` — check `ERROR_MESSAGE`, `STATUS_NOTE`, `ROWS_LOADED`, and the pattern of successes/failures
3. **Verify the data source is reachable:**
   ```sql
   CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"task_name": "<task_name>", "page": 1}'));
   ```
   If this fails or returns no datasets, the data source may be down or misconfigured.
   The Connector can only reach data services on the public internet: an address that points to a private or local network cannot be explored or ingested, and trying again does not help. Use the data service's public web address.
4. **Check configuration prerequisites:**
   ```sql
   SELECT PARSE_JSON(SETUP.GDC_CONFIG('get_warehouse_status', NULL)):data:available::BOOLEAN;
   SELECT PARSE_JSON(SETUP.GDC_CONFIG('get_eai_status', NULL)):data:configured::BOOLEAN;
   ```
5. **Check connection authentication (if the data source requires credentials):**
   ```sql
   CALL SETUP.GDC_CONNECTION('list', PARSE_JSON('{"page": 1, "length": 50}'));
   ```
   Verify that the connection for the data source URL has `AUTH_METHOD` set to `basic`. If not, update it with `GDC_CONNECTION('upsert', ...)` including `auth_method` and `auth_username`. Credentials are write-only — you cannot view stored credentials, only verify that `AUTH_METHOD` is set.

### Checking Service Health Before Ingestion

Before creating tasks for a data source, check its health status:

```sql
CALL SETUP.GDC_DISCOVER('navigate', PARSE_JSON('{"url": "https://geo.example.com/wfs"}'));
```

Inspect the `service_health.status` field in the response. If `DOWN` or `DEGRADED`, warn the user that ingestion may fail or be slow. If the field is absent, the health of the service could not be read this time; ingestion can still be attempted.

### Common Causes and Recommendations

| Cause | Pattern | Recommendation |
|-------|---------|----------------|
| Data source temporarily unavailable | Previously succeeded, now failed | Re-enable the task (`resume`). Most failures resolve on the next run. |
| Network or timeout issues | ROWS_LOADED > 0, intermittent | Re-enable the task. Large or complex datasets may occasionally time out. |
| Dataset exceeds size limits (WCS) | Never succeeded, ROWS_LOADED = 0 | WCS coverages have a maximum size limit. Contact support for geographic subsetting options. |
| Non-standard service behavior | Never succeeded, ROWS_LOADED = 0 | The data source may list datasets that cannot actually be retrieved. Try a different dataset from the same source. |
| Data source address is private or local | STATUS = FAILED, never RETRYING; `STATUS_NOTE` and the run's `ERROR_MESSAGE` end with "Use the public web address of the data service." | The task's data source address points to a private or local network, which the Connector cannot reach. This is permanent: the task is not retried automatically, and `resume` or `execute` fails the same way. `delete` the task, then `create` it again with the data service's public web address as `url`. |
| Data source address does not match the task | `TASK_SOURCE_TYPE_CHECK` = `Review`, never succeeded | Open the task in the Geo Data Connector user interface and choose **Check data source**. If it reports that the dataset was not found, or that the data source may be a different one, suspend the task first (`suspend`: it stops running and keeps its run history and its table), then add the dataset again from the correct data source, and, when the new task works, remove the old task (removing also deletes the task's run history; data it already delivered is kept; note the old task's `TARGET_TABLE` first). If the new task's `TARGET_TABLE` has a different name, the old table is kept but no longer updated; if the name is the same, there is nothing to update and nothing to drop. If you add the dataset from exactly the same address, with the same area and resolution, the suspended task is switched back on and there is no old task to remove. If adding the dataset is refused because a task already exists for it, remove the suspended task first and add the dataset again. If adding the dataset is still refused because a limit has been reached after you suspended the old task, remove the suspended task; removing it frees its place. |
| Application permissions revoked | All tasks failing | Verify Geo Data Connector permissions are intact in Snowsight (Catalog → Apps). |
| Authentication failure | Never succeeded, ROWS_LOADED = 0, source requires API key | Configure authentication via `GDC_CONNECTION('upsert', ...)` with `auth_method: "basic"` and `auth_username`. |
| Free edition daily limit reached | Runs show STATUS = SKIPPED with the daily-limit reason in `STATUS_NOTE` | The 10 runs/day limit was reached. The counter resets at midnight UTC; the next run after reset will proceed normally. No action needed. (A SKIPPED run can also mean a scoped subscription's selected area contained no data, or that the Connector received a response it could not use while preparing to load the run's data — the `STATUS_NOTE` distinguishes them. A skipped run of any kind still counts toward the daily limit.) |

### Important Limitations

- When diagnosis is inconclusive, recommend the user contact the Geo Data Connector support team via the Snowflake Marketplace application page
