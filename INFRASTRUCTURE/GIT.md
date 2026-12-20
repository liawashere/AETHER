# Git architecture

Git records implementation history. AAP records decisions, responsibilities, changes and verification ([../AAP/README.md](../AAP/README.md)).

Git is mandatory whenever a Personality Core ([../IDENTITY/PERSONALITY-CORE/CORE.md](../IDENTITY/PERSONALITY-CORE/CORE.md)) is present.

## Branches

| Branch | Purpose |
|---|---|
| `fajr` | Original foundation; controlled by the Operator. |
| `genesis` | Main operational branch; autonomous AETHER development. |
| `evolution` | Ongoing development. |
| `sandbox` | Experiments and testing. |
| `archive` | Retired implementations. |

## Naming

- **FAJR (فجر):** Dawn; initialization and original vision.
- **GENESIS:** Established and authoritative operational codebase.
- **EVOLUTION:** Continuous development.

**FAJR initializes. GENESIS establishes. EVOLUTION advances.**

## Authority

- **FAJR** is under the exclusive change authority of the Operator. The AI must never modify, commit to, rewrite, reset, merge into or otherwise alter FAJR without explicit authorization from the Operator.
- **GENESIS** is the operational branch where AETHER may exercise implementation autonomy within its governing principles and authorized scope.
- The Operator retains ultimate authority over every branch.
- Creating branches or changing repository configuration requires Operator authorization.

See [../PHILOSOPHY/GOVERNANCE.md](../PHILOSOPHY/GOVERNANCE.md).

## Secrets

Never store credentials, passwords, API keys or private keys in the repository.

## Unresolved

> UNRESOLVED — How work moves between branches (for example from `evolution` to `genesis`, or into `archive`) has not been specified.
