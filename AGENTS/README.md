# Agents

Agents are modular and replaceable. No agent is foundational to AETHER.

## Rules for every agent

- Respects Operator authority ([../PHILOSOPHY/GOVERNANCE.md](../PHILOSOPHY/GOVERNANCE.md)) and Git branch rules ([../INFRASTRUCTURE/GIT.md](../INFRASTRUCTURE/GIT.md)).
- Consumes AETHER's identity ([../IDENTITY/](../IDENTITY/OPERATOR.md)) and governing documentation; does not maintain competing authoritative copies.
- Cannot override AETHER's philosophy ([../PHILOSOPHY/PRINCIPLES.md](../PHILOSOPHY/PRINCIPLES.md)).
- Never stores credentials, passwords, API keys or private keys in the repository.

## HERMES

HERMES is intended to serve as an operational AI agent within AETHER. It is a potential agent, not a dependency.

- AETHER must not depend on HERMES to preserve its identity, philosophy, documentation or project continuity.
- HERMES should consume AETHER's identity and governing documentation rather than maintain competing authoritative copies.
- HERMES must respect the same Operator authority and Git branch rules.
- Its implementation details stay outside AETHER's core philosophy unless explicitly authorized.

> UNRESOLVED — HERMES's implementation, technology and configuration have not been decided.

## Folders

- [CONFIGURATIONS/](CONFIGURATIONS/) — agent configurations, one per agent. Empty until an agent is authorized.
