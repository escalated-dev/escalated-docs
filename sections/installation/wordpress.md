## 1. Install the plugin

Download [`escalated.zip`](https://github.com/escalated-dev/escalated-wordpress/releases/latest/download/escalated.zip) from the latest GitHub release. In wp-admin, go to **Plugins -> Add New -> Upload Plugin**, upload the ZIP and activate **Escalated**. The release ZIP already includes the Composer dependencies.

The plugin needs WordPress 6.0+ and PHP 8.1+. It is not in the WordPress.org directory.

To install from source instead, clone the repository into `wp-content/plugins` and install its dependencies before activating:

```bash
cd wp-content/plugins
git clone https://github.com/escalated-dev/escalated-wordpress.git escalated
cd escalated
composer install --no-dev
```

## 2. Configure settings

Navigate to **Escalated -> Settings** in wp-admin to configure departments, SLA policies, escalation rules, and email channels.

## 3. Schedule the recurring jobs

This step is required. WP-Cron only runs when someone visits the site, so add a system cron job that runs it every minute:

```bash
* * * * * wp cron event run --due-now --path=/path/to/wordpress
```

Without it, SLA checks, escalation rules, automations and snooze wake-ups stop whenever the site is quiet. Then check the setup:

```bash
wp escalated doctor
```

It exits non-zero if a scheduled event is missing or the scheduler has not run for 15 minutes.

## 4. Add shortcodes

Place shortcodes on any page to give customers a support portal:

```shortcodes
[escalated_tickets]        // Ticket list
[escalated_create_ticket]  // New ticket form
[escalated_view_ticket]    // Ticket detail
[escalated_guest_create]   // Ticket form for visitors without an account
```

Guest tickets are on by default and limited to five per IP address per minute.

> **Note:** The WordPress plugin is self-contained -- it does not use Inertia.js. All UI is rendered via native WordPress admin screens and shortcode-powered frontend templates.
