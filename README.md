# sequeless-automation

This repo evaluates triggers, runs transition actions, and manages timers for Sequeless Store events.

The `automation-contract` module in sequeless-ontology defines the automation contract.

## Who uses it

A host application uses this repo.

The host sends Store events to `AutomationPort.ingest`.

The host implements `ObjectReadPort` and `StoreCommandPort`.

The host also supplies `SchemaSource` and `BehaviourSource` beans. The core also needs an `ExpressionPort` bean.

Optionally, the host implements `AutomationFailureRecorder`.

The host supplies an `AutomationSource` bean.

## Status

| Module | Version |
|---|---|
| automation-api | 0.1.1 |
| automation-core | 0.1.2 |
| automation-inprocess-adapter | 0.1.2 |
| automation-testkit | 0.1.2 |
| automation-temporal-adapter | 0.1.3 |
| automation-spring-boot-autoconfig | 0.1.3 |

All modules are pre-1.0. Their APIs can still change.

The build uses JDK 25 and targets Java release 21.

## Modules

| Module | Role |
|---|---|
| `automation-api` | Ports, events, commands, and value types. |
| `automation-core` | Trigger evaluation and action execution. |
| `automation-testkit` | Shared test support. |
| `automation-inprocess-adapter` | Runs automation in one JVM, with timers in memory. |
| `automation-temporal-adapter` | Runs automation as Temporal workflows and activities. |
| `automation-spring-boot-autoconfig` | Spring Boot autoconfiguration that selects one adapter. |

```mermaid
flowchart LR
    core["automation-core"]
    api["automation-api"]
    testkit["automation-testkit"]
    inprocess["automation-inprocess-adapter"]
    temporal["automation-temporal-adapter"]
    autoconfig["automation-spring-boot-autoconfig"]
    core --> api
    testkit --> api
    inprocess --> api
    temporal --> api
    autoconfig --> core
    autoconfig --> api
    core -.->|test| testkit
    inprocess -.->|test| testkit
    temporal -.->|test| testkit
    autoconfig -.->|test| testkit
    autoconfig -.->|optional| inprocess
    autoconfig -.->|optional| temporal
```

Solid arrows show compile dependencies. Dotted arrows show test or optional dependencies.

Adapters never import core.

## Public contracts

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

This repo defines no SPI. Adapters read `AutomationSource` from `automation-contract`.

## Configuration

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

## Event flow

### In-process adapter

The in-process adapter runs actions inside `ingest`. A timer tick calls `onTimerElapsed` for each due timer.

```mermaid
sequenceDiagram
    participant Host
    participant Port as InProcessAutomationPort
    participant Eval as TriggerEvaluator
    participant Exec as ActionExecutor
    participant Hook as Webhook endpoint
    Host->>Port: ingest(scope, event)
    alt ObjectChangedEvent
        Port->>Eval: onChange(scope, event)
    else TransitionFiredEvent
        Port->>Eval: timersStartedBy(scope, event)
        Note over Port: Schedule each timer in memory
        loop each action
            alt WebhookAction
                Port->>Exec: resolveWebhookAction(...)
                Port->>Hook: HTTP request, with retries
            else other action
                Port->>Exec: applyAction(...)
            end
        end
    end
```

### Temporal adapter

The Temporal adapter starts a workflow for each change event, timer, and action.

```mermaid
sequenceDiagram
    participant Host
    participant Port as TemporalAutomationPort
    participant CEW as ChangeEventWorkflow
    participant TA as TriggerActivities
    participant Eval as TriggerEvaluator
    participant TW as TimerWorkflow
    participant TAW as TransitionActionWorkflow
    participant AA as ActionActivities
    participant Rec as AutomationFailureRecorder
    Host->>Port: ingest(scope, event)
    alt ObjectChangedEvent
        Port->>CEW: start with event id
        CEW->>TA: onChange(scope, event)
        TA->>Eval: onChange(scope, event)
    else TransitionFiredEvent
        Port->>Eval: timersStartedBy(scope, event)
        Port->>TW: start per timer, id is timer key
        TW->>TA: onTimerElapsed(scope, entry), after the delay
        Port->>TAW: start per action, id eventId:index
        TAW->>AA: applyTransitionAction(scope, row, index)
        TAW->>AA: recordTransitionActionFailure, after final attempt fails
        AA->>Rec: record(failure)
    end
```

## Timer lifecycle

The in-process adapter keeps timers in memory. A process restart loses every pending timer.

```mermaid
stateDiagram-v2
    state InProcessTimer {
        [*] --> Pending
        Pending --> Pending: fire fails, next tick retries
        Pending --> Fired: onTimerElapsed returns
        Fired --> [*]
    }
```

The Temporal adapter runs each new timer as a workflow. The workflow sleeps, then fires its transition. A stale timer skips the fire.

```mermaid
stateDiagram-v2
    state TemporalTimer {
        [*] --> Started
        Started --> Sleeping: Workflow.sleep
        Sleeping --> Elapsed: delay ends
        Elapsed --> Transition: fire TIMER transition
        Elapsed --> Skipped: stale timer
        Transition --> [*]
        Skipped --> [*]
    }
```

## Local setup

Your `~/.m2/settings.xml` needs a `github` server entry that reads the `GITHUB_PACKAGES_TOKEN` environment variable.

Run `export GITHUB_PACKAGES_TOKEN=<PAT with read:packages>` in your shell. Then run `make verify` to build and test the modules.

## Direction

As of 2026-12-03:

- The only open issue is #1, the Renovate Dependency Dashboard. It lists pending bumps for `automation-contract`, `behaviour-contract`, `schema-contract`, and `expression-api`.
- The repo has no open pull requests.
- The most recent feature is the upstream failure port. PR #5 adds it and closes issue #4.
- The host cutover is complete.
- ADR 0003 notes that no test covers the final-attempt `StartToClose` timeout.

## Further reading

- `CONTRIBUTING.md`: Contribution rules.
- `GLOSSARY.md`: Domain terms.
- `PROVENANCE.md`: Source of each repo file.
- `docs/adr/`: Architecture decision records, 0000 to 0003.
