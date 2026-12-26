# T3 Notice

A lightweight, standalone notification resource for FiveM. No framework required — drop it in, start it, and call it from any script.

![Preview](preview/preview-all.png)

## Features

- Six notification types with unique accent colors: success, info, warning, error, alert, notification
- Slide-in / slide-out animations with countdown progress bar
- Click anywhere or use the close button to dismiss
- Per-queue stacking with configurable max visible notifications
- Zero dependencies, zero framework requirements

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

1. Drop the `T3-Notice` folder into your `resources` directory
2. Add `ensure T3-Notice` to your `server.cfg`
3. Restart the server

## Usage

### Client-side (export)

```lua
exports['T3-Notice']:SendNotification({
    text = 'Vehicle parked in your garage',
    type = 'success',
    timeout = 5000
})
```

### Server-side (event)

```lua
TriggerClientEvent('T3-Notice:SendNotification', source, {
    text = 'Server restart in 10 minutes',
    type = 'notification'
})
```

### Queue limit

```lua
exports['T3-Notice']:SetQueueMax('global', 5)
```

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | string | `Empty Notification` | Notification content (supports HTML) |
| `type` | string | `success` | `success` / `info` / `warning` / `error` / `alert` / `notification` |
| `layout` | string | `topRight` | Screen position of the notification stack |
| `timeout` | number | `5000` | Auto-dismiss delay in ms (`0` = sticky) |
| `progressBar` | boolean | `true` | Show the countdown progress bar |
| `closeWith` | table | `{ "click", "button" }` | Dismiss methods |
| `queue` | string | `global` | Queue name for stacking |
| `modal` | boolean | `false` | Block the page behind the notification |

## License

All rights reserved. © Tsinghua University
