<div align="center">

# T3 Notice

**A refined, standalone notification system for FiveM.**

No framework. No dependencies. Drop it in, start it, and notify.

[![FiveM](https://img.shields.io/badge/FiveM-Resource-FF6B00?style=for-the-badge&labelColor=1B1D21)](https://fivem.net)
[![Lua](https://img.shields.io/badge/Lua-Scripting-2C2D72?style=for-the-badge&labelColor=1B1D21)](https://www.lua.org)
[![Version](https://img.shields.io/badge/Version-1.0.0-4FB477?style=for-the-badge&labelColor=1B1D21)](#)
[![License](https://img.shields.io/badge/License-MIT-9B7BF0?style=for-the-badge&labelColor=1B1D21)](LICENSE)

</div>

---

![T3 Notice — notification preview](preview/preview-all.png)

## Overview

T3 Notice is a lightweight UI resource that renders clean, GTA-native notifications on screen. It runs completely standalone — every script, framework or resource can trigger alerts through a single client export or a server event, with no bridge, database or framework setup required.

## Highlights

- **Six notification types** — `success`, `info`, `warning`, `error`, `alert`, `notification`, each with its own accent color.
- **Smooth motion** — GTA-style slide-in and slide-out animations, with fade variants included.
- **Countdown progress bar** — a slim accent bar shows exactly how long a notification will stay on screen.
- **Flexible dismissal** — dismiss by clicking, closing with the button, or letting it time out.
- **Smart queuing** — independent queues with a configurable maximum of visible notifications per queue.
- **Multiple layouts** — 11 built-in screen positions to anchor notifications wherever your UI needs them.
- **Rich content** — notification text supports HTML formatting.
- **Zero dependencies** — no ESX, QBCore, ox_lib or any other library required.

## Notification Types

| Type | Accent | Typical use |
| --- | --- | --- |
| `success` | `#4FB477` | Completed actions, confirmations |
| `info` | `#E8A33C` | General information, tips |
| `warning` | `#E8A33C` | Cautions, upcoming changes |
| `error` | `#E5484D` | Failures, denied actions |
| `alert` | `#FFFFFF` | High-priority announcements |
| `notification` | `#9B7BF0` | Neutral messages, server notices |

## Preview

| Success | Info |
| --- | --- |
| ![Success](preview/preview-success.png) | ![Info](preview/preview-info.png) |

| Warning | Error |
| --- | --- |
| ![Warning](preview/preview-warning.png) | ![Error](preview/preview-error.png) |

| Alert | Notification |
| --- | --- |
| ![Alert](preview/preview-alert.png) | ![Notification](preview/preview-notification.png) |

## Installation

1. Drop the `T3-Notice` folder into your server's `resources` directory.
2. Add the following line to your `server.cfg`:

```cfg
ensure T3-Notice
```

3. Restart your server — that's it.

## Usage

### Client-side export

```lua
exports['T3-Notice']:SendNotification({
    text = 'Vehicle parked in your garage',
    type = 'success',
    timeout = 5000
})
```

### Server-side event

```lua
TriggerClientEvent('T3-Notice:SendNotification', source, {
    text = 'Server restart in 10 minutes',
    type = 'notification'
})
```

### Queue limit

Set the maximum number of visible notifications for a queue:

```lua
exports['T3-Notice']:SetQueueMax('global', 5)
```

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `string` | `Empty Notification` | Notification content (supports HTML) |
| `type` | `string` | `success` | `success` / `info` / `warning` / `error` / `alert` / `notification` |
| `layout` | `string` | `topRight` | Screen anchor: `top`, `topLeft`, `topCenter`, `topRight`, `bottom`, `bottomLeft`, `bottomCenter`, `bottomRight`, `center`, `centerLeft`, `centerRight` |
| `theme` | `string` | `gta` | Visual theme (built-in GTA dark theme) |
| `timeout` | `number` | `5000` | Auto-dismiss delay in ms (`0` = stays until dismissed) |
| `progressBar` | `boolean` | `true` | Show the countdown progress bar |
| `closeWith` | `table` | `{ "click", "button" }` | Dismiss methods (`click`, `button`) |
| `queue` | `string` | `global` | Queue name used for stacking |
| `modal` | `boolean` | `false` | Block interaction with the page behind the notification |
| `id` | `string` / `boolean` | `false` | Unique notification ID |
| `force` | `boolean` | `false` | Show even if a notification with the same ID exists |
| `killer` | `boolean` | `false` | Close all other notifications before showing |
| `container` | `string` / `boolean` | `false` | Custom container for the notification |
| `animation` | `table` | GTA slide effects | Custom `open` / `close` animation classes |
| `sounds` | `table` | — | Sound configuration (`volume`, `conditions`, `sources`) |

## Project Structure

```text
T3-Notice/
├── fxmanifest.lua        # Resource manifest
├── cl_notice.lua         # Client exports, events & defaults
├── html/
│   ├── index.html        # NUI entry point
│   ├── notice.js         # NUI bridge
│   ├── noty.js           # Notification engine
│   ├── noty.css          # Layouts
│   ├── themes.css        # GTA theme & animations
│   └── jquery.js         # DOM helper
└── preview/              # Screenshots
```

## License

Released under the [MIT License](LICENSE). Use it freely in personal and commercial projects.
