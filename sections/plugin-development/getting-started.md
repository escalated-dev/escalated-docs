# Getting Started

## Install the SDK

```bash
npm install @escalated-dev/plugin-sdk
```

For TypeScript projects (recommended), also install the TypeScript compiler:

```bash
npm install -D typescript
```

Build the plugin as an ES module. Set `"type": "module"` and `"main": "dist/index.js"` in `package.json`, and compile with this `tsconfig.json`:

```json
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "target": "ES2022",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true
  },
  "include": ["src"]
}
```

## Create your first plugin

All plugins are defined with `definePlugin()`. Create `src/index.ts`:

```typescript
import { definePlugin } from '@escalated-dev/plugin-sdk'

export default definePlugin({
  name: 'my-plugin',
  version: '0.1.0',
  description: 'My first Escalated plugin',

  // Configuration fields — rendered in Admin UI, stored as JSON
  config: [
    { name: 'api_key', label: 'API Key', type: 'password', required: true },
    { name: 'notify_channel', label: 'Notify Channel', type: 'text' },
  ],

  onActivate: async (ctx) => {
    // Runs when the plugin is activated in the Admin UI
    // Set up defaults, seed initial config, etc.
    const config = await ctx.config.all()
    if (!config.notify_channel) {
      await ctx.config.set({ notify_channel: '#support' })
    }
  },

  onDeactivate: async (ctx) => {
    // Runs when the plugin is deactivated — clean up resources
  },

  actions: {
    'ticket.created': async (event, ctx) => {
      const ticket = event as { id: number | string; title: string }
      ctx.log.info('New ticket', { id: ticket.id, title: ticket.title })
      const settings = await ctx.config.all()
      if (!settings.api_key) return
      // Call your external service here...
    },
  },
})
```

Build it with `npx tsc`.

## Config fields

The `config` array defines the settings form shown in the Admin UI. Each field is stored as JSON and accessible via `ctx.config`.

| Type | Renders as | Example use |
|------|-----------|-------------|
| `text` | Text input | Domain, channel name |
| `password` | Masked input | API tokens, secrets |
| `number` | Number input | Timeout values |
| `boolean` | Toggle switch | Enable/disable features |
| `select` | Dropdown | `{ type: 'select', options: [{value, label}] }` |
| `multiselect` | Multi-select | Event type selection |
| `textarea` | Textarea | Templates, message formats |
| `json` | Code editor | Complex configuration objects |
| `url` | URL input with validation | Webhook URLs, API base URLs |

Example with multiple field types:

```typescript
config: [
  { name: 'bot_token', label: 'Bot Token', type: 'password', required: true },
  { name: 'channel', label: 'Default Channel', type: 'text' },
  { name: 'notify_on', label: 'Notify On', type: 'multiselect', options: [
    { value: 'ticket.created', label: 'New Ticket' },
    { value: 'ticket.assigned', label: 'Assignment' },
    { value: 'reply.created', label: 'New Reply' },
  ]},
  { name: 'enabled', label: 'Enable Notifications', type: 'boolean' },
],
```

## Testing your plugin locally

Build the runtime from source and install the local package in your development project. The runtime is not published on npm:

```bash
git clone https://github.com/escalated-dev/escalated-plugin-runtime.git
cd escalated-plugin-runtime
npm ci
npm run build
```

Run your plugin against a local Escalated instance by pointing the bridge at the runtime you built. For Laravel:

```bash
# In your Laravel .env
ESCALATED_PLUGINS_RUNTIME_COMMAND="node /path/to/escalated-plugin-runtime/build/bin/escalated-plugins.js"
# The folder the runtime looks for plugins in. The application's root by default.
ESCALATED_PLUGINS_RUNTIME_CWD=/path/to/dev-folder
```

The settings of the other frameworks are on the [Framework Bridges tab](?tab=framework-bridges).

In that folder the runtime loads every plugin in `plugins/` and every installed `@escalated-dev/plugin-*` package in `node_modules`. Build your plugin and copy its folder, with `package.json`, the build output and `node_modules`, to `plugins/my-plugin`. The runtime does not follow symlinks there.

AdonisJS does not use the runtime. It loads plugins from the application's `node_modules` only: folders named `escalated-plugin-*`, and `plugin-*` inside `@escalated-dev`. Name your package `escalated-plugin-my-plugin` and run `npm install /path/to/my-plugin` in the application.

The runtime skips a plugin when the file `main` names does not exist or its default export is not the result of `definePlugin()`.

Restart the runtime after each change. Laravel also caches the list of plugins for up to a day, so clear that entry after adding a local one or changing its pages, endpoints or webhooks:

```bash
php artisan cache:forget escalated.plugin_bridge.manifests
```

If the admin Plugins page lists the plugin as inactive, activate it there. Then create a ticket: the example plugin writes "New ticket" to the log.

To run the runtime on its own, give it that folder. It reads and writes JSON-RPC messages on stdin and stdout:

```bash
node build/bin/escalated-plugins.js /path/to/dev-folder
```
