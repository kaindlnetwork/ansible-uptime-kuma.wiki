# lucasheld.uptime_kuma.notification module — Manages notifications

> **Note**  
> This module is part of the `lucasheld.uptime_kuma` collection.

---

## Synopsis

Manages notifications in Uptime Kuma.

All notification provider properties supported by the  
[`uptime-kuma-api`](https://uptime-kuma-api.readthedocs.io/en/latest/api.html#uptime_kuma_api.UptimeKumaApi.edit_notification)  
are supported as module arguments.

This module can:

- create notifications
- update existing notifications
- delete notifications
- configure **all supported notification providers** (Telegram, Slack, Discord, SMTP, PagerDuty, etc.)

---

## Requirements

The following requirements are needed on the host executing this module:

- `uptime-kuma-api`

---

## Parameters

### Connection & Authentication

| Parameter | Type | Description |
|---------|------|-------------|
| `api_url` | string | Uptime Kuma URL. Default: `http://127.0.0.1:3001` |
| `api_username` | string | Username (if authentication enabled). |
| `api_password` | string | Password (if authentication enabled). |
| `api_token` | string | API token (alternative to username/password). |
| `api_headers` | dict | Headers passed to the socket.io connection. |
| `api_timeout` | float | Connection and response timeout. Default: `10` |
| `api_wait_events` | float | Time to wait for socket.io events. Default: `0.2` |
| `api_ssl_verify` | boolean | Verify SSL certificates. Default: `yes` |

---

### Notification Identification

| Parameter | Type | Description |
|---------|------|-------------|
| `id` | integer | ID of the notification. Required if `name` is not set. |
| `name` | string | Name of the notification. Required if `id` is not set. |

---

### Notification Settings

| Parameter | Type | Description |
|---------|------|-------------|
| `type` | string | Notification provider type (e.g. `telegram`, `slack`, `discord`, `smtp`, …). |
| `isDefault` | boolean | Set notification as default. |
| `applyExisting` | boolean | Apply notification to all existing monitors. |
| `state` | string | `present` to create/update, `absent` to delete. Default: `present`. |

---

### Provider-specific Parameters

This module **dynamically supports all notification provider options** defined by Uptime Kuma.

That includes (but is not limited to):

- Telegram
- Slack
- Discord
- SMTP
- PagerDuty
- OpsGenie
- Pushbullet
- Pushover
- NTFY
- Webhook
- Signal
- Matrix
- Gotify
- Twilio
- Teams
- many more…

> ⚠️ **Important**  
> The exact parameters depend on the selected `type`.  
> All parameters supported by `uptime-kuma-api` for `add_notification` and `edit_notification`
> can be used **directly as Ansible module arguments**.

For a full and always up-to-date list, see:  
👉 https://uptime-kuma-api.readthedocs.io/en/latest/api.html#uptime_kuma_api.UptimeKumaApi.edit_notification

Sensitive parameters (e.g. passwords, tokens) are automatically marked as `no_log`.

---

## Examples

### Add notification

```yaml
- name: Add Telegram notification
  lucasheld.uptime_kuma.notification:
    api_url: http://127.0.0.1:3001
    api_username: admin
    api_password: secret123
    name: Notification 1
    type: telegram
    isDefault: false
    applyExisting: false
    telegramBotToken: "1111"
    telegramChatID: "2222"
    state: present
```
### Edit notification

```yaml
- name: Edit Telegram notification
  lucasheld.uptime_kuma.notification:
    api_url: http://127.0.0.1:3001
    api_username: admin
    api_password: secret123
    name: Notification 1
    type: telegram
    telegramBotToken: "6666"
    telegramChatID: "7777"
    state: present
```
### Remove notification

```yaml
- name: Remove notification
  lucasheld.uptime_kuma.notification:
    api_url: http://127.0.0.1:3001
    api_username: admin
    api_password: secret123
    name: Notification 1
    state: absent
```
### Authors

Fabian Kaindl

### Collection Links

Issue Tracker

Repository (Sources)