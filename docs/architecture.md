# Architecture

This is a high-level architecture document. It intentionally excludes source code and exact implementation hooks.

## Goal

Record enough timing information during a saber performance to help reconstruct audio timing in a video editor.

## Safety Principle

Audio playback is timing-sensitive. The private prototype prioritized reliability by avoiding direct SD-card writes in the critical playback path.

## Conceptual Pipeline

```mermaid
flowchart LR
    A["Saber selects audio"] --> B["Lightweight event capture"]
    B --> C["RAM queue"]
    C --> D["Deferred SD write"]
    D --> E["Take CSV"]
    E --> F["PC-side export workflow"]
    F --> G["Video editor preparation"]
```

## Take-Based Workflow

```mermaid
sequenceDiagram
    participant C as Creator
    participant S as Saber
    participant L as Logger
    participant P as PC Workflow
    C->>S: Enable creator mode
    C->>S: Ignite saber
    S->>L: Start take at ignition
    C->>S: Perform choreography
    S->>L: Queue audio events
    C->>S: Retract saber
    S->>L: End take
    C->>P: Export take CSV
```

## Privacy Boundary

The public repository describes the workflow only. The exact firmware hooks, buffering details, and implementation remain private.

