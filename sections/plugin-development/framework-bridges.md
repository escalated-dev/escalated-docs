# Framework Bridges

Each framework runs plugins through a thin **bridge** that handles subprocess management, route registration, and context proxying. This page documents the bridge configuration and behavior for each framework.

## How bridges work

Escalated plugins run in a shared Node.js subprocess communicating with the host framework over JSON-RPC 2.0 via stdio. The bridge package spawns and manages this process, reads the plugin manifest, registers routes and menu items, and proxies all `ctx.*` calls (database queries, config reads, broadcasts) back to the native ORM.

```
Host Framework              Plugin Process (Node.js)
┌──────────────────┐  JSON-RPC  ┌──────────────────────┐
│ Bridge Package   │◄──────────►│ Plugin Runtime       │
│                  │   stdio    │                      │
│ - Spawn runtime  │            │ ┌──────────────────┐ │
│ - Register routes│            │ │ Slack Plugin    │ │
│ - Proxy ctx.*    │            │ │ Jira Plugin     │ │
│ - Handle events  │            │ │ ... more        │ │
└──────────────────┘            │ └──────────────────┘ │
                                └──────────────────────┘
```

Plugins declare what they need in a **manifest** (`plugin.json`), and the bridge reads this at startup to register routes, menu items, permissions, and event subscriptions automatically — no manual wiring required.

## Plugin store table

Every Escalated installation has a shared `escalated_plugin_store` table (regardless of framework) that persists plugin configuration and metadata:

| Column | Type | Purpose |
|--------|------|---------|
| `id` | int | Primary key |
| `slug` | string | Plugin identifier (must be unique) |
| `name` | string | Display name |
| `description` | string | Short description |
| `enabled` | boolean | Whether the plugin is active |
| `config` | json | Plugin settings (key-value pairs) |
| `manifest` | json | Cached plugin manifest |
| `created_at` | timestamp | Installation time |
| `updated_at` | timestamp | Last modified time |

Configuration values are stored as JSON and accessed in plugins via `ctx.config.get()` and `ctx.config.set()`. The Admin UI renders config fields based on the `config` array in your plugin definition.

---

## Laravel Bridge

**Package:** part of `escalated-dev/escalated-laravel`

The Laravel bridge spawns the Node.js plugin runtime as a subprocess managed by the service container. It communicates with the runtime via JSON-RPC over stdio.

### Installation

The bridge ships with the Laravel package. There is no separate bridge package to install. The Node.js plugin runtime it starts is separate: build it from source as described under "Testing your plugin locally" on the [Getting Started tab](?tab=getting-started) first, or SDK plugins stay disabled.

### Configuration

The bridge is on by default and starts the runtime once its script is there. These are its settings in `config/escalated.php`, under `plugins`:

| Setting | `.env` variable | Default |
|---|---|---|
| `enabled` | `ESCALATED_PLUGINS_ENABLED` | `true` |
| `sdk_enabled` | `ESCALATED_PLUGINS_SDK_ENABLED` | `true` |
| `runtime_command` | `ESCALATED_PLUGINS_RUNTIME_COMMAND` | `node node_modules/@escalated-dev/plugin-runtime/build/bin/escalated-plugins.js` |
| `runtime_cwd` | `ESCALATED_PLUGINS_RUNTIME_CWD` | the application's root folder |

Set `ESCALATED_PLUGINS_RUNTIME_COMMAND` to the runtime you built. `ESCALATED_PLUGINS_ENABLED=false` turns off all plugins, SDK plugins included. With only `ESCALATED_PLUGINS_SDK_ENABLED=false` the bridge does not start the runtime and SDK plugins do not run, without being uninstalled.

### Event handling

The events in the [Hooks tab](?tab=hooks) go both to Laravel plugins and to active SDK plugins. The bridge starts the runtime when a request, job or command needs it, and it ends with that PHP process, so plugins must not keep state in memory between requests.

Plugins send realtime messages with `ctx.broadcast.toChannel()`, `ctx.broadcast.toUser()` and `ctx.broadcast.toTicket()`, which the bridge passes to Laravel's `broadcast()` helper.

---

## Django Bridge

**Package:** part of `escalated-django`

The Django bridge spawns the Node.js runtime as a subprocess and manages it via the Django application lifecycle.

### Installation

The bridge ships with the Django package. There is no separate bridge package to install. The Node.js plugin runtime it starts is separate: build it from source as described under "Testing your plugin locally" on the [Getting Started tab](?tab=getting-started) first, or SDK plugins stay disabled.

This runtime needs a release newer than v0.8.7. v0.8.7 and earlier cannot read its list of plugins: their pages, endpoints, webhooks and scheduled jobs do not work, and event handlers run even for inactive plugins.

### Configuration

The bridge is off by default. Turn it on in the `ESCALATED` setting and point it at the runtime you built:

```python
# settings.py
ESCALATED = {
    # ... your other settings
    "SDK_ENABLED": True,
    "RUNTIME_COMMAND": "node /path/to/escalated-plugin-runtime/build/bin/escalated-plugins.js",
    "RUNTIME_CWD": BASE_DIR,  # working directory of the runtime, BASE_DIR by default
}
```

It also needs `PLUGINS_ENABLED`, which is on by default. With either set to `False` the bridge does not start the runtime and SDK plugins do not run, without being uninstalled.

---

## AdonisJS Bridge

**Package:** part of `@escalated-dev/escalated-adonis`

AdonisJS is unique: plugins load **in-process** directly into the main application. No subprocess, no JSON-RPC, no interprocess overhead.

### Installation

The bridge ships with the AdonisJS package. There is no separate package to install, and it needs no separate runtime: plugins load in the same process.

### In-process mode

In-process plugins have full access to the AdonisJS application instance. They load directly via ES modules:

```typescript
// In your plugin src/index.ts
import { definePlugin } from '@escalated-dev/plugin-sdk'

export default definePlugin({
  name: 'my-plugin',

  // AdonisJS plugins can import native modules directly
  onActivate: async (ctx) => {
    // ctx.app is the AdonisJS application instance
    const db = ctx.app.container.make('lucid.db')
    // Can query directly without JSON-RPC serialization
  },
})
```

### Native context & zero overhead

The `PluginContext` interface is identical across all frameworks, but AdonisJS's implementation calls Lucid ORM directly instead of proxying via JSON-RPC. This means:

- **Zero serialization overhead** — no JSON encoding/decoding of ORM calls
- **Direct database access** — use Lucid models and query builder natively
- **Full transaction support** — participate in application transactions
- **Type safety** — TypeScript types are preserved end-to-end

```typescript
// AdonisJS plugin — direct ORM access
const tickets = await ctx.models.Ticket.where('status', 'open').fetch()

// Same code in Laravel/Django/Rails gets serialized to JSON-RPC
// but produces identical results
```

Plugin behavior is guaranteed identical across all modes — the context contract ensures this.

---

## Rails Bridge

**Package:** part of `escalated`

The Rails bridge spawns the Node.js plugin runtime and manages its lifecycle via Rails initializers and job queue integration.

### Installation

The bridge ships with the Rails package. There is no separate bridge package to install. The Node.js plugin runtime it starts is separate: build it from source as described under "Testing your plugin locally" on the [Getting Started tab](?tab=getting-started) first, or SDK plugins stay disabled.

This runtime needs a release newer than v0.7.20. v0.7.7 to v0.7.20 start it but load none of its plugins. In v0.7.6 and earlier event handlers run, even for inactive plugins, but nothing else a plugin adds works.

### Configuration

The bridge is off by default. Turn it on in the initializer and point it at the runtime you built:

```ruby
# config/initializers/escalated.rb
Escalated.configure do |config|
  # ... your other settings
  config.sdk_plugins_enabled = true
  config.plugin_runtime_command = 'node /path/to/escalated-plugin-runtime/build/bin/escalated-plugins.js'
  config.plugin_runtime_cwd = Rails.root.to_s # working directory of the runtime, Rails.root by default
end
```

With `sdk_plugins_enabled` set to `false` the bridge does not start the runtime and SDK plugins do not run, without being uninstalled.

### Event handling

The events in the [Hooks tab](?tab=hooks) go both to Rails event handlers and to active SDK plugins. The bridge starts the runtime when the application boots, and restarts it if it stops.
