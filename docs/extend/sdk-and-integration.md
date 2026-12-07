# Agent365 SDK (software development kit) and Integration Paths

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-06

----------

<details markdown>
<summary>References</summary>

- [Extend agents for Agent365](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/)
- [Agent365 SDK (software development kit) overview](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/agent-365-sdk)
- [Microsoft 365 Copilot extensibility docs](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/)
- [Microsoft Copilot Studio docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)

</details>

## Integration objective

Enable enterprise governance and security for agents built in different stacks
without forcing a single development framework.

![Extend capability icon from Microsoft Agent 365 documentation](https://learn.microsoft.com/en-us/microsoft-agent-365/media/hub/extend.png)

*Source: [Microsoft Agent 365 documentation](https://learn.microsoft.com/en-us/microsoft-agent-365/).* 

## Integration paths

| Path | Best fit |
| --- | --- |
| Native Microsoft 365 Copilot extensibility | Copilot-first experiences with Microsoft-native channels |
| Copilot Studio | Low-code agent development and managed publishing |
| Agent365 SDK (software development kit) adapters | Existing custom or third-party agents requiring enterprise controls |
| Connected platforms | Synchronize supported external agent inventories; capabilities vary by platform |
| Hybrid multi-platform | Mixed estate with centralized governance requirements |

The Agent 365 SDK adds identity, tooling, and notifications to an existing agent;
it does not build, host, or run the agent. For new observability integrations use
the separate [Microsoft OpenTelemetry Distro](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/microsoft-opentelemetry):
the former Agent 365 Observability SDK is deprecated. Agent user accounts and
notifications require the Frontier preview. See the
[SDK overview](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/agent-365-sdk)
for prerequisites and supported capabilities.

## Capability checklist for integration

- [ ] Identity integration with enforceable policy controls.
- [ ] Registry synchronization for discovery and ownership.
- [ ] Telemetry integration for observability and incident response.
- [ ] Tool governance and action boundary enforcement.
- [ ] Lifecycle management compatibility with Agent365 controls.

## Build and release model

1. Start with one integration path per high-value use case.
2. Validate identity, telemetry, and governance hooks in pilot.
3. Publish to controlled audience and collect KPI evidence.
4. Reuse integration templates for additional agents.

## Common integration pitfalls

- Prioritizing feature parity over governance readiness.
- Publishing before observability telemetry is complete.
- Missing ownership metadata during registration.
- Treating production approval as a developer-only decision.

## Business example

> A product team has an existing custom agent on a non-Microsoft runtime. It uses
> Agent365 SDK (software development kit) integration patterns to register the agent, align identity and
> telemetry, and enforce policy controls. This enables enterprise governance while
> preserving the original engineering stack.