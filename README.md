# experius/module-dblogger

Magento 2 module **Experius_Dblogger** that stores application log lines in the database instead of (or in addition to) flat log files, and exposes them in the Admin UI and via REST API. Use it from custom modules to record structured log entries (module, action, message, type, and optional context) that merchants and developers can browse, filter, and inspect without reading filesystem logs.

## Requirements

| Source | Constraint |
|--------|------------|
| `composer.json` `require` | No PHP, Magento, or package dependencies are declared. |
| `etc/module.xml` | No `<sequence>` module dependencies. |

Your project must run a compatible Magento 2 instance with standard core modules (`Magento_Backend`, `Magento_Config`, `Magento_Cron`, `Magento_Ui`, Web API stack, and so on) that this module integrates with.

## Installation

```bash
composer require experius/module-dblogger
bin/magento module:enable Experius_Dblogger
bin/magento setup:upgrade
bin/magento cache:flush
```

The `experius_dblogger` table is created or updated via `etc/db_schema.xml` during `setup:upgrade`.

## Configuration

**Admin path:** Stores → Configuration → **Advanced** → **System** → **Database Logger**

Configuration is available only at **Default Config** scope (`showInStore="0"` and `showInWebsite="0"` in `system.xml`).

| Config path | Label | Default | Notes |
|-------------|--------|---------|--------|
| `system/dblogger/is_enabled` | Enable database logger | `1` (enabled) | From `etc/config.xml`. When disabled, `Experius\Dblogger\Helper\Log::log()` writes a debug line to the PSR logger instead of saving to the database. |
| `system/dblogger/days` | Save logs for X days | `30` | Retention for automatic cleanup (cron and CLI). If empty at runtime, cron logic falls back to `30` days. |

**ACL:** Configuration requires `Experius_Dblogger::config_experius_dblogger` (title **Database Logger** under Stores → Settings → Configuration).

## Features and usage

### Writing logs from PHP

Inject `Experius\Dblogger\Helper\Log` and call `log()`:

```php
$this->logHelper->log(
    string $module,   // e.g. 'MyVendor_MyModule'
    string $action,   // function or action name
    string $message,  // log text
    string $type,     // e.g. Success, Error, Notice, Exception, Warning
    string $context = '' // optional extra data (mediumtext in DB)
);
```

The helper normalizes `$type` with `ucfirst(strtolower($type))`. The admin grid highlights these types with colors: **Notice**, **Success**, **Error**, **Warning**, and **Exception** (see `Ui\Component\Listing\Columns\Column\Type`).

### Admin UI

- **Menu:** System → Tools → **Database Logger** (`experius_dblogger/log/index`).
- **Grid:** Lists `log_id`, module, action, context, message, type, and created at; supports filters and a per-row **View** action.
- **Detail:** Read-only view for a single log entry (`experius_dblogger/log/view`).

Admin log ACL resources (under **Log**): `Experius_Dblogger::Log_save`, `Log_delete`, `Log_update`, `Log_view`.

### REST API

| Method | URL | Service | ACL resource |
|--------|-----|---------|----------------|
| `POST` | `/V1/experius-dblogger/log` | `LogRepositoryInterface::save` | `Experius_Dblogger::Log_save` |
| `GET` | `/V1/experius-dblogger/search` | `LogRepositoryInterface::getList` | `Experius_Dblogger::Log_view` |
| `GET` | `/V1/experius-dblogger/:logId` | `LogRepositoryInterface::getById` | `Experius_Dblogger::Log_view` |
| `PUT` | `/V1/experius-dblogger/:logId` | `LogRepositoryInterface::save` | `Experius_Dblogger::Log_update` |
| `DELETE` | `/V1/experius-dblogger/:logId` | `LogRepositoryInterface::deleteById` | `Experius_Dblogger::Log_delete` |

Entity fields match `Experius\Dblogger\Api\Data\LogInterface`: `log_id`, `module`, `action`, `message`, `type`, `context`, `created_at`.

### Model events

`Experius\Dblogger\Model\Log` uses event prefix `experius_dblogger_log` (standard Magento model events apply).

## CLI commands

| Command | Description |
|---------|-------------|
| `bin/magento experius:dblogger:clean` | Deletes log records older than the configured retention (same logic as the cron job; default 30 days). |
| `bin/magento experius:dblogger:create` | Creates sample log entries (for testing). |

## Cron

| Job name | Schedule | Class::method |
|----------|----------|----------------|
| `experius_dblogger_clean_log` | `0 * * * *` (hourly, at minute 0) | `Experius\Dblogger\Cron\Log::cleanLog` |

Removes rows from `experius_dblogger` where `created_at` is older than `system/dblogger/days`. After cleanup, the helper logs a **Notice** entry describing how many rows were deleted.

## Dependency injection (preferences)

From `etc/di.xml`:

- `Experius\Dblogger\Api\LogRepositoryInterface` → `Experius\Dblogger\Model\LogRepository`
- `Experius\Dblogger\Api\Data\LogInterface` → `Experius\Dblogger\Model\Log`
- `Experius\Dblogger\Api\Data\LogSearchResultsInterface` → `Magento\Framework\Api\SearchResults`

Grid collection virtual type `Experius\Dblogger\Model\ResourceModel\Log\Grid\Collection` is registered for UI data provider `experius_dblogger_grid_data_source`.

There are **no** plugins, observers, or global `events.xml` in this package.

## Database

**Table:** `experius_dblogger`

| Column | Type | Notes |
|--------|------|--------|
| `log_id` | int, PK, auto increment | Entity ID |
| `module` | text | Required |
| `action` | text | Required |
| `message` | mediumtext | Nullable |
| `type` | text | Required |
| `created_at` | datetime | Required |
| `context` | mediumtext | Nullable |

Index: `IDX_EXPERIUS_DBLOGGER_CREATED_AT` on `created_at`.

## Uninstall

```bash
bin/magento module:disable Experius_Dblogger
composer remove experius/module-dblogger
bin/magento setup:upgrade
bin/magento cache:flush
```

This module does not ship an `Uninstall` class or declarative uninstall schema. Removing the package does not drop `experius_dblogger`; delete that table manually if you no longer need the data.

## Changelog

Release history is maintained in [CHANGELOG.md](CHANGELOG.md).

## License

GPL-3.0 — see [LICENSE.txt](LICENSE.txt) and `composer.json`.