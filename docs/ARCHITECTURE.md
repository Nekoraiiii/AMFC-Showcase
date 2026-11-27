# Architecture overview

This is a high-level technical overview of the programming work in AMFC, not a source-code release or implementation guide.

## Organization

The framework separates responsibilities across three broad layers:

| Layer | Responsibility |
| --- | --- |
| Client | Inputs, camera, weapon presentation, local prediction, UI integration and cosmetic effects |
| Server | Weapon ownership, ammunition, combat simulation, validation, authoritative state and replication |
| Shared | Weapon definitions, configuration, mathematical utilities and networking contracts |

Assets and tests are organized separately from runtime responsibilities. The planned Studio walkthrough demonstrates the organization of the project without disclosing source contents or internal client data.

## Combat and responsiveness

```mermaid
sequenceDiagram
    participant P as Player
    participant C as Client
    participant S as Server
    P->>C: Input
    C->>C: Predict permitted presentation
    C->>S: Send gameplay intent
    S->>S: Validate and simulate
    S-->>C: Authoritative result / state
    C->>C: Reconcile presentation
```

Client prediction is used to reduce perceived latency, not to grant authority over damage, ammunition or action completion. Network validation, ownership checks and bounded gameplay rules remain server responsibilities.

## Customization and presentation

The Gunsmith connects attachment choices to validated weapon configurations, displayed statistics and weapon presentation. The settings interface connects user preferences to input and gameplay behavior. Models and UI designs were supplied by the client; the contribution described here is programming and integration.

The presentation systems separate first-person animation, camera response, cosmetic effects and audio playback from authoritative combat. Audio recordings are sourced from Roblox Toolbox rather than authored for this portfolio.

## Scope of disclosure

Internal module contents, protocol schemas, anti-abuse thresholds, client assets and editable project files are not included. The conceptual diagrams summarize design responsibilities only.
