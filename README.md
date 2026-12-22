# Accounting

> **In short:** reliable books, controlled financial commitments and a defensible account of financial position and performance, as a Nuxt layer with a complete headless service.

Accounting is a domain capability. Finance staff use it to establish books, record and explain transactions, manage receivables and payables, reconcile bank accounts, value stock and assets, control budgets, close periods, and prepare financial statements and tax returns. Business modules submit source facts; Accounting alone decides their financial effect.

**This repository contains the public contract and declarations only, without implementation or release.**

## Responsibility

**Owns:** entities and books, the chart of accounts, journals and subledgers, financial policies, applied exchange rates, open items and settlement, bank reconciliation, inventory cost and financial asset valuation, schedules, budgets and commitments, periods and close, financial reports, tax records and returns, per-book accounting authority, and its own events, audit evidence intent, help and messages.

**Does not own:** commercial documents, payments, physical stock, payroll, parties, identity and permissions, legal qualification, procedures, evidence custody, transport, rendering or search. Those remain with their owning artefacts and are reached only through their public contracts.

## Documents

- [Public contract](CONTRACT.md): the complete integration interface, including settings, host providers, operations, HTTP, errors, events, permissions, screens and the headless surface.
- [Changelog](CHANGELOG.md): material changes, newest first.
- [Resources](RESOURCES.md): governing design, decisions and external references, with revisions.
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain record](toolchain.json).
- [Contributing](CONTRIBUTING.md) and [machine-assisted development instructions](AGENTS.md) (`CLAUDE.md` imports them).

## Licence

[MIT](LICENSE).
