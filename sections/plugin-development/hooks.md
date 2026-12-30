# Hooks

Hooks are the primary way plugins interact with Escalated's event system. There are two kinds: **actions** (fire-and-forget) and **filters** (data transformation).

## Actions

Actions are event handlers that run when something happens in Escalated. They are fire-and-forget — the host dispatches the event and does not wait for a meaningful return value. If an action handler throws, the error is logged but does not affect the host.

```typescript
actions: {
  'ticket.created': async (event, ctx) => {
    const ticket = event as { title: string }
    await ctx.http.post('https://example.com/notify', {
      json: { text: `New ticket: ${ticket.title}` },
    })
  },
  'ticket.assigned': async (event, ctx) => {
    const ticket = event as { id: number | string; agent_id: number | string }
    ctx.log.info('Ticket assigned', { ticketId: ticket.id, agentId: ticket.agent_id })
  },
},
```

In TypeScript, `event` and the value a filter receives have the type `unknown`. Cast them to the fields you use, as these examples do.

**Default timeout:** 30 seconds. If an action handler exceeds this, a warning is logged and the handler is abandoned.

## Filters

Filters intercept data as it flows through Escalated and must return a (possibly modified) value. They are chained sequentially — the output of one plugin's filter feeds into the next.

```typescript
filters: {
  // Shorthand — priority defaults to 10
  'notification.channels': (channels, ctx) => [
    ...(channels as object[]),
    { id: 'slack', name: 'Slack', icon: 'slack', enabled: true },
  ],

  // Explicit priority — lower runs first
  'ticket.actions': {
    priority: 5,
    handler: (actions, ctx) => [
      ...(actions as object[]),
      { id: 'create-jira', label: 'Create Jira Issue', icon: 'jira' },
    ],
  },
},
```

### Filter priority and chaining

Filters with lower priority numbers run first (default is 10). When multiple plugins register for the same filter, the output of each feeds into the next:

```
Plugin A (priority 5):  channels = handler(channels)  → [email, slack]
Plugin B (priority 10): channels = handler(channels)  → [email, slack, sms]
Plugin C (priority 20): channels = handler(channels)  → [email, slack, sms, whatsapp]
```

**Default timeout:** 5 seconds. If a filter handler times out, the unmodified value is passed through and a warning is logged.

## Plugin-to-plugin communication

Plugins can emit custom actions that other plugins listen to, enabling cross-plugin workflows:

```typescript
// In the Jira plugin — emit a custom action after creating an issue
actions: {
  'ticket.created': async (event, ctx) => {
    const ticket = event as { id: number | string; title: string }
    const issue = await createJiraIssue(ticket)
    // Emit a custom action — other plugins can listen
    await ctx.emit('jira.issue.created', { ticketId: ticket.id, issueKey: issue.key })
  },
},

// In the Slack plugin — listen to Jira's custom action
actions: {
  'jira.issue.created': async (event, ctx) => {
    const link = event as { ticketId: number | string; issueKey: string }
    await postToSlack(`Jira issue ${link.issueKey} linked to ticket ${link.ticketId}`)
  },
},
```

Custom hooks must be namespaced with the plugin name prefix (e.g., `jira.*`, `slack.*`). The runtime routes `ctx.emit()` calls to all plugins that have registered a handler for that hook.

## Available hooks

### Action hooks

Every ticket event in this table carries the ticket's fields at the top level and again under `ticket`: `id`, `reference`, `subject` (also as `title`), `description`, `status`, `priority`, `channel`, `ticket_type`, `department_id`, `assigned_to`, `requester_id`, `contact_id`, `metadata`, `created_at` and `updated_at`. The table lists what an event adds.

| Hook | Also contains | Description |
|------|-----------|-------------|
| `ticket.created` | | New ticket submitted |
| `ticket.updated` | `changes` with the new values (Django only) | Ticket fields changed |
| `ticket.assigned` | `agent_id` | Agent assigned or reassigned |
| `ticket.unassigned` | `previous_agent_id` | Assignment removed |
| `ticket.status_changed` | `old_status`, `new_status` | Status transition |
| `ticket.priority_changed` | `old_priority`, `new_priority` | Priority updated |
| `ticket.department_changed` | `old_department_id`, `new_department_id` | Ticket moved to another department |
| `ticket.tag_added`, `ticket.tag_removed` | `tag` with `id`, `name`, `slug` | Tag added or removed |
| `ticket.resolved` | | Ticket marked resolved |
| `ticket.closed` | | Ticket closed |
| `ticket.reopened` | | Ticket moved back to active state |
| `ticket.escalated` | `reason` (not on Rails) | Ticket escalated |
| `sla.warning` | `type`, `minutes_remaining` (not on Rails) | Ticket approaching an SLA deadline |
| `sla.breached` | `type` | SLA deadline missed |

Reply events carry the reply's fields at the top level and again under `reply`: `id`, `ticket_id`, `body`, `type`, `is_internal`, `author_id`, `created_at` and `updated_at`. The ticket is under `ticket`.

| Hook | Description |
|------|-------------|
| `reply.created` | Public reply added |
| `note.created` | Internal note added |

### Filter hooks

| Hook | Value type | Description |
|------|-----------|-------------|
| `notification.channels` | `Channel[]` | Notification channel list (email, SMS, etc.) |
| `ticket.actions` | `Action[]` | Action buttons in the ticket view |
| `ticket.sidebar_tabs` | `Tab[]` | Tabs shown in the ticket sidebar |
| `dashboard.widgets` | `Widget[]` | Available dashboard widgets |
| `reply.body` | `string` | Reply body before sending (e.g., append signatures) |
