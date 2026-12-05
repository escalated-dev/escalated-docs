# Scheduling

The configuration keys, routes, gates, and commands shown here describe the Laravel adapter unless a framework is named. Use your adapter source for its corresponding API and defaults.

Escalated's SLA checks, escalation rules, time-based automations and snooze wake-ups run as scheduled commands. If they never run, none of those things happen.

## Register the commands

`php artisan escalated:install` sets `ESCALATED_SCHEDULE_AUTO_REGISTER=true` in your `.env`. With it on, the package adds its own commands to the Laravel scheduler, so the only thing your server needs is the standard cron entry for `schedule:run`:

```bash
* * * * * cd /path/to/your-app && php artisan schedule:run >> /dev/null 2>&1
```

Check the result with:

```bash
php artisan schedule:list
```

If you installed before auto-registration existed, add `ESCALATED_SCHEDULE_AUTO_REGISTER=true` to `.env` yourself. If you have published `config/escalated.php`, make sure it reads `'auto_register' => (bool) env('ESCALATED_SCHEDULE_AUTO_REGISTER', false)` under `scheduling`; `escalated:install` warns when the published file sets the value some other way.

Admin > Settings and Reports show a warning when `escalated:check-sla` has not run for 15 minutes.

## What gets scheduled

Always:

| Command | Runs | Purpose |
|---|---|---|
| `escalated:check-sla` | every minute | Checks open tickets against SLA policies and dispatches `SlaBreached` events |
| `escalated:process-delayed-actions` | every minute | Runs workflow actions that were queued with a delay |
| `escalated:wake-snoozed-tickets` | every minute | Returns snoozed tickets to the queue when their snooze ends |
| `escalated:evaluate-escalations` | every five minutes | Runs escalation rules against matching tickets |
| `escalated:run-automations` | every five minutes | Runs time-based automation rules against eligible tickets |
| `escalated:close-resolved` | daily | Closes tickets that have stayed resolved for the configured number of days |
| `escalated:purge-activities` | weekly | Deletes activity log entries older than the retention period |

Only while the feature is on:

| Command | Runs | Turned on by |
|---|---|---|
| `escalated:plugins:cron` | every minute | Plugins and the plugin SDK (on by default; skipped in multi-tenant mode) |
| `escalated:slack:process` | every minute | `escalated.slack.enabled` |
| `escalated:close-idle-chats`, `escalated:cleanup-abandoned-chats` | every minute | `escalated.chat.enabled` |
| `escalated:newsletters:dispatch` | every minute | `escalated.enable_newsletters` |
| `escalated:poll-imap` | every minute | Inbound email on the `imap` adapter |

## Data retention

`escalated:purge-expired` purges tickets, attachments and audit logs according to your retention settings. It is not registered automatically, because deleting data should be a deliberate choice. If you use retention policies, schedule it yourself:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('escalated:purge-expired')->daily();
```

## Registering commands by hand

To control the frequencies yourself, leave `ESCALATED_SCHEDULE_AUTO_REGISTER` off and add the commands from the tables above with `Schedule::command(...)` in `routes/console.php`. Do not do both, or every command runs twice.
