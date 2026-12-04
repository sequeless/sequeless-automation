# sequeless-automation

This repo is a multi-module Java library. It evaluates triggers, runs transition actions and manages timers for Sequeless Store events. It ships an in-process adapter, a Temporal adapter and Spring Boot autoconfiguration.

## Use it

A host application uses this repo in these ways:

- The host sends Store events to `AutomationPort.ingest`.
- The host implements `ObjectReadPort` and `StoreCommandPort`.
- The host supplies `SchemaSource` and `BehaviourSource` beans.
- The host supplies an `AutomationSource` bean.
- The host optionally implements `AutomationFailureRecorder`.

The `automation-core` module also needs an `ExpressionPort` bean.

Add the autoconfiguration module to a Maven build:

```xml
<dependency>
  <groupId>org.sequeless</groupId>
  <artifactId>automation-spring-boot-autoconfig</artifactId>
  <version><version></version>
</dependency>
```

Replace the `<version>` placeholder with a version from the [Status](#status) section. Also add the adapter that `sequeless.automation.adapter` selects: `automation-inprocess-adapter` or `automation-temporal-adapter`. The autoconfiguration module marks both adapters as optional.

Maven resolves these artifacts from GitHub Packages. For the read token, see [Build and test](#build-and-test).

### Configuration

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

## Modules

| Module | Purpose |
|---|---|
| [`automation-api`](automation-api/) | Ports, events, commands, and value types. |
| [`automation-core`](automation-core/) | Trigger evaluation and action execution. |
| [`automation-testkit`](automation-testkit/) | Shared test support. |
| [`automation-inprocess-adapter`](automation-inprocess-adapter/) | Runs automation in one JVM, with timers in memory. |
| [`automation-temporal-adapter`](automation-temporal-adapter/) | Runs automation as Temporal workflows and activities. |
| [`automation-spring-boot-autoconfig`](automation-spring-boot-autoconfig/) | Spring Boot autoconfiguration that selects one adapter. |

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

Adapters never import `automation-core`.

## Behaviour

### Public contracts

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

### Event flow

#### In-process adapter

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

#### Temporal adapter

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

### Timer lifecycle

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

## Status

- All modules are pre-1.0. Their APIs can still change.
- Each module has its own version. The versions come from `.release-please-manifest.json`, which release-please maintains.
- The release workflow publishes the modules to the GitHub Packages Maven registry.
- The root POM aggregates the modules. It is never released or deployed.

| Module | Version |
|---|---|
| automation-api | 0.1.1 |
| automation-core | 0.1.2 |
| automation-inprocess-adapter | 0.1.2 |
| automation-testkit | 0.1.2 |
| automation-temporal-adapter | 0.1.3 |
| automation-spring-boot-autoconfig | 0.1.3 |

As of 2026-12-04:

- The only open issue is #1, the Renovate Dependency Dashboard. It lists pending bumps for `automation-contract`, `behaviour-contract`, `schema-contract`, and `expression-api`.
- The repo has no open pull requests.
- The most recent feature is the upstream automation failure port. PR #5 adds it and closes issue #4.
- The host cutover to these modules is complete.
- ADR 0003 notes that no test covers the final-attempt `StartToClose` timeout.

## Build and test

The build uses JDK 25 and targets Java release 21.

- The Maven wrapper, `./mvnw`, is committed. No local Maven install is needed.
- Set `GITHUB_PACKAGES_TOKEN` in your shell to a personal access token with `read:packages`.
- Add a `github` server entry to `~/.m2/settings.xml`. Its password is `${env.GITHUB_PACKAGES_TOKEN}`.

```bash
make verify
```

`make verify` builds the modules and runs their tests with the quality gates.

## Documentation

- [`docs/`](docs/): Project documentation. Guidance for coding agents lives in `docs/agents/`.
- [`docs/adr/`](docs/adr/): Architecture decision records, 0000 to 0003.
- [`GLOSSARY.md`](GLOSSARY.md): Domain terms.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): Contribution rules.
- [`PROVENANCE.md`](PROVENANCE.md): Source of each repo file.

## Related repositories

- `sequeless-build`: Provides the `sequeless-build-parent` POM and the reusable CI and release workflows.
- `sequeless-expression`: Provides `expression-api`, which the core and the autoconfiguration use.
- `sequeless-kernel`: Provides `kernel-identity` and `kernel-values`, which the modules use.
- `sequeless-ontology`: Provides the [automation contract](https://github.com/sequeless/sequeless-ontology/tree/main/automation-contract) that adapters read `AutomationSource` from, plus `schema-contract` and `behaviour-contract`.

## License

Licensed under the [Apache License](LICENSE).
