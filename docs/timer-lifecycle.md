# Timer lifecycle

This page shows how each adapter creates, fires and loses timers.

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
