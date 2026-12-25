![Database Logger](docs/images/banner.svg)

# experius/module-dblogger

Magento 2 module **Experius_Dblogger** (`Experius_Dblogger`) that stores application log lines in the database and exposes them in the Admin UI and via REST API. Custom code writes structured entries (module, action, message, type, optional context); staff and integrations can browse or manage them without reading filesystem logs.

## Business value / Commercial overview

### Problem and audience

Custom Magento features (imports, feeds, ERP hooks, payment flows, and other integrations) often log to `var/log` files on the server. That is awkward for **shop owners and operations staff** who need a quick view of what ran, what failed, and when—and it usually requires a **developer** or hosting access to read files.

This module addresses that by persisting those log lines in a **database table** with an **Admin grid and detail view**, optional **REST API** access, and **automatic retention** so old rows are pruned. It is a **platform utility**: it does not change the storefront experience for shoppers.

| Audience | How they benefit |
|----------|------------------|
| **Developers / agencies** | Call one helper from custom modules to record Success/Error/Notice/etc. with context; inspect results in Admin or via API instead of SSH and `tail`. |
| **Magento admins** (with the right backend permissions) | Open **System → Tools → Database Logger** to filter and read messages from integrations the project wired up to the logger. |
| **B2C / B2B merchants** | Indirect benefit: faster support and operations when custom work logs through this module—no separate log viewer product is implemented here. |
| **Content editors / catalog managers** | Only involved if they are granted backend roles that include the Database Logger menu and configuration ACL resources. |
| **Storefront customers** | Not applicable—there is **no** `view/frontend` area in this package. |

### Example scenarios (from how the module works)

1. **Nightly import** — A custom module logs `Success` or `Error` with the import name in `action` and stack or payload snippets in `context`. An admin filters the grid by module and date after a failed run.
2. **Long-running job** — Multiple `Notice` lines document steps; retention (`system/dblogger/days`, default 30) and hourly cleanup keep the table bounded.
3. **Integration debugging** — A developer uses `bin/magento experius:dblogger:create` to seed sample types, verifies the grid and detail form, then builds production logging via `Experius\Dblogger\Helper\Log::log()`.
4. **Headless / automation** — An integration with Web API credentials and `Experius_Dblogger::Log_*` permissions posts or searches log entities over REST.

### Where it appears

| Surface | Visible? | Notes |
|---------|----------|--------|
| **Storefront** (Luma, Hyvä, or other) | No | No frontend layouts, templates, or blocks. Theme choice does not affect this module. |
| **Admin** | Yes | Menu, configuration section, log grid, log detail form. |
| **CLI** | Yes | `experius:dblogger:clean` and `experius:dblogger:create`. |
| **REST API** | Yes | `/V1/experius-dblogger/*` routes (authenticated, ACL-gated). |

### Related Experius / merchant dependencies

- `composer.json` declares **no** required packages.
- `etc/module.xml` declares **no** `<sequence>` on other modules.
- Merchants do **not** need other Experius modules for this one to install; other custom modules only “depend” on it if developers choose to inject `Experius\Dblogger\Helper\Log` in their own code.

### Limitations (what this module does **not** do)

- Does **not** replace or redirect Magento’s global **PSR** / `var/log` logging—only code that calls `Helper\Log::log()` writes here (when enabled). If disabled, that helper writes a single **debug** line to the PSR logger instead.
- Does **not** capture core Magento logs, PHP errors, or New Relic-style APM by itself.
- Does **not** show anything to **guest or logged-in customers** on the shop.
- Does **not** send email or Slack notifications; no alerting UI in code.
- Configuration exists only at **Default Config** scope (not per website/store).
- Does **not** ship an `Uninstall` routine or drop the database table on package removal.
- Does **not** ship `i18n/*.csv` translation files; labels use Magento’s inline `translate="true"` / `__()` and fall back to the source strings (English in XML/PHP).

---

## Requirements and compatibility

| Source | Constraint |
|--------|------------|
| `composer.json` `require` | Empty—no PHP version, Magento metapackage, or extension dependencies declared. |
| `etc/module.xml` | Module `Experius_Dblogger`, `setup_version="1.0.1"`; no `<sequence>`. |
| PHP / Magento | Not declared in this repository. CHANGELOG notes a **PHP 8.2** dynamic-property fix in release 1.1.10; choose a Magento version that matches your project’s stack. |
| Storefront theme | **Not applicable**—admin-only UI. No Hyvä- or Luma-specific code. |

Runtime integration assumes a standard Magento 2 admin stack: among others `Magento_Backend`, `Magento_Config`, `Magento_Cron`, `Magento_Ui`, `Magento_Catalog` (admin JS components on the view form), and Web API.

## Installation

```bash
composer require experius/module-dblogger
bin/magento module:enable Experius_Dblogger
bin/magento setup:upgrade
bin/magento cache:flush
```

The `experius_dblogger` table is created or updated from `etc/db_schema.xml` during `setup:upgrade`.

## GDPR anonymization (`smile/gdpr-dump`)

This package ships [`gdpr.yaml`](gdpr.yaml) for [Smile GDPR Dump](https://github.com/Smile-SA/gdpr-dump) 5.x. Log `message` and `context` values can hold personal data, so the profile **truncates** `experius_dblogger` (schema-only in anonymized dumps). No primary keys, foreign keys, or join IDs are rewritten—the table has no inbound foreign keys.

In your Magento 2 project, extend the core template and this module profile (path matches Composer install location):

```yaml
extends:
    - 'magento2'
    - 'vendor/experius/module-dblogger/gdpr.yaml'
version: '2.4.8'
```

Adjust `version` to your Magento release. Run `vendor/bin/gdpr-dump` with your project’s main GDPR config that includes the snippet above.

## Configuration

### Admin navigation

**Stores → Configuration → Advanced → System → Database Logger**

(`etc/adminhtml/system.xml`: section `system`, group `dblogger`, ACL `Experius_Dblogger::config_experius_dblogger`.)

### Config paths (complete)

All fields: `showInDefault="1"`, `showInWebsite="0"`, `showInStore="0"` — **Default Config scope only**.

| Config path | Field ID | Admin label | UI type | Default | Comment (from XML) |
|-------------|----------|-------------|---------|---------|---------------------|
| `system/dblogger/is_enabled` | `is_enabled` | Enable database logger | `select` (`Magento\Config\Model\Config\Source\Enabledisable`) | `1` | Enables logging to database |
| `system/dblogger/days` | `days` | Save logs for X days | `text` | `30` | Number of days logs will be saved |

Defaults are set in `etc/config.xml` under `<default><system><dblogger>…</system></default>`.

**Runtime behavior**

- `Experius\Dblogger\Helper\Log` reads `system/dblogger/is_enabled` at **store** scope via `ScopeConfigInterface` (value is only configurable at default scope in Admin).
- `Experius\Dblogger\Cron\Log` reads `system/dblogger/days`; empty values fall back to **30**; non-numeric values throw `InvalidArgumentException` in the cron class constructor.

---

## Features and usage

### Writing logs from PHP

Inject `Experius\Dblogger\Helper\Log` and call:

```php
$this->logHelper->log(
    string $module,
    string $action,
    string $message,
    string $type,
    string $context = ''
);
```

- **`$type`**: normalized with `ucfirst(strtolower($type))`. The grid column renderer styles **Notice**, **Success**, **Error**, **Warning**, and **Exception**; other values get a neutral badge.
- **`$context`**: optional; stored in `context` (mediumtext).
- **When `is_enabled` is off**: no DB write; message goes to injected `Psr\Log\LoggerInterface::debug()` as `{module}-{type}[{action}]: {message}`.

`cleanLog(int $numberOfDays)` on the same helper deletes rows with `created_at` older than the cutoff and writes a **Notice** log entry about the deletion count.

### Admin UI (screens)

| Screen | Route / action | Page title (controller) | UI component | Layout handle |
|--------|----------------|-------------------------|--------------|---------------|
| Log grid | `experius_dblogger/log/index` | Log | `experius_dblogger_index` | `experius_dblogger_log_index` (+ `styles`, CSS `Experius_Dblogger::css/main.css`) |
| Log detail | `experius_dblogger/log/view` (`log_id` param) | View Log Message | `experius_dblogger_view` | `experius_dblogger_log_view` |

**Menu:** System → Tools → **Database Logger** (`etc/adminhtml/menu.xml`: id `Experius::experius_dblogger`, sort order 9999, parent `Magento_Backend::system_tools`, menu ACL resource `Magento_Backend::content`).

**Grid columns** (`experius_dblogger_index.xml`): Log id (sort desc), Module, Action (`Info` renderer), Context (`Info`), Message (`Textarea`), Type (`Type`), Created at (date range), Actions (**View** → view route).

**Detail form** (`experius_dblogger_view.xml`): fieldset “Log Message” — Module, Type, Created At (read-only catalog disable-on-option inputs); Action, Message, Context (read-only `Experius_Dblogger/js/components/disable-on-option/textarea`). **Back** button: `Block\Adminhtml\Log\View\BackButton`.

**Data providers**

- Grid: `Magento\Framework\View\Element\UiComponent\DataProvider\DataProvider`, name `experius_dblogger_grid_data_source`, primary key `log_id`, `storageConfig.cacheRequests = false` on listing data source.
- Form: `Experius\Dblogger\Model\Log\DataProvider`, registry/persistor key `experius_dblogger_log`, request field `log_id`.

**Controllers:** `Controller\Adminhtml\Log\Index`, `View` — both set active menu `Experius::experius_dblogger` and declare `ADMIN_RESOURCE = 'Experius_Dblogger::top_level'` (this ID is **not** listed in `etc/acl.xml`; menu visibility uses `Magento_Backend::content`).

### REST API (Web API)

Defined in `etc/webapi.xml`:

| HTTP | URL | Service method | ACL resource |
|------|-----|----------------|--------------|
| POST | `/V1/experius-dblogger/log` | `LogRepositoryInterface::save` | `Experius_Dblogger::Log_save` |
| GET | `/V1/experius-dblogger/search` | `LogRepositoryInterface::getList` | `Experius_Dblogger::Log_view` |
| GET | `/V1/experius-dblogger/:logId` | `LogRepositoryInterface::getById` | `Experius_Dblogger::Log_view` |
| PUT | `/V1/experius-dblogger/:logId` | `LogRepositoryInterface::save` | `Experius_Dblogger::Log_update` |
| DELETE | `/V1/experius-dblogger/:logId` | `LogRepositoryInterface::deleteById` | `Experius_Dblogger::Log_delete` |

Payload fields: `Experius\Dblogger\Api\Data\LogInterface` constants — `log_id`, `module`, `action`, `message`, `type`, `context`, `created_at`.

---

## Technical reference

### Module registration

- **Package:** `experius/module-dblogger` (`composer.json`)
- **Component:** `Experius_Dblogger` (`registration.php`)
- **License:** GPL-3.0

### Admin routes

`etc/adminhtml/routes.xml`: router `admin`, front name `experius_dblogger`, module `Experius_Dblogger`.

### Storefront / `view/frontend`

**None.** No frontend layout handles, `.phtml` templates, or storefront JavaScript. Shoppers never see Database Logger output unless custom theme code is added outside this module.

### Admin view assets

| Asset | Purpose |
|-------|---------|
| `view/adminhtml/web/css/main.css` | `.experius-dblogger-log-index .sticky-header` positioning |
| `view/adminhtml/web/js/components/disable-on-option/textarea.js` | Extends `Magento_Ui` textarea with `Magento_Catalog` disable-on-option strategy for read-only detail fields |

Grid uses core `Magento_Ui` grid provider (`mui/index/render`).

### ACL resources (`etc/acl.xml`)

| Resource ID | Title | Typical use |
|-------------|--------|-------------|
| `Experius_Dblogger::Log` | Log | Parent for log CRUD permissions |
| `Experius_Dblogger::Log_save` | Save Log | Web API POST/PUT, saving entities |
| `Experius_Dblogger::Log_delete` | Delete Log | Web API DELETE |
| `Experius_Dblogger::Log_update` | Update Log | Web API PUT |
| `Experius_Dblogger::Log_view` | View Log | Web API GET, reading logs |
| `Experius_Dblogger::config_experius_dblogger` | Database Logger | Stores → Configuration section |

### CLI commands (`etc/di.xml` → `Magento\Framework\Console\CommandList`)

| Command | Class | Description |
|---------|--------|-------------|
| `bin/magento experius:dblogger:clean` | `Console\Command\CleanLogsCommand` | Runs `Cron\Log::cleanLog()`; output `Cleaned Logs` |
| `bin/magento experius:dblogger:create` | `Console\Command\CreateLogsCommand` | Creates six sample rows via `Helper\Log` (five types with context, one without) |

### Cron (`etc/crontab.xml`)

| Job name | Group | Schedule | Instance |
|----------|--------|----------|------------|
| `experius_dblogger_clean_log` | `default` | `0 * * * *` (hourly, minute 0) | `Experius\Dblogger\Cron\Log::cleanLog` |

### Dependency injection (`etc/di.xml`)

**Preferences**

| Interface | Implementation |
|-----------|----------------|
| `Experius\Dblogger\Api\LogRepositoryInterface` | `Experius\Dblogger\Model\LogRepository` |
| `Experius\Dblogger\Api\Data\LogInterface` | `Experius\Dblogger\Model\Log` |
| `Experius\Dblogger\Api\Data\LogSearchResultsInterface` | `Magento\Framework\Api\SearchResults` |

**Virtual type:** `Experius\Dblogger\Model\ResourceModel\Log\Grid\Collection` → `SearchResult` on table `experius_dblogger`, resource model `Experius\Dblogger\Model\ResourceModel\Log\Collection`, registered as `experius_dblogger_grid_data_source` in `CollectionFactory`.

**Plugins:** none in this repository.

**Observers / `events.xml`:** none.

**Model events:** `Experius\Dblogger\Model\Log` sets `$_eventPrefix = 'experius_dblogger_log'` (standard `save_before`, `save_after`, etc., if observers are added elsewhere).

### Database (`etc/db_schema.xml`)

**Table:** `experius_dblogger` (resource `default`, engine `innodb`)

| Column | Declared type | Nullable | Notes |
|--------|---------------|----------|--------|
| `log_id` | int unsigned, identity | no | Primary key |
| `module` | text | no | |
| `action` | text | no | |
| `message` | mediumtext | yes | |
| `type` | text | no | |
| `created_at` | datetime | no | Indexed (`IDX_EXPERIUS_DBLOGGER_CREATED_AT`) |
| `context` | mediumtext | yes | |

Whitelist: `etc/db_schema_whitelist.json`.

**Domain layer:** `Model\Log`, `Model\ResourceModel\Log`, `Model\ResourceModel\Log\Collection`, `Model\LogRepository`, API interfaces under `Api/`.

### Translations

No `i18n/en_US.csv` (or other locale files) in the package. User-visible strings come from:

- `translate="true"` on UI component labels (grid, form),
- `__()` in controllers, actions column, buttons, and messages.

Use Magento’s inline translation or a project-level language pack to localize.

### PHP classes (by area)

| Area | Classes |
|------|---------|
| Admin controllers | `Controller\Adminhtml\Log\Index`, `View` |
| Blocks | `Block\Adminhtml\Log\View\BackButton`, `GenericButton` |
| UI columns | `Ui\Component\Listing\Columns\Column\Info`, `Textarea`, `Type`, `LoggerActions` |
| Cron | `Cron\Log` |
| Helper | `Helper\Log` |
| Console | `Console\Command\CleanLogsCommand`, `CreateLogsCommand` |

---

## Uninstall

```bash
bin/magento module:disable Experius_Dblogger
composer remove experius/module-dblogger
bin/magento setup:upgrade
bin/magento cache:flush
```

No `Setup\Uninstall` or declarative schema uninstall. The `experius_dblogger` table remains until dropped manually.

## Changelog

Release history: [CHANGELOG.md](CHANGELOG.md).

## License

GPL-3.0 — [LICENSE.txt](LICENSE.txt) and `composer.json`.