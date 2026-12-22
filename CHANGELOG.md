# Changelog

> **In short:** material design and contract changes, newest first.

## 2026-12-22 (target contract 1.0.0-target, revised before implementation)

- Added: source status query; defined query inputs, filters, results and log, measure and message types; performance and recovery targets; screen behaviour obligations; native help entry point; consumer table; `installationId` host input.
- Changed to match provider contracts: audit source and assertion shapes, opaque subject identifiers and service assurance, content digests through Cryptographic (`sha256-v1`), Configuration setting declarations, Node.js 26.14.0.
- Changed to match the approved design: error catalogue source `accounting`, several error categories, statuses and retry values, message key families, event envelope fields.
- Resources re-pinned to current architecture, provider and Development Tools revisions; shared contributing guide and agent instructions refreshed; `CLAUDE.md` added.
- Toolchain record follows the current catalogue (Vite 8.4.4).

## 2026-12-16 (target contract 1.0.0-target)

- Public contract established from the approved Accounting conceptual design: install and composition, settings, host providers, typed operations and HTTP API, validation, errors, events, source fact intake, audit evidence, report and discovery sources, consistency and recovery, degraded operation, permissions, tenancy, screens, headless surface, versioning, substitute obligations and conformance evidence.
- Declarations added: capability, infrastructure requirements (PostgreSQL owner, UTC assurance) and toolchain record (`nuxt-layer-development` profile).
- Shared repository files adopted from Development Tools: contributing guide, machine-assisted development instructions, Git, editor, Node and npm baselines.
- Resources pinned to the architecture revision that accepts ADR-0023; capability.json and toolchain.json follow its schemas.
- Development Tools citations and the toolchain record source pinned to the revision that adds pre-manifest toolchain guidance; catalogue values unchanged.
- No implementation exists. Outstanding provider reconciliation is listed in the contract, §12.
