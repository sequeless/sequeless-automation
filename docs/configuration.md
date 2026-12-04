# Configuration

The `sequeless.automation` properties select the adapter and set its timer, retry and Temporal settings.

| Property | Default | Purpose |
|---|---|---|
| `sequeless.automation.adapter` | None. If you do not set it, no adapter loads. | Selects the adapter: `inprocess` or `temporal`. |
| `sequeless.automation.inprocess.timer-tick-ms` | `100` | Interval in milliseconds between checks for due timers. |
| `sequeless.automation.inprocess.retry-attempts` | `3` | Total webhook delivery attempts, including the first. |
| `sequeless.automation.inprocess.retry-delay` | `200 ms` | Fixed delay between webhook delivery attempts. |
| `sequeless.automation.temporal.task-queue` | `sequeless-actions` | Task queue for the workflows and the worker. |
| `sequeless.automation.temporal.target` | `null`. If you do not set it, the adapter targets `127.0.0.1:7233`. | Temporal server to connect to, as a `host:port` gRPC target. |
| `sequeless.automation.temporal.retry.initial-interval` | `1 s` | First retry delay for an activity. |
| `sequeless.automation.temporal.retry.backoff-coefficient` | `2.0` | Multiplier for each later retry delay. |
| `sequeless.automation.temporal.retry.maximum-attempts` | `5` | Total activity attempts. |
