# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

- [CONTRACT.md](CONTRACT.md) is the public contract. Implement it; change it only through a reviewed contract revision recorded in [CHANGELOG.md](CHANGELOG.md), with versioning under its §9.
- Provider bindings listed as outstanding in CONTRACT.md §12 are not to be implemented against guessed interfaces. Implement only the Accounting-side port shape and record the dependency.
- Ledger amounts are exact decimals. Never introduce binary floating point, client-side totals or a write path that bypasses journal validation.
- Never place secrets, connection strings, bank or tax credentials, personal data or real financial data in source, fixtures, examples or logs.
- Prepare the test specification from the governing design and CONTRACT.md before implementation (entry *Common engineering standard* in [RESOURCES.md](RESOURCES.md)).
