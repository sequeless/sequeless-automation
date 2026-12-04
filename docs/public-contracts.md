# Public contracts

This page lists the ports that the host and the adapters call. It also lists the value types that the `automation-api` module defines.

| Port | Method | Implemented by | Called by |
|---|---|---|---|
| `AutomationPort` | `ingest(Scope, StoreEvent)` | Adapter | Host |
| `TriggerEvaluator` | `onChange`, `onTimerElapsed`, `timersStartedBy` | `DefaultTriggerEvaluator` (core) | Adapters |
| `ActionExecutor` | `applyAction`, `resolveWebhookAction` | `DefaultActionExecutor` (core) | Adapters |
| `ObjectReadPort` | `find` | Host | Core |
| `StoreCommandPort` | `setProperty`, `createObject`, `fireTransition` | Host | Core |
| `AutomationFailureRecorder` | `record` | Host (optional, default `none()`) | Temporal adapter |

The `automation-api` module defines these value types:

- `StoreEvent` (sealed: `ObjectChangedEvent`, `TransitionFiredEvent`)
- `StoreEventRow`
- `SetPropertyCommand`
- `CreateObjectCommand`
- `FireTransitionCommand`
- `CommandProvenance`
- `ObjectSnapshot`
- `ResolvedTimer`
- `TimerScheduledEntry`
- `ResolvedWebhookRequest`
- `AutomationFailure`
- `TimerKey`

This repo defines no SPI (service provider interface). Adapters read `AutomationSource` from `automation-contract`.
