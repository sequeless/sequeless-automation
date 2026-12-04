# Event flow

This page shows the call sequence for each adapter when the host ingests a Store event.

## In-process adapter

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

## Temporal adapter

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
