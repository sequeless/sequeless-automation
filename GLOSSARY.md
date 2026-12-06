# Glossary

Domain terms for this repo.

- **Store event**: An object created, updated or deleted, or a transition fired. Each event is the typed form of one outbox row.
- **Relay**: The component that reads each outbox row, maps it to its event type, and calls the automation port.
- **Trigger**: A change to an object, or an elapsed timer, that makes the automation evaluate the state machine.
- **Side effect**: One action of a fired transition, such as a write to the Store or a webhook call.
- **Timer**: A transition that fires after a set duration, if the object is still in the same state.
- **Adapter**: A module that implements `AutomationPort` and calls `TriggerEvaluator` and `ActionExecutor`. The host selects one with `sequeless.automation.adapter`.

Add new terms here (see docs/agents/domain.md in sequeless-home).
