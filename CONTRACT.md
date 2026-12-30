# Accounting public contract

> **Summary:** the complete public integration contract of `@nuxt-layers/accounting`: what a host or another artefact supplies, calls, receives and can rely on. A consumer, implementer or test-double author needs only this document.

## Contract status

| Item | Value |
|---|---|
| Artefact | `accounting` (capability, service, domain classification, domain ownership) |
| Package | `@nuxt-layers/accounting` |
| Public contract version | `1.0.0-target` |
| Status | **Target contract.** It specifies the approved conceptual design as implementable public interfaces. No implementation, package, release or verified behaviour exists yet. |
| Governing design and decisions | Listed in [RESOURCES.md](RESOURCES.md) |

Everything below is normative and changes only by contract revision (§9). §12 identifies provider bindings whose own public contract is missing or differs; Accounting's side of each such interface is nevertheless fixed here.

The key words **must**, **must not**, **should** and **may** are normative. "Consumer" means any host, artefact, client or test double using this contract.

## 1. Install

### 1.1 Responsibility

Accounting gives a business, charity, individual or installation operator reliable books, control over financial commitments and a defensible account of its financial position and performance. Finance staff establish books, record and explain transactions, manage amounts owed, reconcile cash, value assets and stock, control expenditure, close periods and prepare financial statements and tax returns. An organisation can complete the whole cycle natively, without an external accounting product.

**Accounting owns:** reporting entities and books; financial recognition and measurement; the chart of accounts; journals and subledgers; financial policies and applied rule versions; exchange rates as applied; receivables, payables and settlement allocation; bank reconciliation; inventory cost layers and cost allocation; the financial asset register and lease, accrual, prepayment, loan and depreciation schedules; approved budgets, allocations and commitment control; periods and close; financial statements and report snapshots; tax control records and return content and filing status; per-book accounting authority (native or external) and transitions; financial interpretation of source facts; authoritative operation status; its own audit evidence intent, events, help and messages.

**Accounting does not own and never performs:** commercial commitments, prices, charges or legal invoices (Order, Product, Pricing, Subscription, Billing, Invoice); payment execution or bank balances (Payment Gateway, financial institutions); physical quantities, stock movement, manufacture, custody or logistics (Inventory, Manufacturing, Asset, Warehouse, Logistics); employment terms, time or pay calculation (Employment, Time and Attendance, Payroll); counterparty identity (Party); accounts, groups, tenants, authentication or permissions (IAM suite); legal applicability and holds (Legal Compliance); governed policy evaluation (Policy); procedure execution (Workflow); commercial entitlement (Subscription); connections, credentials and remote transport (Integrations); evidence custody (Audit); generic reporting, publishing, rendering, transport, diagnosis and search (Reporting, Publisher, Export, Message Queue, Logging, Search).

A source fact (an invoice, payment confirmation, stock movement, approved payroll liability or budget request) is evidence, never a posting. No host code or external provider may bypass Accounting's validation. A tenant's own books and the installation operator's commercial books are separate entities.

### 1.2 Operating modes

| Mode | Selected by | Required providers | Behaviour without it |
|---|---|---|---|
| Native headless | Always available | Database, caller, access decision, qualified time, evidence relay, legal qualification, privacy constraint, settings (§3) | Composition fails; affected operations are refused |
| Optional workspace | `presentation` enabled (default) | Theme Manager and UI in the host | Headless only; no page or component registered |
| External authority (per book) | Approved authority transition | External accounting port (§3.3) | Book stays native; no external mode can be activated |
| Unattended schedules | Book setting `schedules.unattended` | Calendar occurrence port | Manual authorised initiation only |
| Mandated procedures | Policy revision or legal qualification requiring a procedure | Procedure port | Affected actions held or refused |
| Governed policy | Policy revision declaring governed rule families | Policy outcome port | Affected actions held |

### 1.3 Package and entry points

| Entry point | Environment | Contents |
|---|---|---|
| `@nuxt-layers/accounting` | Nuxt configuration | Nuxt layer root: optional presentation, `useAccounting()`, Nitro HTTP routes when enabled |
| `@nuxt-layers/accounting/contracts` | Any (browser-safe) | All public types in §4, constants (`ACCOUNTING_CONTRACT_VERSION`, `ACCOUNTING_PERMISSIONS`, `ACCOUNTING_ERROR_CATALOGUE`, `ACCOUNTING_EVENT_TYPES`, `ACCOUNTING_AUDIT_TYPES`, `ACCOUNTING_LOG_EVENTS`, `ACCOUNTING_EVENT_SCHEMAS`, `ACCOUNTING_OPERATIONS`, `ACCOUNTING_REPORT_MEASURES`, `ACCOUNTING_HELP_CONTEXTS`), JSON Schemas (`ACCOUNTING_JSON_SCHEMAS`) and pure validators (`validateDecimal`, `validateMoney`, `validateLocalDate`, `validateInstant`, `validateOperationInput`) |
| `@nuxt-layers/accounting/server` | Node.js server only | `createAccounting(options)`, `AccountingCompositionError`, `ACCOUNTING_SETTING_DECLARATIONS`, `accountingSettingsFromValues(values)` |
| `@nuxt-layers/accounting/migrations` | Node.js, migration identity only | `migrateAccounting({ pool, runtimeRole, schema? })`, `ACCOUNTING_MIGRATIONS` |
| `@nuxt-layers/accounting/client` | Any | `createAccountingClient({ baseUrl, fetch? })`: typed HTTP client for every operation in §4.6 |
| `@nuxt-layers/accounting/testing` | Test runtime only | `createAccountingTestDouble(options)`: owner-supplied substitute (§10), refused when `NODE_ENV=production` or without `{ testOnly: true }` |
| `@nuxt-layers/accounting/messages` | Any | `ACCOUNTING_MESSAGES` (complete en-GB catalogue), `AccountingMessageKey`, `createAccountingMessages(overrides)` |
| `@nuxt-layers/accounting/help` | Any | `ACCOUNTING_HELP_TOPICS` (native help, §6.6) |

No other path is public. Types are compiled declarations; consumers never compile Accounting source.

### 1.4 Runtime and dependencies

- Node.js 26.14.0 or later on the server (the Clock core requires native `Temporal`); current Chromium, Firefox and WebKit for the optional workspace and client.
- Runtime dependencies declared by the package (consumers do not add them): the Clock core (temporal validation, arithmetic and time-zone interpretation), Error Normalisation (required peer, declared directly by the host as the Clock and Configuration contracts require), the Cryptographic library (content digests, §3.2) and the UUID Generator target contract version 1 (§12).
- Peer dependencies: `nuxt` `^4.7.0` only when the Nuxt layer root is used. Headless consumers install no framework.
- The host owns its Nuxt, Vue and Vue Router installation.

Development dependency, after acceptance (the exact accepted commit replaces the placeholder):

```json
"@nuxt-layers/accounting": "github:nuxt-layers/accounting#<accepted-commit-sha>"
```

### 1.5 Database provisioning

1. The infrastructure operator allocates the `accounting` database owner (migration, runtime and diagnostic identities) through the selected environment's allocation procedure.
2. An operator runs `migrateAccounting({ pool: migrationPool, runtimeRole })` with the migration identity only. It requires PostgreSQL 18 or later, creates and versions schema `accounting` (or `schema`), applies forward-only migrations transactionally with a digest ledger, enables row-level security on every tenant-scoped table and grants the runtime role only the privileges it needs. It refuses a runtime role that owns the schema, has `BYPASSRLS`, `CREATEROLE` or superuser attributes, an unrecorded migration history, or an older incompatible schema written by a newer release.
3. The host passes only the runtime pool to `createAccounting`. Migration credentials never enter an operational host.

### 1.6 One composition operation

Headless (Node.js server):

```ts
import { createAccounting } from '@nuxt-layers/accounting/server'

const accounting = await createAccounting({
  database: { pool, runtimeRole: 'accounting_runtime' },
  installationId,
  resolveCaller, decide,
  time: { read: readQualifiedTime },
  settings: { read: readAccountingSettings },
  legal: legalQualificationPort,
  privacy: privacyConstraintPort,
  evidence: { custody: 'audit-relay' },
})
// Host wiring of the returned contributions (§3.5):
tasks.push(...accounting.tasks)
auditRelays.push(createAuditRelay({ audit, source: accounting.auditSource }))
```

Nuxt host: add `'@nuxt-layers/accounting'` to `extends` and call the same `createAccounting(options)` once in a Nitro plugin, passing the returned composition to `provideAccounting(accounting)` (auto-imported). The layer then registers its HTTP routes, pages and components according to §2.2. All capability-specific host composition, including adapters to provider contracts, must stay within 50 non-blank lines (ADR-0012).

## 2. Settings

### 2.1 Precedence

Mandatory law and ledger invariants > installation (Configuration `platform` scope) > tenant narrowing (Configuration `tenant` scope) > approved book policy (Accounting-owned) > user display preference. A lower level may only narrow a higher level. User preferences affect display only. Missing, invalid or incompatible values block the affected mode or book; only explicitly qualified historical reads may use the last confirmed policy.

### 2.2 Host framework settings (`nuxt.config.ts` → `accounting`)

| Key | Type / default | Effect |
|---|---|---|
| `presentation` | `boolean` / `true` | `false` registers no page, component, presentation route or style; headless service and enabled HTTP API are unchanged |
| `pages.enabled` | `boolean` / `true` | `false` keeps components but registers no page |
| `pages.prefix` | absolute path / `/accounting` | Root of the default pages (§6.2) |
| `pages.paths.<screen>` | absolute path / §6.2 | Overrides one screen route; collisions fail the build |
| `http.enabled` | `boolean` / `true` | Registers the HTTP API under `/api/accounting/v1` |
| `http.base` | absolute path / `/api/accounting/v1` | Moves the API; the version segment is retained |
| `messages` (`app.config.ts`) | partial catalogue / none | Wording overrides by message key, per locale; source defaults first |

### 2.3 Installation and tenant settings (declared with Configuration)

`@nuxt-layers/accounting/server` exports `ACCOUNTING_SETTING_DECLARATIONS` (§4.16) in the shape Configuration's `defineConfigurationSetting` accepts: owner `accounting`, version `1`, scopes `platform` and `tenant`, visibility `server`, sensitivity `organisational`. The host passes `ACCOUNTING_SETTING_DECLARATIONS.map(defineConfigurationSetting)` in Configuration's `catalogue` and supplies effective values through the settings port (§3.1), reading them with server visibility for the tenant. `accountingSettingsFromValues(values)` parses a snapshot; a missing, unknown or out-of-bounds value cannot become an effective setting.

| Key | Type / default | Bounds | Effect |
|---|---|---|---|
| `accounting.allowed-profiles` | `string[]` / `[]` | known rule-profile IDs; must be non-empty before a book can be activated | Rule profiles books may select; not legal qualification |
| `accounting.enabled-modes` | `('native' \| 'external')[]` / `['native']` | must contain `native` | `external` permits external-authority transitions |
| `accounting.page-limit` | integer / 200 | 1–200 | Maximum list page size |
| `accounting.batch-limit` | integer / 1000 | 1–1000 | Maximum rows per bulk request |
| `accounting.file-limit-bytes` | integer / 52428800 | 1–52428800 | Maximum staged file size |
| `accounting.worker-concurrency` | integer / 4 | 1–8 | Concurrent durable jobs per book |
| `accounting.retry-attempts` | integer / 5 | 1–5 | Attempts per job unit |
| `accounting.attempt-deadline-minutes` | integer / 30 | 1–30 | Deadline of one attempt |
| `accounting.job-deadline-hours` | integer / 24 | 1–24 | Job deadline; an approved migration transition may extend one job to 168 |
| `accounting.projection-max-age-minutes` | integer / 15 | 0–60 | Maximum age of a derived projection served as qualified |
| `accounting.source-registrations` | `AccountingSourceRegistration[]` (§4.11) / `[]` | ≤ 200 entries; unique `owner` | Source owners and service callers permitted to submit source facts |

### 2.4 Book settings (Accounting-owned)

Book settings are part of the book and its immutable `PolicyRevision` (§4.4). They change only through `proposePolicy` → `approvePolicy`, `changeBook` or the authority transition procedure, take effect prospectively from an approved effective date and keep historical results reproducible. `getSettings` returns effective values with provenance; `requestSettingsChange` validates a change and creates the corresponding pending policy revision.

| Setting | Type / default | Constraints | Changed by |
|---|---|---|---|
| `framework`, `basis`, `functionalCurrency`, `timeZone`, `fiscalCalendar`, `jurisdiction` | required, no default | qualified profile; `accrual`, or `cash` where the profile permits; ISO 4217; IANA zone; valid calendar | Book setup and approval; immutable after activation except by governed change |
| `presentationCurrency` | ISO 4217 / functional currency | qualified translation rule | Policy revision |
| `rounding` | `{ scale: 0–12, mode: 'half-even' \| 'half-up' \| 'down' \| 'up' }` / required | scale ≤ currency policy | Policy revision |
| `chartMapping`, `recognitionRules`, `valuationRules` | profile references / required | approved, versioned | Policy revision |
| `taxRegime` | reference / required unless qualified as not applicable | qualified regime profile | Policy revision |
| `authorityMode`, `connectionRef` | `native` \| `external` / `native` for a new book | external requires a connection reference | Authority transition only |
| `approvalLimits` | `{ action, limit: Money }[]` / none | within legal and installation bounds | Policy revision |
| `autoPostingMandates` | `StandingMandate[]` / none | deterministic low-risk effects only | Policy revision |
| `budgetOverride` | `'refuse' \| 'approved-override'` / `'refuse'` | override needs separate approval each time | Policy revision |
| `retentionClass`, `holdPolicy` | references / required | qualified by Legal Compliance and Privacy | Policy revision |
| `matchDateWindowDays` | integer / 3 | 0–30 | Policy revision |
| `ageingBuckets` | integer[] / `[0, 30, 60, 90]` | strictly increasing days past due | Policy revision |
| `schedules.unattended` | boolean / `false` | requires occurrence port | Policy revision |
| `reservationExpiry` | ISO 8601 duration / `P7D` | `PT1H`–`P90D` | Policy revision |
| `limits` | narrowing of §2.3 numeric settings | never wider than installation | Policy revision |
| `governedRuleFamilies` | `string[]` / `[]` | families requiring Policy outcomes | Policy revision |

## 3. Host passes

### 3.1 Required providers

The host supplies these through `createAccounting(options)`. Nothing here has a default Accounting could supply itself. A missing required provider throws `AccountingCompositionError` with code `MISSING_PROVIDER` at composition; a failing provider makes affected operations return `ACCOUNTING_DEPENDENCY_UNAVAILABLE` (or the more specific code in §4.9). `AccountingCompositionError.code` is one of `MISSING_PROVIDER`, `INVALID_PROVIDER` (a provider lacks a required function), `INVALID_SETTINGS`, `RUNTIME_ROLE_MISMATCH`, `SCHEMA_INCOMPATIBLE` (migrations missing or newer than the package) and `ALREADY_STOPPED`; its message names the option, never a value.

```ts
interface AccountingCompositionOptions {
  database: {
    pool: PgCompatiblePool          // runtime identity only
    runtimeRole: string             // checked against the connection's actual role
    schema?: string                 // default 'accounting'
  }
  installationId: Uuid              // stable identifier of this installation: digest context and health resource
  resolveCaller(event: unknown): Promise<AccountingCaller | null>
  decide(caller: AccountingCaller, action: AccountingPermissionName, resource: AccountingAccessResource): Promise<AccessDecision>
  time: { read(): Promise<TimeReading> }
  settings: { read(input: { tenantId: Uuid | null; keys: readonly string[] }): Promise<SettingsSnapshot> }
  legal: LegalQualificationPort
  privacy: PrivacyConstraintPort
  evidence: { custody: 'audit-relay' }   // acknowledges that the host runs auditSource (§3.5)
  // Optional providers: §3.3
  policy?: PolicyOutcomePort
  procedures?: ProcedurePort
  external?: ExternalAccountingPort
  occurrences?: OccurrencePort
  entitlements?: EntitlementPort
  parties?: PartyReferencePort
  files?: AccountingFileStore
  documents?: DocumentRenderingPort
  notices?: NoticePort
  diagnostics?: DiagnosticPort
  signals?: SignalPort
  cache?: CachePort
  search?: SearchQueryPort
  presentation?: { enabled: boolean }   // mirrors §2.2 for non-Nuxt hosts serving the client
}

interface PgCompatiblePool {
  connect(): Promise<{ query(text: string, values?: unknown[]): Promise<{ rows: unknown[]; rowCount: number | null }>; release(error?: Error | boolean): void }>
}

interface AccountingCaller {
  tenantId: Uuid                    // resolved server-side, never from the request body
  subjectId: Token | null           // Authentication's opaque principalId; null only for refused anonymous calls
  kind: 'person' | 'service'
  serviceId?: string                // the executing service for system handlers
  delegation?: { grantRef: string; expiresAt: Instant }
  assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean; authenticatedAt: Instant }   // level null only for kind 'service'
}

interface AccountingAccessResource {
  type: string                      // the resource part of the permission name (§5)
  id: Uuid                          // book, entity, or the installation scope for health
  owningGroupId: Uuid               // the entity's controller group
  tenantId: Uuid
  attributes?: Readonly<Record<string, string | number | boolean | null>>  // entityId, bookId, periodId, action kind
}

type AccessDecision =
  | { allowed: true }
  | { allowed: false; reason: string; requirement?: { minimumLevel: 'aal1' | 'aal2'; phishingResistant: boolean; maxAuthenticationAgeSeconds: number } }

interface TimeReading { time: Instant; quality: 'qualified' | 'degraded' | 'unknown'; reference?: string }

interface SettingsSnapshot { values: Readonly<Record<string, unknown>>; revision: string; provenance: Readonly<Record<string, string>> }
```

A host adapting Authentication maps `principalId` to `subjectId`, `kind`, `assurance.level`, `assurance.phishingResistant` and `authenticatedAt`, and takes `tenantId` from its own server-side tenant resolution. It returns `null` for a `guest` principal. A person with a `null` assurance level is refused.

`resolveCaller` returning `null`, throwing or returning an invalid shape is `ACCOUNTING_UNAUTHENTICATED`. `decide` throwing, timing out or returning anything other than `{ allowed: true }` refuses. Accounting applies its own assurance and separation-of-duties rules (§5.2) in addition to `decide`. `time.read()` with `quality` other than `qualified` refuses time-dependent commitments, approvals and expiries with `ACCOUNTING_TIME_UNTRUSTED`; confirmed reads remain available and are labelled with their last confirmed time. The host composes the reading from its Clock instant and the infrastructure operator's UTC assurance evidence; a Clock reading alone is not qualified.

```ts
interface LegalQualificationPort {
  // Applicable legal constraints, holds and rule qualification for a book and action.
  qualify(input: {
    tenantId: Uuid; entityId: Uuid; bookId: Uuid | null; jurisdiction: string
    subject: 'book-activation' | 'rule-profile' | 'tax-regime' | 'retention' | 'period-reopen' | 'disposition' | 'filing'
    profileRef?: string; effectiveDate: LocalDate; correlationId: string
  }): Promise<{
    status: 'qualified' | 'not-applicable' | 'refused' | 'unknown'
    ruleRef: string | null; ruleVersion: string | null
    holds: readonly { holdRef: string; scope: string }[]
    constraints: readonly string[]   // opaque constraint codes recorded with the effect
    validUntil: Instant | null
  }>
}

interface PrivacyConstraintPort {
  disclosure(input: { tenantId: Uuid; bookId: Uuid; purpose: string; fields: readonly string[]; subjectRefs?: readonly string[] }): Promise<{ status: 'permitted' | 'restricted' | 'refused' | 'unknown'; maskedFields: readonly string[]; reference: string | null }>
  retention(input: { tenantId: Uuid; bookId: Uuid; recordClass: string; action: 'retain' | 'restrict' | 'erase'; mandateRef: string }): Promise<{ status: 'permitted' | 'partial' | 'refused' | 'unknown'; reference: string | null; reasons: readonly string[] }>
}
```

Legal or privacy `unknown`, a thrown error or a missing answer fails closed for the affected definitive action (`ACCOUNTING_POLICY_UNQUALIFIED`, `ACCOUNTING_LEGAL_RESTRICTION` or `ACCOUNTING_HOLD_ACTIVE`). Reads of already confirmed records continue only when disclosure is `permitted` or `restricted` (masked).

### 3.2 Supplied by package dependencies, not by the host

Exact-decimal arithmetic, temporal validation and calendar arithmetic (Clock core), UUID generation (UUID Generator), content digests (Cryptographic) and error normalisation (Error Normalisation catalogue schema 1) are consumed as declared package dependencies. The host passes nothing for them beyond `installationId`.

**Digests.** Accounting calls Cryptographic's `generateDigest` and `verifyDigest` with ownership `tenant`, profile `sha256-v1`, a policy that permits only that profile, and a context of `{ installation: installationId, source: 'accounting', purpose, scope: 'tenant', tenant: tenantId, resource, resourceVersion }`. The `authority` check it supplies is its own completed authorisation of the current operation. A public `Digest` is the profile and the 64 lower-case hexadecimal characters of the 32 digest bytes. Accounting owns the canonical representation it digests; consumers echo digests and never compute them.

### 3.3 Optional providers

Absence of an optional provider never weakens a mandatory control. Each affected action becomes explicitly unavailable with the stated behaviour.

| Option | Shape | When required | Behaviour when absent or failing |
|---|---|---|---|
| `policy` | `PolicyOutcomePort` | A book's policy revision lists `governedRuleFamilies` | Affected actions held: `ACCOUNTING_POLICY_UNQUALIFIED` |
| `procedures` | `ProcedurePort` | A policy outcome or legal qualification mandates a procedure | Action held (`ACCOUNTING_PROCEDURE_REQUIRED`); no bypass |
| `external` | `ExternalAccountingPort` | Activating or operating external authority, bank feeds or electronic filing | No external transition; external books keep authority, return stale qualified reads and hold new effects |
| `occurrences` | `OccurrencePort` | `schedules.unattended` true | Manual authorised `runSchedule` only |
| `entitlements` | `EntitlementPort` | Host policy makes an action entitlement-dependent | Affected action refused: `ACCOUNTING_FORBIDDEN` |
| `parties` | `PartyReferencePort` | Party-qualified counterparties selected | Qualified manual reference with evidence; unresolved party-dependent operations held |
| `files` | `AccountingFileStore` | Object custody for statements, imports, exports | Bounded protected database staging (≤ file limit); no object delivery |
| `documents` | `DocumentRenderingPort` | PDF or formatted output requested | Native JSON and CSV only |
| `notices` | `NoticePort` | Due or exception notices | In-workspace status only |
| `diagnostics`, `signals` | `DiagnosticPort`, `SignalPort` | Selected operational sinks | Bounded local health; loss reported, never blocks committed effects |
| `cache` | `CachePort` | Projection acceleration | Authoritative reads |
| `search` | `SearchQueryPort` | Reusable discovery | Native structured lookup unaffected |

```ts
interface PolicyOutcomePort {
  evaluate(input: { tenantId: Uuid; bookId: Uuid; family: string; facts: Readonly<Record<string, string | number | boolean>>; action: OperationName; correlationId: string }): Promise<{
    status: 'decided' | 'not-applicable' | 'unknown' | 'conflict'
    decision: 'permit' | 'deny' | 'require-procedure' | null
    policyRef: string | null; policyVersion: string | null; expiresAt: Instant | null
    procedure?: { kind: string; ref: string }
  }>
}

interface ProcedurePort {
  open(input: { tenantId: Uuid; bookId: Uuid; action: OperationName; resourceRef: ResourceRef; contentDigest: Digest; requesterId: Token; procedureKind: string; correlationId: string }): Promise<{ caseRef: string; status: 'opened' | 'unavailable' }>
  outcome(caseRef: string): Promise<{ status: 'pending' | 'completed' | 'rejected' | 'expired' | 'unknown'; boundDigest: Digest | null; boundResource: ResourceRef | null; decidedBy: readonly Token[]; decidedAt: Instant | null; expiresAt: Instant | null; evidenceRef: string | null }>
}

interface ExternalAccountingPort {
  capabilities(connectionRef: string): Promise<ExternalCapabilities>
  submit(input: { connectionRef: string; operationId: Uuid; kind: 'post' | 'reserve' | 'commit' | 'release' | 'statement-feed' | 'file-return' | 'transfer-dataset'; payload: unknown; idempotencyKey: string }): Promise<{ status: 'accepted' | 'rejected' | 'unknown'; remoteRef: string | null; receivedAt: Instant | null }>
  readBack(input: { connectionRef: string; operationId: Uuid; remoteRef: string | null }): Promise<{ status: 'confirmed' | 'absent' | 'pending' | 'unknown'; remoteRef: string | null; observedAt: Instant; payloadDigest: Digest | null }>
  synchronise(input: { connectionRef: string; checkpoint: string | null; limit: number }): Promise<{ items: readonly ExternalObservation[]; checkpoint: string; complete: boolean }>
}
interface ExternalCapabilities { operations: readonly string[]; currencies: readonly string[]; corrections: boolean; periods: boolean; readBack: boolean; exportDepth: 'none' | 'opening' | 'history'; idempotent: boolean; rateLimitPerMinute: number | null }
interface ExternalObservation { remoteRef: string; kind: string; revision: string; observedAt: Instant; digest: Digest; payload: unknown }

interface OccurrencePort {
  register(input: { tenantId: Uuid; bookId: Uuid; scheduleId: Uuid; recurrence: string; timeZone: string; missedPolicy: 'catch-up-in-order' | 'skip-to-review' }): Promise<{ registrationRef: string }>
  cancel(registrationRef: string): Promise<void>
}
// Occurrences are delivered to composition.handleOccurrence (§3.5).

interface EntitlementPort { decide(input: { tenantId: Uuid; action: OperationName; quantity?: number }): Promise<{ status: 'entitled' | 'not-entitled' | 'unknown'; limit: number | null; reference: string | null }> }
interface PartyReferencePort { resolve(ref: ExternalRef, caller: AccountingCaller): Promise<{ status: 'verified' | 'unknown' | 'withdrawn'; ref: ExternalRef; displayLabel: string | null }> }

// Structural subset of Storage's StorageService; Accounting never imports Storage.
interface AccountingFileStore {
  put(scope: FileScope, upload: { visibility: 'private'; contentType: string; sha256: string; size: number; body: Uint8Array | ReadableStream<Uint8Array> }): Promise<{ key: string }>
  get(scope: FileScope, key: string): Promise<{ info: { key: string; size: number; sha256: string; contentType: string }; body: ReadableStream<Uint8Array> }>
  signDownload(scope: FileScope, decision: { allowed: boolean; reason?: string }, key: string, options?: { filename?: string }): Promise<{ url: string; expiresAt: Instant }>
  remove(scope: FileScope, key: string): Promise<void>
}
interface FileScope { caller: AccountingCaller; tenantId: Uuid; groupId: Uuid; dataRegion: string }

interface DocumentRenderingPort { render(input: { format: 'pdf' | 'xlsx'; template: string; data: unknown; locale: string }): Promise<{ contentType: string; bytes: Uint8Array; sha256: string }> }
interface NoticePort { submit(notice: { tenantId: Uuid; audienceRef: string; kind: string; resourceRef: ResourceRef; messageKey: string; correlationId: string }): Promise<{ status: 'accepted' | 'refused' | 'unknown' }> }
interface DiagnosticPort { record(entry: AccountingLogEntry): void }   // must not throw into Accounting
interface SignalPort { metric(name: string, value: number, labels: Readonly<Record<string, string>>): void; span?(name: string, attributes: Readonly<Record<string, string>>): void }
interface CachePort { get(key: string): Promise<unknown | undefined>; set(key: string, value: unknown, ttlSeconds: number): Promise<void>; invalidate(prefix: string): Promise<void> }
interface SearchQueryPort { query(input: { caller: AccountingCaller; text: string; types: readonly string[]; limit: number }): Promise<{ refs: readonly ResourceRef[]; complete: boolean }> }
```

External-port, procedure-port and policy-port results are evidence. Accounting independently validates bound resource, action, digest, current revision, expiry and actor before acting (§4.14).

### 3.4 Infrastructure

Declared in [infrastructure-requirements.json](infrastructure-requirements.json): a PostgreSQL 18 database owner with separate migration, runtime and diagnostic identities (mandatory), and qualified UTC through the time port (mandatory for time-dependent commitments). Optional object custody is reached only through Storage's contract, and execution providers only through Workflow or Scheduler. Accounting never connects to infrastructure control planes, the Temporal database or another owner's schema, and never receives provider credentials.

### 3.5 What the composition returns and the host must wire

```ts
interface AccountingComposition {
  service: AccountingService                 // §4.6 typed operations
  handleHttp(event: unknown): Promise<HttpResponseLike> // framework-neutral handler for §4.7; the Nuxt layer registers it
  tasks: readonly { name: string; every: string; run(): Promise<void> }[]   // run by the host's one scheduler
  outbox: AccountingOutbox                   // committed events (§4.10)
  auditSource: AuditEvidenceSource           // evidence for Audit's relay (§4.12)
  handleSourceFact(event: unknown, input: RecordFactInput): Promise<CommandResult<SourceFact>>   // subscription intake
  handleOccurrence(event: unknown, input: { registrationRef: string; occurrenceKey: string; scheduledFor: Instant }): Promise<CommandResult<Operation>>
  reportSource: AccountingReportSource       // §4.13
  discoverySource: AccountingDiscoverySource // §4.13
  permissions: readonly AuthorisationPermissionDefinition[]   // register with the access-decision provider (§5)
  errorCatalogue: AccountingErrorCatalogue   // §4.9
  auditTypes: readonly AccountingAuditDefinition[]   // §4.12
  settingDeclarations: readonly AccountingSettingDeclaration[]   // the same values as ACCOUNTING_SETTING_DECLARATIONS
  readiness(scope?: { tenantId: Uuid; bookId?: Uuid }): Promise<AccountingReadiness>
  stop(options?: { drainMilliseconds?: number }): Promise<void>
}
```

| Task name | Every | Purpose |
|---|---|---|
| `accounting.jobs` | `1m` | Claim and run durable job units under leases |
| `accounting.outbox` | `1m` | Mark expired outbox claims reclaimable |
| `accounting.reservations` | `5m` | Expire uncommitted budget reservations past expiry |
| `accounting.external-sync` | `5m` | Synchronise and read back external-authority books (no-op without `external`) |
| `accounting.maintenance` | `1h` | Projection rebuild, cursor and export expiry, retention eligibility review |

All tasks are idempotent, bounded and safe to run concurrently on several instances. Running them late delays work; it never produces a duplicate effect.

The host must:

- run `accounting.tasks` on its scheduler;
- relay `outbox` to Message Queue when distributed delivery is selected (otherwise external subscribers receive nothing and local operation is unaffected);
- run Audit's relay over `auditSource` (Accounting never imports Audit);
- register `permissions` with Authorisation, `auditTypes` with Audit (adding its own policy revision and retention class) and `settingDeclarations` with Configuration;
- pass subscribed source facts to `handleSourceFact` and scheduler occurrences to `handleOccurrence`;
- call `stop()` on shutdown.

## 4. Client and server functions

### 4.1 Calling conventions

- **Typed service:** `composition.service.<operation>(event, input)`. `event` is the host's request or workload context; Accounting resolves the caller from it through `resolveCaller`. Inputs are the types in §4.6. Expected failures never throw: commands resolve to `CommandResult<T>` and queries to `QueryResult<T>`. Only composition misuse throws `AccountingCompositionError`.
- **HTTP:** the same operations under `/api/accounting/v1` (§4.7) with identical scope, validation, permissions, procedures and results.
- **Typed client:** `createAccountingClient({ baseUrl, fetch })` exposes every operation with the same names and types over HTTP. It decides nothing.
- **Nuxt:** `useAccounting()` returns the typed client bound to the configured API base and the active scope; it holds no authority.

Direct typed calls and HTTP calls enforce identical rules. No client-supplied actor, role, confirmation, policy outcome, authority epoch or certainty is accepted.

### 4.2 Common types

```ts
type Uuid = string            // RFC 9562 UUID, lower case; Accounting issues version 7 for its own records
type Instant = string         // RFC 3339 input with Z or offset; output canonical UTC 'YYYY-MM-DDTHH:mm:ss[.SSS]Z'
type LocalDate = string       // 'YYYY-MM-DD', a calendar date in the book's time zone; never derived by truncating UTC
type Decimal = string         // ^-?(0|[1-9][0-9]*)(\.[0-9]{1,12})?$, at most 38 significant digits; no exponent, no '+'
type CurrencyCode = string    // ISO 4217 alphabetic code
type Territory = string       // ISO 3166-1 alpha-2, optionally '-' + ISO 3166-2 subdivision
type Reference = string       // 1–256 characters, no control characters
type Narrative = string       // 0–4000 characters of plain text; rendered as text, never markup
type Token = string           // ^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$
type Duration = string        // ISO 8601 duration

interface Money { amount: Decimal; currency: CurrencyCode }
interface Quantity { value: Decimal; unit: Reference }
interface Digest { profile: 'sha256-v1'; value: string }    // 64 lower-case hex characters; echo, never compute (§3.2)
interface ExternalRef { owner: Token; type: Token; id: Reference; version?: Reference; tenantId?: Uuid }
interface ResourceRef { type: AccountingResourceType; id: Uuid; revision?: number }
interface PrincipalRef { kind: 'person' | 'service'; id: Token }   // id is the caller's subjectId

interface Scoped {                     // common fields of every book-scoped record
  id: Uuid; tenantId: Uuid; entityId: Uuid; bookId: Uuid
  revision: number                     // positive; incremented on each change of a mutable record
  createdAt: Instant; updatedAt: Instant
  createdBy: PrincipalRef; changedBy: PrincipalRef
}

interface Provenance {
  sourceRefs: readonly ExternalRef[]; correlationId: string
  policyRevisionId: Uuid; authorityEpoch: number; evidenceState: 'pending' | 'custody-confirmed' | 'not-required'
}

type AccountingResourceType =
  | 'entity' | 'book' | 'policy-revision' | 'account' | 'period' | 'source-fact' | 'journal' | 'rate'
  | 'open-item' | 'allocation' | 'statement' | 'reconciliation' | 'cost-layer' | 'cost-allocation'
  | 'financial-asset' | 'schedule' | 'budget' | 'commitment' | 'tax-record' | 'return' | 'authority-transition'
  | 'report-snapshot' | 'operation' | 'import' | 'export' | 'exception' | 'disposition'
```

Amounts are exact decimals. Binary floating point is never accepted or produced. Outputs use the applicable book or currency scale. A journal line amount is positive; its `side` carries direction. Statement lines and balances are signed. Mixed currencies are never summed without a qualified rate.

### 4.3 Commands, queries and results

```ts
interface CommandEnvelope<P> {
  bookId?: Uuid                // required for book-scoped operations; must equal the path value over HTTP
  idempotencyKey: Token        // required for every command except previewRecognition
  expectedRevision?: number    // required when the command targets an existing mutable record
  correlationId?: Token        // generated when absent
  effectiveDate?: LocalDate    // where the operation has a financial effective date
  mandateRef?: Reference       // standing mandate or delegated authority reference
  approvalRefs?: readonly Reference[]
  payload: P
}

type Certainty = 'confirmed' | 'not-committed' | 'pending' | 'unknown'
type OperationState = 'queued' | 'running' | 'waiting-for-approval' | 'waiting-for-provider' | 'succeeded' | 'failed' | 'cancelled' | 'unknown'

interface CommandResult<T> {
  operationId: Uuid
  action: OperationName
  state: OperationState
  certainty: Certainty
  record: T | null                    // resulting record when confirmed and disclosable
  references: readonly ResourceRef[]  // resulting and source references
  appliedRevision: number | null
  authorityEpoch: number | null
  error: AccountingPublicError | null
  reconciliation: { required: boolean; instruction: 'inspect-operation' | 'read-back-pending' | 'resolve-exception' | null; exceptionId: Uuid | null } | null
  progress: { completedUnits: number; totalUnits: number | null; percent: number | null } | null   // percent only when total is known
  evidence: 'pending' | 'custody-confirmed' | 'not-required'
  correlationId: Token
}

type QueryResult<T> =
  | { ok: true; data: T; asOf: Instant; freshness: Freshness }
  | { ok: false; error: AccountingPublicError }

interface Freshness { source: 'authoritative' | 'projection' | 'external-read'; confirmedAt: Instant; stale: boolean; coverage: 'complete' | 'partial' | 'unknown' }

interface Page<T> {
  items: readonly T[]
  nextCursor: string | null          // opaque, scoped to caller, filters and snapshot
  complete: boolean                  // false when more items exist
  snapshot: { ledgerPosition: number; asOf: Instant }
}

interface ListInput<F> {
  bookId?: Uuid; entityId?: Uuid
  filter?: F
  search?: Reference                 // matches authorised code, reference or name only
  sort?: { field: 'date' | 'code' | 'amount' | 'state' | 'id'; direction: 'asc' | 'desc' }   // ID is always the tie-breaker
  asOf?: Instant; revision?: number
  cursor?: string; limit?: number    // default 50, maximum the effective page limit (≤ 200)
}

interface AccountingPublicError {
  code: AccountingErrorCode          // e.g. 'ACCOUNTING_PERIOD_CLOSED'
  category: 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict' | 'throttled' | 'unavailable' | 'internal' | 'unclassified'
  messageKey: string                 // 'accounting.error.<lower-case suffix>'
  retry: 'no' | 'conditional' | 'unknown' | 'yes'
  outcome: 'rejected' | 'not_committed' | 'committed' | 'cancelled' | 'timed_out' | 'uncertain' | 'unknown'
  field?: string
  parameters?: readonly { name: Token; value: Token | number | boolean }[]   // at most 16
  requirement?: { minimumLevel: 'aal1' | 'aal2'; phishingResistant: boolean; maxAuthenticationAgeSeconds: number }
  retryAfterSeconds?: number        // with retry 'yes' after throttling or unavailability
  operationId?: Uuid
  correlationId: Token
}
```

A command that returns `certainty: 'confirmed'` has committed its owned effect durably. `pending` means durably accepted and still running (HTTP 202). `not-committed` means no effect. `unknown` means the effect cannot yet be established; the caller must query `getOperation` before any retry.

### 4.4 Records

Every record below is book-scoped and carries `Scoped` fields unless stated. `?` marks an optional field; arrays may be empty unless marked non-empty.

```ts
interface Entity {
  id: Uuid; tenantId: Uuid; revision: number; createdAt: Instant; updatedAt: Instant
  name: Reference
  kind: 'personal' | 'business' | 'non-profit' | 'operator'
  jurisdiction: Territory
  controller: { groupId: Uuid; mandateRef: Reference }   // IAM group whose grants govern this entity
  partyRef: ExternalRef | null                           // null only for a qualified personal unit with identityEvidenceRef
  identityEvidenceRef: Reference | null
  status: 'setup' | 'active' | 'suspended' | 'archived'
}

interface Book extends Scoped {
  name: Reference
  purpose: 'statutory' | 'management' | 'reporting-basis' | 'consolidation'
  framework: Token; basis: 'accrual' | 'cash'
  functionalCurrency: CurrencyCode; presentationCurrency: CurrencyCode
  timeZone: string; fiscalCalendar: FiscalCalendar
  policyRevisionId: Uuid | null
  authority: { mode: 'native' | 'external'; epoch: number; connectionRef: Reference | null }
  status: 'setup' | 'active' | 'suspended' | 'archived'
  readiness: BookReadiness
}
interface FiscalCalendar { yearStart: { month: number; day: number }; periodPattern: 'monthly' | 'four-four-five' | 'four-five-four' | 'five-four-four' | 'custom'; adjustmentPeriods: number }
interface BookReadiness { state: 'ready' | 'degraded' | 'blocked'; blockers: readonly { code: AccountingErrorCode; subject: string }[]; checkedAt: Instant }

interface PolicyRevision extends Scoped {
  effectiveFrom: LocalDate; effectiveTo: LocalDate | null       // half-open
  basis: 'accrual' | 'cash'
  ruleProfiles: readonly { profileId: Token; version: Token; digest: Digest }[]
  approvalLimits: readonly { action: OperationName; limit: Money }[]
  autoPostingMandates: readonly StandingMandate[]
  rounding: { scale: number; mode: 'half-even' | 'half-up' | 'down' | 'up' }
  mappings: readonly { kind: 'chart' | 'statement' | 'tax' | 'dimension' | 'source'; ref: Token; version: Token }[]
  taxRegime: Token | null
  retentionClass: Token; holdPolicy: Token
  governedRuleFamilies: readonly Token[]
  settings: Readonly<Record<string, unknown>>                   // §2.4 book settings in force
  legalQualification: { ruleRef: Reference; ruleVersion: Reference } | null
  approvedBy: readonly PrincipalRef[]
  digest: Digest
  state: 'proposed' | 'approved' | 'scheduled' | 'active' | 'superseded' | 'rejected'
}
interface StandingMandate { mandateRef: Reference; action: OperationName; sourceTypes: readonly Token[]; maximum: Money; expiresAt: Instant | null }

interface Account extends Scoped {
  code: Reference                      // unique in book
  name: Reference
  type: 'asset' | 'liability' | 'equity' | 'income' | 'expense'
  subtype: Token
  normalBalance: 'debit' | 'credit'
  parentId: Uuid | null                // no cycle, no cross-book parent
  controlKind: 'receivables' | 'payables' | 'bank' | 'tax' | 'inventory' | 'assets' | 'payroll' | 'suspense' | null
  postingAllowed: boolean; active: boolean
  statementLine: Token
  effectiveFrom: LocalDate; effectiveTo: LocalDate | null
}

interface Period extends Scoped {
  fiscalYear: number
  start: LocalDate; end: LocalDate     // half-open, contiguous, non-overlapping
  kind: 'ordinary' | 'adjustment'
  state: 'planned' | 'open' | 'closing' | 'closed' | 'locked'
  closeRevision: number
  snapshotId: Uuid | null; closeEvidence: Reference | null
}

interface SourceFact extends Scoped {
  ownerRef: ExternalRef                // the source owner and record: owner, type, id, version
  sourceRevision: Reference
  predecessorId: Uuid | null           // required for a correction
  occurredAt: Instant | null; effectiveDate: LocalDate; taxDate: LocalDate | null
  component: Token                     // recognition component, e.g. 'revenue', 'tax', 'fee'
  factKind: 'commitment' | 'delivery' | 'billing' | 'receipt' | 'payment' | 'expense' | 'accrual' | 'settlement' | 'cost' | 'quantity' | 'liability' | 'manual-evidence'
  amounts: readonly Money[]; quantities: readonly Quantity[]   // at least one, or a qualified non-monetary fact
  partyRef: ExternalRef | null
  evidenceRefs: readonly Reference[]
  digest: Digest
  sourceEffectKey: string              // book + owner + source type/id + component + revision chain
  state: 'verified' | 'held' | 'interpreted' | 'corrected' | 'rejected'
  exceptionId: Uuid | null
}

interface Journal extends Scoped {
  number: Reference | null             // assigned at posting; unique in book
  periodId: Uuid; effectiveDate: LocalDate; postedAt: Instant | null
  kind: 'manual' | 'source' | 'opening' | 'correction' | 'reversal' | 'reclassification' | 'adjustment' | 'accrual' | 'depreciation' | 'valuation' | 'write-off' | 'revaluation' | 'year-end' | 'consolidation' | 'elimination' | 'tax'
  description: Narrative
  sourceFactIds: readonly Uuid[]; evidenceRefs: readonly Reference[]   // at least one of the two
  policyRevisionId: Uuid; authorityEpoch: number
  originalJournalId: Uuid | null       // corrections and reversals
  approvals: readonly { principal: PrincipalRef; decidedAt: Instant; digest: Digest; procedureRef: Reference | null }[]
  lines: readonly JournalLine[]        // 2–1000
  totals: { debit: Decimal; credit: Decimal; difference: Decimal }   // functional currency
  contentDigest: Digest
  requirements: readonly { kind: 'approval' | 'procedure' | 'policy' | 'evidence' | 'rate' | 'period'; detail: Token }[]
  state: 'draft' | 'validated' | 'awaiting-approval' | 'approved' | 'posted' | 'cancelled' | 'rejected'
}
interface JournalLine {
  lineNo: number                       // unique ordinal from 1
  accountId: Uuid
  side: 'debit' | 'credit'
  functionalAmount: Decimal            // positive
  transactionMoney: Money | null       // required when the transaction currency differs
  rateId: Uuid | null                  // required with transactionMoney
  dimensions: readonly { dimension: Token; value: Reference }[]
  itemRef: ExternalRef | null; taxRecordId: Uuid | null; partyRef: ExternalRef | null
  narrative: Narrative | null
  reversibleRemaining?: Decimal        // posted lines only
}

interface Rate extends Scoped {
  currencyFrom: CurrencyCode; currencyTo: CurrencyCode   // 1 currencyFrom = rate currencyTo
  rate: Decimal                        // positive
  effectiveDate: LocalDate; effectiveAt: Instant | null
  source: Reference; method: 'spot' | 'average' | 'closing' | 'historical' | 'contractual' | 'budget'
  approvalRef: Reference | null; state: 'pending' | 'approved' | 'rejected'
}

interface OpenItem extends Scoped {
  journalLineRef: { journalId: Uuid; lineNo: number }
  partyRef: ExternalRef; sourceRef: ExternalRef | null
  direction: 'receivable' | 'payable' | 'credit' | 'unapplied'
  originalMoney: Money; outstandingMoney: Money        // outstanding derived from allocations
  dueDate: LocalDate; terms: Token | null
  dispute: { disputed: boolean; reason: Reference | null; since: Instant | null }
  ageing: { bucket: number; daysPastDue: number; asOf: LocalDate }
  state: 'open' | 'partly-allocated' | 'settled' | 'written-off'
}
interface Allocation extends Scoped {
  items: readonly { openItemId: Uuid; amount: Money }[]          // non-empty
  settlementRef: { kind: 'journal-line' | 'statement-line'; id: Reference }
  rateId: Uuid | null; realisedDifference: Money | null
  effectiveDate: LocalDate; reversalOf: Uuid | null; evidenceRef: Reference
  journalId: Uuid | null               // when recognition changes
  state: 'active' | 'reversed'
}

interface Statement extends Scoped {
  bankAccountId: Uuid                  // a cash account in the book
  externalStatementId: Reference
  periodStart: LocalDate; periodEnd: LocalDate
  openingMoney: Money; closingMoney: Money             // opening + sum(lines) = closing
  lineCount: number; sourceRevision: Reference; evidenceDigest: Digest
  supersedes: Uuid | null; state: 'validated' | 'superseded' | 'rejected'
}
interface StatementLine { lineId: Reference; valueDate: LocalDate; transactionDate: LocalDate; signedMoney: Money; reference: Reference | null; counterpartyLabel: Reference | null; matchedAmount: Decimal; state: 'unmatched' | 'partly-matched' | 'matched' | 'explained' }

interface Reconciliation extends Scoped {
  accountId: Uuid; statementId: Uuid; ledgerPosition: number
  matches: readonly { matchId: Uuid; statementLineIds: readonly Reference[]; ledgerLineRefs: readonly { journalId: Uuid; lineNo: number; amount: Decimal }[]; difference: Money; reason: Token | null; adjustmentJournalId: Uuid | null }[]
  variances: readonly { varianceId: Uuid; amount: Money; reason: Token; disposition: 'matched' | 'explained' | 'adjustment-proposed' | 'unresolved' }[]
  totals: { statementBalance: Money; ledgerBalance: Money; unresolved: Money }
  contentDigest: Digest
  approvalRef: Reference | null; closedAt: Instant | null; reopenOf: Uuid | null
  state: 'draft' | 'matching' | 'review' | 'reconciled' | 'exception' | 'cancelled'
}

interface CostLayer extends Scoped {
  itemRef: ExternalRef; unit: Reference
  quantity: Decimal; remainingQuantity: Decimal
  originalValue: Money; remainingValue: Money
  method: 'specific' | 'fifo' | 'weighted-average'
  movementRef: ExternalRef; costEvidenceRefs: readonly Reference[]   // non-empty
  allocationRuleRef: Token | null; effectiveDate: LocalDate
  state: 'provisional' | 'confirmed' | 'held' | 'consumed' | 'corrected'
}
interface CostAllocation extends Scoped {
  sourceCosts: readonly { ref: ExternalRef; money: Money }[]          // non-empty
  targets: readonly { ref: ExternalRef; weight: Decimal; allocated: Money }[]   // non-empty
  driver: 'quantity' | 'value' | 'weight' | 'labour-hours' | 'machine-hours' | 'explicit-share'
  unallocatedMoney: Money; ruleRef: Token; journalIds: readonly Uuid[]
  state: 'proposed' | 'posted' | 'corrected'
}
interface FinancialAsset extends Scoped {
  assetRef: ExternalRef                // Asset's operational record; custodian is not the reporting owner
  class: Token; kind: 'tangible' | 'intangible' | 'right-of-use'
  recognitionDate: LocalDate; availableDate: LocalDate | null
  cost: Money; residual: Money
  usefulLife: { duration?: Duration; units?: Quantity }
  method: 'straight-line' | 'reducing-balance' | 'units-of-production'
  accumulated: Money; impairment: Money; carrying: Money
  leaseScheduleId: Uuid | null; disposalDate: LocalDate | null
  state: 'proposed' | 'recognised' | 'in-use' | 'impaired' | 'disposed'
}
interface Schedule extends Scoped {
  kind: 'accrual' | 'deferral' | 'prepayment' | 'loan' | 'depreciation' | 'lease' | 'recurring-journal'
  sourceRef: ExternalRef | null; accountIds: readonly Uuid[]
  start: LocalDate; end: LocalDate | null
  terms: { amount: Money; rate: Decimal | null; frequency: Duration; method: Token; timeZone: string }
  instalments: readonly { occurrenceKey: Token; dueDate: LocalDate; principal: Money | null; interest: Money | null; release: Money | null; journalId: Uuid | null; state: 'due' | 'posted' | 'held' | 'missed' | 'skipped' }[]   // non-empty
  policyRevisionId: Uuid; registrationRef: Reference | null
  state: 'draft' | 'active' | 'paused' | 'completed' | 'cancelled'
}
interface Budget extends Scoped {
  periodIds: readonly Uuid[]; dimensions: readonly { dimension: Token; value: Reference }[]
  parentId: Uuid | null
  kind: 'plan' | 'approved'
  approvedMoney: Money
  capacity: { reserved: Money; committed: Money; recognised: Money; paid: Money; remaining: Money; certainty: 'confirmed' | 'unknown' }
  amendmentOf: Uuid | null; approvalRef: Reference | null; contentDigest: Digest
  state: 'proposed' | 'approved' | 'superseded' | 'rejected'
}
interface Commitment extends Scoped {
  allocationId: Uuid                   // the approved budget allocation
  sourceRef: ExternalRef; purpose: Reference
  originalMoney: Money; reservedMoney: Money; committedMoney: Money; consumedMoney: Money; releasedMoney: Money
  remainingMoney: Money                // derived
  budgetRate: { rateId: Uuid } | null  // required when currency differs from the budget
  expiresAt: Instant | null            // required while reserved and uncommitted
  mandateRef: Reference
  state: 'active' | 'committed' | 'partly-consumed' | 'consumed' | 'released' | 'expired' | 'uncertain'
}
interface TaxRecord extends Scoped {
  regimeRef: Token; registrationRef: Reference; periodId: Uuid; taxDate: LocalDate
  baseMoney: Money; rate: Decimal; treatment: Token; direction: 'input' | 'output'; recoverable: boolean
  taxMoney: Money; sourceRef: ExternalRef | null; journalId: Uuid | null; cellMappings: readonly Token[]
}
interface TaxReturn extends Scoped {
  regimeRef: Token; registrationRef: Reference; periodIds: readonly Uuid[]
  cells: readonly { cell: Token; amount: Money; taxRecordCount: number }[]
  schemaRef: Token; snapshotId: Uuid; payloadDigest: Digest
  submission: { destination: 'integration' | 'offline'; operationId: Uuid | null; transportReceipt: Reference | null; regulatorReceipt: Reference | null; receivedAt: Instant | null } | null
  correctionOf: Uuid | null
  state: 'draft' | 'validated' | 'approved' | 'submitted' | 'pending' | 'accepted' | 'rejected' | 'unknown' | 'amended' | 'superseded'
}
interface AuthorityTransition extends Scoped {
  from: { mode: 'native' | 'external'; connectionRef: Reference | null; epoch: number }
  to: { mode: 'native' | 'external'; connectionRef: Reference | null }
  migration: 'full-history' | 'opening-only'
  effectiveBoundary: LocalDate; mappingRevision: Token
  capabilities: ExternalCapabilities | null
  previewDigest: Digest | null
  variances: readonly { kind: 'trial-balance' | 'open-items' | 'subledger' | 'statement' | 'in-flight'; amount: Money | null; count: number; resolved: boolean }[]
  approvals: readonly { principal: PrincipalRef; decidedAt: Instant }[]
  checkpoint: Reference | null
  state: 'preflight' | 'previewed' | 'approved' | 'frozen' | 'transferring' | 'verifying' | 'activated' | 'aborted' | 'uncertain'
}
interface ReportSnapshot extends Scoped {
  kind: ReportKind
  range: { from: LocalDate; to: LocalDate } | null; asOf: LocalDate | null   // exactly one
  basis: Token; authorityEpoch: number; ledgerPosition: number
  mappingRefs: readonly Token[]; policyRevisionIds: readonly Uuid[]
  currency: CurrencyCode; conversion: { method: Token; rateSetRef: Reference } | null
  filters: Readonly<Record<string, string>>; comparative: { from: LocalDate; to: LocalDate } | null
  lines: readonly ReportLine[]
  coverage: { complete: boolean; includedBookIds: readonly Uuid[]; excludedBookIds: readonly Uuid[]; unresolvedVariance: Money | null }
  reconciliation: 'reconciled' | 'unreconciled' | 'not-applicable'
  digest: Digest; supersedes: Uuid | null
  state: 'preview' | 'draft' | 'approved' | 'issued' | 'restated'
}
type ReportKind = 'general-ledger' | 'journal-listing' | 'trial-balance' | 'profit-and-loss' | 'balance-sheet' | 'cash-flow' | 'changes-in-equity' | 'aged-receivables' | 'aged-payables' | 'bank-reconciliation' | 'budget-actual' | 'stock-valuation' | 'asset-roll-forward' | 'tax-control' | 'consolidation'
interface ReportLine { lineKey: Token; level: number; labelKey: string; amounts: readonly { column: Token; money: Money | null; state: 'value' | 'zero' | 'not-applicable' | 'unknown' }[]; drill: { accountIds: readonly Uuid[] } | null }

interface Operation extends Scoped {
  action: OperationName; actor: PrincipalRef
  idempotencyKey: Token; requestDigest: Digest; expectedRevision: number | null
  state: OperationState; certainty: Certainty
  resultRefs: readonly ResourceRef[]; safeError: AccountingPublicError | null
  correlationId: Token; attempt: number; deadline: Instant
  checkpoint: Reference | null; progress: CommandResult<unknown>['progress']; authorityEpoch: number
}
interface ImportBatch extends Scoped {
  format: 'json-dataset' | 'csv'; template: 'journals' | 'statement-lines' | 'opening-balances' | 'budgets' | 'dataset'; schemaVersion: Token
  manifestDigest: Digest; objectRef: Reference | null; rowCounts: { total: number; accepted: number; rejected: number; unknown: number }
  previewDigest: Digest | null; mappingRef: Token | null
  itemReceipts: readonly { unit: number; state: 'accepted' | 'rejected' | 'unknown'; errorCode: AccountingErrorCode | null; resultRefs: readonly ResourceRef[] }[]
  checkpoint: number; expiresAt: Instant
  state: 'staged' | 'validated' | 'invalid' | 'approved' | 'committing' | 'committed' | 'partially-committed' | 'expired' | 'cancelled'
}
interface ExportBatch extends Scoped {
  format: 'json-dataset' | 'csv' | 'pdf' | 'xlsx'; scope: Readonly<Record<string, string>>; snapshotPosition: number
  manifest: { recordCounts: Readonly<Record<string, number>>; sha256: string | null; bytes: number | null } | null
  expiresAt: Instant; retrievals: number
  state: 'requested' | 'preparing' | 'ready' | 'expired' | 'failed'
}
interface AccountingException extends Scoped {
  subjectRef: ResourceRef | ExternalRef; kind: 'source-conflict' | 'source-unverified' | 'duplicate-conflict' | 'recognition' | 'currency' | 'authority' | 'reconciliation' | 'valuation' | 'evidence' | 'provider-outcome' | 'restore'
  sourceRevision: Reference | null; amount: Money | null; reason: Token
  decisionRef: Reference | null; resolution: { action: 'retry' | 'hold' | 'correct' | 'disposition' | 'accept-evidence'; resultRef: ResourceRef | null } | null
  state: 'open' | 'held' | 'resolved'
}
interface Disposition extends Scoped {
  recordClass: Token; scope: Readonly<Record<string, string>>; action: 'hold' | 'release-hold' | 'restrict' | 'erase'
  mandateRef: Reference; legalRef: Reference | null; privacyRef: Reference | null
  outcome: 'retained' | 'restricted' | 'erased' | 'partial' | 'refused' | null; reasons: readonly Token[]
}
```

Relationships: an entity has many books; a book has many of every other record. A journal has 2–1000 lines; each line has exactly one account. One source fact may support many effects, but only one effect per source-effect key. Allocations and reconciliation matches never exceed the source line or outstanding balance. Budget hierarchies and commitments stay within one book. External records are referenced, never copied as authority. Derived values (balances, ageing, capacity, carrying amounts, counts) are reproducible from committed data at a stated snapshot position.

### 4.5 Lifecycles

Transitions not listed are refused with `ACCOUNTING_REVISION_CONFLICT` (stale revision) or the state-specific code shown.

| Record | Transitions (operation) | Refusal |
|---|---|---|
| Entity, Book | `setup` → `active` (`changeBook`/`changeEntity` action `activate`, after approved policy, chart, periods, authority, reconciled opening and legal qualification); `active` → `suspended` (reads and resolution of existing work only) → `active`; any → `archived` once obligations, access, export and retention are resolved | `ACCOUNTING_BOOK_NOT_READY` |
| PolicyRevision | `proposed` → `approved` (`approvePolicy`) → `scheduled` → `active` on its effective date → `superseded`; `proposed` → `rejected`. Approved revisions are immutable | `ACCOUNTING_APPROVAL_REQUIRED` |
| Period | `planned` → `open` → `closing` (ordinary posting held; close adjustments only) → `closed` (`closePeriod`) → `locked`; `closed` → `open` by reopen with distinct approval, legal permission and reason (new close revision). `locked` never reopens unless legal qualification explicitly permits | `ACCOUNTING_PERIOD_CLOSED`, `ACCOUNTING_PERIOD_CONFLICT` |
| Journal | `draft` ⇄ edit; `draft` → `validated` or `awaiting-approval` (`validateJournal`); `awaiting-approval` → `approved` (`approveJournal`) or `rejected`; `validated`/`approved` → `posted` (`postJournal`); `draft`/`validated`/`awaiting-approval` → `cancelled`. Any edit returns to `draft` and voids validation and approvals. Posted journals are immutable; correct them with `correctJournal` | `ACCOUNTING_APPROVAL_REQUIRED`, `ACCOUNTING_UNBALANCED` |
| SourceFact | `verified` → `interpreted` (effect posted or proposed); `held` → `verified` on resolution; `verified` → `corrected` by a successor revision; `rejected` is terminal | `ACCOUNTING_SOURCE_CONFLICT` |
| OpenItem | `open` → `partly-allocated` → `settled`; reversal of an allocation moves back; `written-off` via a posted write-off journal. Dispute is an independent flag | `ACCOUNTING_ALLOCATION_EXCEEDED` |
| Reconciliation | `draft` → `matching` → `review` → `reconciled` (`finishReconciliation`, approval) or `exception` or `cancelled`; `reconciled` → new linked session by `reopenReconciliation` (approval; prior result preserved) | `ACCOUNTING_RECONCILIATION_VARIANCE` |
| Budget | `proposed` → `approved` → `superseded` by an approved amendment; `proposed` → `rejected` | `ACCOUNTING_APPROVAL_REQUIRED` |
| Commitment | `active` → `committed` → `partly-consumed` → `consumed`; `active` → `released` or `expired`; committed amounts fall only on confirmed cancellation, recognition or adjustment; external-authority uncertainty → `uncertain` (capacity held) | `ACCOUNTING_BUDGET_EXCEEDED` |
| TaxReturn | `draft` → `validated` → `approved` (exact payload digest) → `submitted` → `pending` → `accepted` / `rejected` / `unknown`; `accepted` or `rejected` → `amended` by a linked correction; `superseded` by a later approved return | `ACCOUNTING_RETURN_INVALID`, `ACCOUNTING_FILING_REJECTED` |
| ReportSnapshot | `preview` (never persisted as issued) → `draft` → `approved` → `issued` (immutable) → `restated` by a linked successor | `ACCOUNTING_APPROVAL_REQUIRED` |
| AuthorityTransition | `preflight` → `previewed` → `approved` (two distinct actors) → `frozen` → `transferring` → `verifying` → `activated`; `aborted` from any stage before activation; failure with unproven outcome → `uncertain` (affected operations frozen until resolved) | `ACCOUNTING_AUTHORITY_CONFLICT` |
| Operation | `queued` → `running` → `waiting-for-approval` / `waiting-for-provider` → `succeeded` / `failed` / `cancelled` / `unknown` | `ACCOUNTING_JOB_CANCELLED`, `ACCOUNTING_DEADLINE_EXCEEDED` |
| ImportBatch | `staged` → `validated` or `invalid` → `approved` → `committing` → `committed` / `partially-committed`; `staged`/`validated` → `expired` or `cancelled` | `ACCOUNTING_IMPORT_INVALID` |
| ExportBatch | `requested` → `preparing` → `ready` → `expired`; `preparing` → `failed` | `ACCOUNTING_EXPORT_EXPIRED` |

### 4.6 Operations

`OperationName` is the union of the operation names below. Command inputs are `CommandEnvelope<Payload>`; queries take `ListInput<Filter>` or an identifier. `ACCOUNTING_JSON_SCHEMAS[operation]` holds the JSON Schema (Draft 2020-12) of each input; it is authoritative for validation and equal in meaning to these types.

```ts
interface AccountingCommandPayloads {
  createEntity: { name: Reference; kind: Entity['kind']; jurisdiction: Territory; controller: Entity['controller']; partyRef?: ExternalRef; identityEvidenceRef?: Reference }
  changeEntity: { entityId: Uuid; action: 'change' | 'activate' | 'suspend' | 'resume' | 'archive'; changes?: Partial<Pick<Entity, 'name' | 'partyRef' | 'identityEvidenceRef'>>; reason?: Narrative }
  createBook: { entityId: Uuid; name: Reference; purpose: Book['purpose']; framework: Token; basis: Book['basis']; functionalCurrency: CurrencyCode; presentationCurrency?: CurrencyCode; timeZone: string; fiscalCalendar: FiscalCalendar; firstFiscalYear: number }
  changeBook: { action: 'change' | 'activate' | 'suspend' | 'resume' | 'archive'; changes?: { name?: Reference; presentationCurrency?: CurrencyCode }; reason?: Narrative }
  proposePolicy: { effectiveFrom: LocalDate; effectiveTo?: LocalDate; ruleProfiles: PolicyRevision['ruleProfiles']; rounding: PolicyRevision['rounding']; mappings: PolicyRevision['mappings']; approvalLimits?: PolicyRevision['approvalLimits']; autoPostingMandates?: readonly StandingMandate[]; taxRegime?: Token | null; retentionClass: Token; holdPolicy: Token; governedRuleFamilies?: readonly Token[]; settings?: Readonly<Record<string, unknown>> }
  approvePolicy: Approval & { policyRevisionId: Uuid }
  saveAccount: { accountId?: Uuid; action: 'create' | 'change' | 'deactivate'; account?: Omit<Account, keyof Scoped | 'active'>; effectiveFrom: LocalDate }
  definePeriods: { fiscalYear: number; periods?: readonly { start: LocalDate; end: LocalDate; kind: Period['kind'] }[] }   // omitted: generated from the fiscal calendar
  changePeriod: { periodId: Uuid; action: 'open' | 'start-closing' | 'reopen' | 'lock'; reason?: Narrative; evidenceRefs?: readonly Reference[] }
  previewClose: { periodId: Uuid; yearEnd?: boolean }
  closePeriod: Approval & { periodId: Uuid; previewId: Uuid; acceptedExceptions?: readonly { exceptionId: Uuid; reason: Narrative }[] }
  recordFact: RecordFactInput['payload']
  previewRecognition: { sourceFactIds: readonly Uuid[]; treatment?: Token; rateIds?: readonly Uuid[] }
  saveJournal: { journalId?: Uuid; effectiveDate: LocalDate; kind: Journal['kind']; description: Narrative; sourceFactIds?: readonly Uuid[]; evidenceRefs?: readonly Reference[]; lines: readonly Omit<JournalLine, 'reversibleRemaining'>[] }
  validateJournal: { journalId: Uuid; contentDigest: Digest }
  approveJournal: Approval & { journalId: Uuid }
  postJournal: { journalId: Uuid; contentDigest: Digest }
  cancelJournal: { journalId: Uuid; reason: Narrative }
  correctJournal: { journalId: Uuid; method: 'reverse' | 'reclassify' | 'adjust'; lines?: readonly { lineNo: number; amount?: Decimal; accountId?: Uuid }[]; effectiveDate: LocalDate; reason: Narrative; evidenceRefs: readonly Reference[] }
  approveRate: { currencyFrom: CurrencyCode; currencyTo: CurrencyCode; rate: Decimal; effectiveDate: LocalDate; effectiveAt?: Instant; source: Reference; method: Rate['method'] }
  allocateSettlement: { settlementRef: Allocation['settlementRef']; items: readonly { openItemId: Uuid; amount: Money }[]; rateId?: Uuid; effectiveDate: LocalDate; evidenceRef: Reference }
  reverseAllocation: { allocationId: Uuid; reason: Narrative }
  setDispute: { openItemId: Uuid; disputed: boolean; reason?: Reference }
  proposeWriteOff: { openItemId: Uuid; amount: Money; evidenceRefs: readonly Reference[]; kind: 'write-off' | 'expected-credit-loss' }
  importStatement: { bankAccountId: Uuid; externalStatementId: Reference; periodStart: LocalDate; periodEnd: LocalDate; openingMoney: Money; closingMoney: Money; lines?: readonly Omit<StatementLine, 'matchedAmount' | 'state'>[]; importId?: Uuid; supersedes?: Uuid; evidenceDigest?: Digest }   // lines (≤ batch limit) or a staged import
  startReconciliation: { accountId: Uuid; statementId: Uuid }
  matchReconciliation: { reconciliationId: Uuid; changes: readonly ({ op: 'match'; statementLineIds: readonly Reference[]; ledgerLineRefs: readonly { journalId: Uuid; lineNo: number; amount: Decimal }[]; reason?: Token } | { op: 'unmatch'; matchId: Uuid } | { op: 'explain'; varianceId: Uuid; reason: Token } | { op: 'propose-adjustment'; statementLineIds: readonly Reference[]; accountId: Uuid })[] }
  finishReconciliation: Approval & { reconciliationId: Uuid }
  reopenReconciliation: { reconciliationId: Uuid; reason: Narrative }
  prepareValuation: { method: CostLayer['method']; itemRefs?: readonly ExternalRef[]; sourceFactIds: readonly Uuid[]; allocation?: { driver: CostAllocation['driver']; targets: readonly { ref: ExternalRef; weight?: Decimal }[] }; asOf: LocalDate; recoverableValues?: readonly { itemRef: ExternalRef; value: Money; evidenceRef: Reference }[] }
  changeFinancialAsset: { financialAssetId?: Uuid; action: 'recognise' | 'improve' | 'remeasure' | 'impair' | 'reverse-impairment' | 'dispose'; asset?: Partial<Omit<FinancialAsset, keyof Scoped | 'accumulated' | 'carrying' | 'state'>>; proceeds?: Money; evidenceRefs: readonly Reference[] }
  saveSchedule: { scheduleId?: Uuid; action: 'create' | 'amend' | 'pause' | 'resume' | 'stop'; schedule?: Omit<Schedule, keyof Scoped | 'instalments' | 'registrationRef' | 'state'>; effectiveFrom?: LocalDate }
  runSchedule: { scheduleId: Uuid; occurrenceKey: Token }
  proposeBudget: { budgetId?: Uuid; action: 'baseline' | 'amend' | 'allocate'; periodIds: readonly Uuid[]; dimensions: Budget['dimensions']; parentId?: Uuid; kind: Budget['kind']; approvedMoney: Money; overrideReason?: Narrative }
  approveBudget: Approval & { budgetId: Uuid }
  reserveBudget: { allocationId: Uuid; amount: Money; purpose: Reference; sourceRef: ExternalRef; expiresAt?: Instant; mandateRef: Reference; rateId?: Uuid }
  changeCommitment: { commitmentId: Uuid; action: 'commit' | 'consume' | 'release' | 'extend' | 'correct'; amount?: Money; obligationRef?: ExternalRef; expiresAt?: Instant; evidenceRef: Reference }
  prepareReturn: { regimeRef: Token; registrationRef: Reference; periodIds: readonly Uuid[]; correctionOf?: Uuid }
  approveReturn: Approval & { returnId: Uuid }
  submitReturn: { returnId: Uuid; payloadDigest: Digest; destination: 'integration' | 'offline' }
  recordFilingEvidence: { returnId: Uuid; kind: 'regulator-receipt' | 'regulator-rejection' | 'offline-receipt'; receiptRef: Reference; receivedAt: Instant; evidenceDigest: Digest }
  prepareReport: { kind: ReportKind; range?: { from: LocalDate; to: LocalDate }; asOf?: LocalDate; currency?: CurrencyCode; dimensions?: Readonly<Record<string, string>>; comparative?: { from: LocalDate; to: LocalDate }; consolidation?: { sourceBooks: readonly { bookId: Uuid; snapshotId?: Uuid }[]; rateSetRef: Reference; eliminationJournalIds: readonly Uuid[] } }
  approveReport: Approval & { snapshotId: Uuid }
  issueReport: { snapshotId: Uuid; audienceRef: Reference; publicationIntent: 'internal' | 'handoff' }
  previewTransition: { to: AuthorityTransition['to']; migration: AuthorityTransition['migration']; effectiveBoundary: LocalDate; mappingRevision: Token }
  executeTransition: { transitionId: Uuid; previewDigest: Digest }
  resolveTransition: { transitionId: Uuid; decision: 'resume' | 'abort' | 'activate'; evidenceRefs: readonly Reference[] }
  stageImport: { format: ImportBatch['format']; template: ImportBatch['template']; schemaVersion: Token; content?: string; objectRef?: Reference; sha256: string; size: number }   // content ≤ file limit, UTF-8
  validateImport: { importId: Uuid; mappingRef?: Token }
  commitImport: { importId: Uuid; previewDigest: Digest }
  requestExport: { format: ExportBatch['format']; scope: { kind: 'dataset' | 'journals' | 'open-items' | 'statements' | 'report'; from?: LocalDate; to?: LocalDate; snapshotId?: Uuid }; fields?: readonly Token[] }
  resolveException: { exceptionId: Uuid; action: NonNullable<AccountingException['resolution']>['action']; evidenceRefs?: readonly Reference[]; reason: Narrative }
  controlOperation: { operationId: Uuid; action: 'cancel' | 'resume' | 'reconcile'; evidenceRefs?: readonly Reference[] }
  requestSettingsChange: { changes: Readonly<Record<string, unknown>>; effectiveFrom: LocalDate }
  requestDisposition: { recordClass: Token; scope: Readonly<Record<string, string>>; action: Disposition['action']; mandateRef: Reference; evidenceRefs: readonly Reference[] }
}
interface Approval { decision: 'approve' | 'reject'; contentDigest: Digest; reason?: Narrative }

interface RecordFactInput extends CommandEnvelope<{
  ownerRef: ExternalRef; sourceRevision: Reference; predecessor?: { sourceRevision: Reference }
  occurredAt?: Instant; effectiveDate: LocalDate; taxDate?: LocalDate
  component: Token; factKind: SourceFact['factKind']
  amounts: readonly Money[]; quantities?: readonly Quantity[]
  partyRef?: ExternalRef; evidenceRefs: readonly Reference[]
  manual?: { qualifiedBy: 'accountant'; justification: Narrative }   // manual evidence; never impersonates a source owner
}> {}
```

| Operation | HTTP (`B` = `/books/:bookId`) | Permission (§5) | Result | Success |
|---|---|---|---|---|
| `listEntities` / `getEntity` | `GET /entities` ; `GET /entities/:id` | `read` | `Page<Entity>` / `Entity` | 200 |
| `createEntity` / `changeEntity` | `POST /entities` ; `POST /entities/:id/change` | `administer` | `Entity` | 201 / 200 |
| `listBooks` / `getBook` | `GET /books` ; `GET B` | `read` | `Page<Book>` / `Book` with readiness | 200 |
| `createBook` / `changeBook` | `POST /books` ; `POST B/change` | `administer` | `Book` | 201 / 200 |
| `listPolicies` / `proposePolicy` / `approvePolicy` | `GET B/policies` ; `POST B/policies` ; `POST B/policies/:id/approve` | `read` / `policy.manage` / `approve` | `Page<PolicyRevision>` / `PolicyRevision` | 200 / 201 / 200 |
| `listAccounts` / `saveAccount` | `GET B/accounts` ; `POST B/accounts` | `read` / `administer` | `Page<Account>` / `Account` | 200 / 201 or 200 |
| `listPeriods` / `definePeriods` | `GET B/periods` ; `POST B/periods` | `read` / `period.manage` | `Page<Period>` / `Period[]` | 200 / 201 |
| `changePeriod` / `previewClose` / `closePeriod` | `POST B/periods/:id/change` ; `POST B/periods/:id/preview-close` ; `POST B/periods/:id/close` | `period.manage` / `period.manage` / `period.close` | `Period` / `ClosePreview` / `Period` + `ReportSnapshot` ref | 200 / 200 or 202 / 200 or 202 |
| `recordFact` / `listFacts` | `POST B/facts` ; `GET B/facts` | `source.submit` / `read` | `SourceFact` / `Page<SourceFact>` | 201 or 200 (duplicate) / 200 |
| `previewRecognition` | `POST B/recognition/preview` | `journal.prepare` | `RecognitionProposal` (no effect) | 200 |
| `listJournals` / `getJournal` | `GET B/journals` ; `GET B/journals/:id` | `read` | `Page<Journal>` / `Journal` (restricted fields masked) | 200 |
| `saveJournal` / `validateJournal` | `POST B/journals` ; `POST B/journals/:id/validate` | `journal.prepare` | `Journal` | 201 or 200 / 200 |
| `approveJournal` / `postJournal` / `cancelJournal` | `POST B/journals/:id/approve` ; `.../post` ; `.../cancel` | `approve` / `journal.post` / `journal.prepare` | `Journal` | 200 (post: 200 confirmed, 202 external pending) |
| `correctJournal` | `POST B/journals/:id/correct` | `journal.prepare` | linked draft `Journal` | 201 |
| `listRates` / `approveRate` | `GET B/rates` ; `POST B/rates` | `read` / `policy.manage` | `Page<Rate>` / `Rate` | 200 / 201 |
| `listOpenItems` / `getOpenItem` | `GET B/open-items` ; `GET B/open-items/:id` | `subledger.read` | `Page<OpenItem>` / `OpenItem` | 200 |
| `allocateSettlement` / `reverseAllocation` / `setDispute` | `POST B/allocations` ; `POST B/allocations/:id/reverse` ; `POST B/open-items/:id/dispute` | `reconcile.manage` | `Allocation` / `Allocation` / `OpenItem` | 201 / 200 / 200 |
| `proposeWriteOff` | `POST B/open-items/:id/write-off` | `journal.prepare` | draft `Journal` | 201 |
| `listStatements` / `importStatement` | `GET B/statements` ; `POST B/statements` | `bank.read` / `reconcile.manage` | `Page<Statement>` / `Statement` | 200 / 201 or 202 |
| `listReconciliations` / `getReconciliation` / `startReconciliation` | `GET B/reconciliations` ; `GET B/reconciliations/:id` ; `POST B/reconciliations` | `bank.read` / `bank.read` / `reconcile.manage` | `Page<Reconciliation>` / `Reconciliation` with candidates | 200 / 200 / 201 |
| `matchReconciliation` / `finishReconciliation` / `reopenReconciliation` | `POST B/reconciliations/:id/match` ; `.../finish` ; `.../reopen` | `reconcile.manage` / `reconcile.approve` / `reconcile.approve` | `Reconciliation` | 200 / 200 / 201 |
| `listValuations` / `prepareValuation` | `GET B/valuations` ; `POST B/valuations` | `valuation.read` / `valuation.manage` | `Page<CostLayer>` / `ValuationProposal` + draft `Journal` | 200 / 201 or 202 |
| `listAssets` / `changeFinancialAsset` | `GET B/financial-assets` ; `POST B/financial-assets` | `valuation.read` / `valuation.manage` | `Page<FinancialAsset>` / `FinancialAsset` + draft `Journal` | 200 / 201 |
| `listSchedules` / `saveSchedule` / `runSchedule` | `GET B/schedules` ; `POST B/schedules` ; `POST B/schedules/:id/run` | `read` / `schedule.manage` / `schedule.manage` | `Page<Schedule>` / `Schedule` / `Operation` | 200 / 201 or 200 / 202 |
| `listBudgets` / `proposeBudget` / `approveBudget` | `GET B/budgets` ; `POST B/budgets` ; `POST B/budgets/:id/approve` | `budget.read` / `budget.manage` / `approve` | `Page<Budget>` / `Budget` | 200 / 201 / 200 |
| `reserveBudget` / `changeCommitment` / `getCommitment` | `POST B/reservations` ; `POST B/reservations/:id/change` ; `GET B/reservations/:id` | `budget.reserve` / `budget.reserve` / `budget.read` | `Commitment` | 201 / 200 / 200 |
| `listTax` / `prepareReturn` / `getReturn` | `GET B/tax` ; `POST B/returns` ; `GET B/returns/:id` | `tax.read` / `tax.manage` / `tax.read` | `Page<TaxRecord \| TaxReturn>` / `TaxReturn` | 200 / 201 or 202 / 200 |
| `approveReturn` / `submitReturn` / `recordFilingEvidence` | `POST B/returns/:id/approve` ; `.../submit` ; `.../evidence` | `approve` / `tax.submit` / `tax.submit` | `TaxReturn` / `Operation` / `TaxReturn` | 200 / 202 / 200 |
| `queryFinancialReport` / `prepareReport` / `getReport` | `GET B/reports` ; `POST B/reports` ; `GET B/reports/:id` | `report.read` | `ReportSnapshot` (preview) / `ReportSnapshot` or job / `ReportSnapshot` | 200 / 201 or 202 / 200 |
| `approveReport` / `issueReport` | `POST B/reports/:id/approve` ; `.../issue` | `approve` / `report.issue` | `ReportSnapshot` | 200 |
| `getAuthority` / `previewTransition` / `getTransition` | `GET B/authority` ; `POST B/authority/transitions` ; `GET B/authority/transitions/:id` | `read` / `authority.manage` / `read` | `Book['authority']` + sync status / `AuthorityTransition` | 200 / 201 or 202 / 200 |
| `executeTransition` / `resolveTransition` | `POST B/authority/transitions/:id/execute` ; `.../resolve` | `authority.change` | `Operation` / `AuthorityTransition` | 202 / 200 |
| `stageImport` / `validateImport` / `commitImport` / `getImport` | `POST B/imports` ; `.../:id/validate` ; `.../:id/commit` ; `GET B/imports/:id` | `exchange.import` | `ImportBatch` | 201 / 200 or 202 / 202 / 200 |
| `requestExport` / `getExport` | `POST B/exports` ; `GET B/exports/:id` | `exchange.export` | `ExportBatch` / manifest and content or `ACCOUNTING_EXPORT_EXPIRED` | 202 / 200 |
| `listExceptions` / `resolveException` | `GET B/exceptions` ; `POST B/exceptions/:id/resolve` | `read` / `reconcile.approve` | `Page<AccountingException>` / `AccountingException` | 200 |
| `listOperations` / `getOperation` / `controlOperation` | `GET B/operations` ; `GET B/operations/:id` ; `POST B/operations/:id/control` | `operation.read` / `operation.read` / `operation.manage` | `Page<Operation>` / `Operation` | 200 |
| `getSettings` / `requestSettingsChange` | `GET B/settings` ; `POST B/settings` | `read` / `policy.manage` | effective settings with provenance / pending `PolicyRevision` | 200 / 201 |
| `getSourceStatus` | `GET B/source-status` | `source.submit` (service callers, own registered owner only) or `read` | `SourceStatus` | 200 |
| `getHealth` | `GET /health` | `operations.health` | `AccountingReadiness` (no financial data) | 200 |
| `requestDisposition` | `POST B/disposition` | `privacy.manage` | `Disposition` | 200 or 202 |

`getReconciliation`, `getReturn`, `getReport`, `getTransition` and `getImport` are the detail reads that the approved design requires for resuming an interrupted record; they add no capability.

**Source status.** `getSourceStatus` is the source-facing query: it takes one owner, type and id (optionally one revision) and returns only the posting, open-amount, settlement and reservation state of that source, never other counterpart activity. An unknown source returns `posting: 'not-recorded'` with empty arrays. A service caller may ask only about the owner it is registered for (§4.11); anything else is `ACCOUNTING_SCOPE_UNAVAILABLE`. Listing across sources needs `accounting.books:view` or the specialist view permission.

**Query inputs.** Every list input is `ListInput<Filter>`; every filter member is optional and members combine with AND. Date ranges `from`/`to` are inclusive. `B` queries require `bookId`.

```ts
type InBook<K extends string> = { bookId: Uuid } & Record<K, Uuid>
type DateRange = { from?: LocalDate; to?: LocalDate }

interface AccountingQueryInputs {
  listEntities: ListInput<{ kind?: Entity['kind']; status?: Entity['status'] }>
  getEntity: { entityId: Uuid }
  listBooks: ListInput<{ status?: Book['status']; purpose?: Book['purpose'] }>
  getBook: { bookId: Uuid }
  listPolicies: ListInput<{ state?: PolicyRevision['state']; effectiveOn?: LocalDate }>
  listAccounts: ListInput<{ type?: Account['type']; controlKind?: Account['controlKind']; active?: boolean }>
  listPeriods: ListInput<{ fiscalYear?: number; state?: Period['state'] }>
  listFacts: ListInput<DateRange & { state?: SourceFact['state']; owner?: Token; type?: Token; id?: Reference }>
  listJournals: ListInput<DateRange & { state?: Journal['state']; kind?: Journal['kind']; periodId?: Uuid; accountId?: Uuid; owner?: Token; type?: Token; id?: Reference }>
  getJournal: InBook<'journalId'>
  listRates: ListInput<DateRange & { currencyFrom?: CurrencyCode; currencyTo?: CurrencyCode; method?: Rate['method']; state?: Rate['state'] }>
  listOpenItems: ListInput<{ direction?: OpenItem['direction']; state?: OpenItem['state']; disputed?: boolean; partyId?: Reference; dueOnOrBefore?: LocalDate; currency?: CurrencyCode }>
  getOpenItem: InBook<'openItemId'>
  listStatements: ListInput<DateRange & { bankAccountId?: Uuid }>
  listReconciliations: ListInput<{ accountId?: Uuid; state?: Reconciliation['state'] }>
  getReconciliation: InBook<'reconciliationId'>
  listValuations: ListInput<{ itemId?: Reference; method?: CostLayer['method']; state?: CostLayer['state']; effectiveOnOrBefore?: LocalDate }>
  listAssets: ListInput<{ kind?: FinancialAsset['kind']; class?: Token; state?: FinancialAsset['state'] }>
  listSchedules: ListInput<{ kind?: Schedule['kind']; state?: Schedule['state']; dueOnOrBefore?: LocalDate }>
  listBudgets: ListInput<{ budgetIds?: readonly Uuid[]; periodId?: Uuid; kind?: Budget['kind']; state?: Budget['state']; dimension?: Token; dimensionValue?: Reference; currency?: CurrencyCode }>
  getCommitment: InBook<'commitmentId'>
  listTax: ListInput<{ recordType?: 'record' | 'return'; regimeRef?: Token; periodId?: Uuid }>
  getReturn: InBook<'returnId'>
  queryFinancialReport: { bookId: Uuid } & AccountingCommandPayloads['prepareReport']
  getReport: InBook<'snapshotId'>
  getAuthority: { bookId: Uuid }
  getTransition: InBook<'transitionId'>
  getImport: InBook<'importId'>
  getExport: InBook<'exportId'>
  listExceptions: ListInput<{ kind?: AccountingException['kind']; state?: AccountingException['state'] }>
  listOperations: ListInput<{ state?: OperationState; action?: OperationName }>
  getOperation: InBook<'operationId'>
  getSettings: { bookId: Uuid; keys?: readonly string[] }
  getSourceStatus: { bookId: Uuid; owner: Token; type: Token; id: Reference; sourceRevision?: Reference }
  getHealth: { bookId?: Uuid }
}
```

Over HTTP, path parameters carry the identifiers and every other member is a query parameter of the same name; array members repeat the parameter.

**Results.**

```ts
interface AccountingQueryResults {
  listEntities: Page<Entity>; getEntity: Entity; listBooks: Page<Book>; getBook: Book
  listPolicies: Page<PolicyRevision>; listAccounts: Page<Account>; listPeriods: Page<Period>; listFacts: Page<SourceFact>
  listJournals: Page<Journal>; getJournal: Journal; listRates: Page<Rate>
  listOpenItems: Page<OpenItem>; getOpenItem: OpenItem; listStatements: Page<Statement>
  listReconciliations: Page<Reconciliation>; getReconciliation: ReconciliationDetail
  listValuations: Page<CostLayer>; listAssets: Page<FinancialAsset>; listSchedules: Page<Schedule>
  listBudgets: Page<Budget>; getCommitment: Commitment; listTax: Page<TaxRecord | TaxReturn>; getReturn: TaxReturn
  queryFinancialReport: ReportSnapshot; getReport: ReportSnapshot
  getAuthority: AuthorityStatus; getTransition: AuthorityTransition; getImport: ImportBatch; getExport: ExportDownload
  listExceptions: Page<AccountingException>; listOperations: Page<Operation>; getOperation: Operation
  getSettings: EffectiveSettings; getSourceStatus: SourceStatus; getHealth: AccountingReadiness
}

interface AccountingCommandResults {
  createEntity: Entity; changeEntity: Entity; createBook: Book; changeBook: Book
  proposePolicy: PolicyRevision; approvePolicy: PolicyRevision; saveAccount: Account
  definePeriods: readonly Period[]; changePeriod: Period; previewClose: ClosePreview
  closePeriod: { period: Period; snapshotId: Uuid | null }
  recordFact: SourceFact; previewRecognition: RecognitionProposal
  saveJournal: Journal; validateJournal: Journal; approveJournal: Journal; postJournal: Journal
  cancelJournal: Journal; correctJournal: Journal; proposeWriteOff: Journal; approveRate: Rate
  allocateSettlement: Allocation; reverseAllocation: Allocation; setDispute: OpenItem; importStatement: Statement
  startReconciliation: Reconciliation; matchReconciliation: Reconciliation
  finishReconciliation: Reconciliation; reopenReconciliation: Reconciliation
  prepareValuation: ValuationProposal; changeFinancialAsset: { asset: FinancialAsset; journalId: Uuid | null }
  saveSchedule: Schedule; runSchedule: Operation; proposeBudget: Budget; approveBudget: Budget
  reserveBudget: Commitment; changeCommitment: Commitment
  prepareReturn: TaxReturn; approveReturn: TaxReturn; submitReturn: Operation; recordFilingEvidence: TaxReturn
  prepareReport: ReportSnapshot; approveReport: ReportSnapshot; issueReport: ReportSnapshot
  previewTransition: AuthorityTransition; executeTransition: Operation; resolveTransition: AuthorityTransition
  stageImport: ImportBatch; validateImport: ImportBatch; commitImport: ImportBatch; requestExport: ExportBatch
  resolveException: AccountingException; controlOperation: Operation
  requestSettingsChange: PolicyRevision; requestDisposition: Disposition
}

interface SourceStatus {
  sourceRef: ExternalRef; latestRevision: Reference | null
  posting: 'not-recorded' | 'held' | 'proposed' | 'posted' | 'corrected'
  journalIds: readonly Uuid[]
  openItems: readonly { openItemId: Uuid; state: OpenItem['state']; outstandingMoney: Money; disputed: boolean }[]
  commitments: readonly { commitmentId: Uuid; state: Commitment['state']; remainingMoney: Money }[]
  reconciliationRequired: boolean
}
interface ReconciliationDetail {
  reconciliation: Reconciliation; statementLines: readonly StatementLine[]
  candidates: readonly { statementLineId: Reference; journalId: Uuid; lineNo: number; amount: Decimal; basis: Token }[]   // suggestions only
}
interface AuthorityStatus {
  authority: Book['authority']
  synchronisation: { checkpoint: Reference | null; confirmedAt: Instant | null; unresolved: number } | null   // null for a native book
}
interface EffectiveSettings {
  policyRevisionId: Uuid | null
  values: Readonly<Record<string, unknown>>
  provenance: Readonly<Record<string, 'default' | 'installation' | 'tenant' | 'book'>>
}
interface ExportDownload {
  batch: ExportBatch
  content: null | { contentType: string; encoding: 'utf-8' | 'base64'; data: string } | { contentType: string; url: string; expiresAt: Instant }
}
```

```ts
interface ClosePreview { previewId: Uuid; periodId: Uuid; ledgerPosition: number; checks: readonly { check: 'trial-balance' | 'open-items' | 'bank' | 'subledgers' | 'stock' | 'assets' | 'accruals' | 'depreciation' | 'tax' | 'currency' | 'authority' | 'procedures' | 'exceptions'; status: 'passed' | 'blocking' | 'permitted-exception' | 'unknown'; amount: Money | null; exceptionIds: readonly Uuid[] }[]; contentDigest: Digest; expiresAt: Instant }
interface RecognitionProposal { lines: readonly Omit<JournalLine, 'reversibleRemaining'>[]; explanation: readonly { messageKey: string; parameters: Readonly<Record<string, string | number>> }[]; requirements: Journal['requirements']; profile: { profileId: Token; version: Token } }
interface ValuationProposal { layers: readonly CostLayer[]; allocation: CostAllocation | null; adjustments: readonly { itemRef: ExternalRef; amount: Money; reason: Token }[]; held: readonly { itemRef: ExternalRef; reason: Token }[]; journalId: Uuid | null }
interface AccountingReadiness { state: 'ready' | 'degraded' | 'blocked'; checkedAt: Instant; dependencies: readonly { name: string; state: 'available' | 'degraded' | 'unavailable' | 'not-configured' }[]; books?: readonly { bookId: Uuid; state: BookReadiness['state'] }[]; backlog: { jobs: number; oldestJobAgeSeconds: number | null; outbox: number; oldestOutboxAgeSeconds: number | null; evidencePending: number; oldestEvidenceAgeSeconds: number | null } }
```

### 4.7 HTTP mapping

- Base `/api/accounting/v1`. JSON request and response bodies (`application/json; charset=utf-8`); staged files may also be sent as `text/csv` or `application/json` bodies to `POST B/imports` with `Idempotency-Key` and `Content-Digest` headers.
- Mutations always use `POST`, including cancel, reverse and retire. Path identifiers and any repeated body identifiers must agree, otherwise `400 ACCOUNTING_INVALID_REFERENCE`.
- Headers: `Idempotency-Key` (equals `idempotencyKey` when both are present), `If-Match: "<revision>"` (equals `expectedRevision`), `X-Correlation-Id` (optional). Responses set `Cache-Control: no-store`, `X-Content-Type-Options: nosniff` and include `X-Correlation-Id`.
- Command responses return `CommandResult<T>`; query responses return `QueryResult<T>`.
- Status codes: `200` read or confirmed command, `201` confirmed creation, `202` durable acceptance (`certainty: 'pending'`), `400` or `422` validation (`422` for well-formed input refused by a financial rule such as `UNBALANCED`), `401` unauthenticated or step-up required, `403` forbidden, `404` concealed or absent resource (`ACCOUNTING_SCOPE_UNAVAILABLE`), `409` conflict, `412` stale `If-Match` (`ACCOUNTING_REVISION_CONFLICT`), `413` request or file too large, `429` rate limited, `503` dependency unavailable, `500` unexpected. Every non-2xx body is `{ ok: false, error: AccountingPublicError }` or a `CommandResult` with `error`.
- State-changing requests must carry an `Origin` equal to the host's own origin; cross-origin requests are refused `403`.
- There is no unauthenticated route, no public read and no worker route over HTTP.

### 4.8 Validation and limits

| Subject | Rule | Code on failure |
|---|---|---|
| Decimal, money, quantity | Pattern in §4.2; ≤ 38 significant digits, ≤ 12 fractional digits and ≤ book or currency scale for functional amounts; positive journal line amounts; positive rates | `ACCOUNTING_INVALID_MONEY` |
| Currency | Known ISO 4217 code, permitted by the book; foreign-currency lines require `transactionMoney` and an approved `rateId` | `ACCOUNTING_INVALID_MONEY`, `ACCOUNTING_RATE_MISSING` |
| Dates | Valid `LocalDate`; effective date resolves to exactly one eligible open period; ambiguous or non-existent local times refused | `ACCOUNTING_INVALID_DATE`, `ACCOUNTING_PERIOD_CLOSED` |
| References | Existing, same tenant and book, correct type; external references carry owner, type and id | `ACCOUNTING_INVALID_REFERENCE` |
| Journal | 2–1000 lines; each line exactly one positive side; functional debits equal credits exactly; no posting to inactive, summary or prohibited accounts; required dimensions present | `ACCOUNTING_UNBALANCED`, `ACCOUNTING_ACCOUNT_INACTIVE`, `ACCOUNTING_INVALID_INPUT` |
| Text | References 1–256 characters, narratives ≤ 4000, no control characters; stored and returned as plain text | `ACCOUNTING_INVALID_INPUT` |
| Request size | JSON body ≤ 1 MiB except staged imports; ≤ batch limit rows; ≤ file limit bytes; one book per command | `ACCOUNTING_LIMIT_EXCEEDED` (413) |
| Pages | `limit` 1–effective page limit; cursor valid for caller, filters and snapshot | `ACCOUNTING_INVALID_INPUT`, `ACCOUNTING_CURSOR_EXPIRED` |
| CSV | Declared template and version, UTF-8, RFC 4180 quoting, typed columns; cells beginning `=`, `+`, `-`, `@`, tab or carriage return are rejected on import unless the column is a typed number, and prefixed with `'` on export | `ACCOUNTING_IMPORT_INVALID` |
| Contract version | Requests to an unsupported major version or event schema | `ACCOUNTING_INCOMPATIBLE_VERSION` |

Excess input is rejected before processing or allocation. Output guarantees: every returned record carries its `revision` and scope; amounts carry currency and scale; lists are deterministic for a given snapshot and sort; restricted fields are omitted or masked, never silently zeroed; unknown values are `null` with an explicit state, never zero.

### 4.9 Errors

Every public failure is an `AccountingPublicError`. `ACCOUNTING_ERROR_CATALOGUE` (from `/contracts`) is an Error Normalisation catalogue, schema `1`, source `accounting`, revision equal to the contract version, with one definition per row below. Message keys are `accounting.error.<code without prefix, lower case>`, for example `accounting.error.period_closed`. `retry` uses the Error Normalisation vocabulary: `no`; `conditional` (only after the caller changes input, state or authority, or establishes the outcome); `unknown` (safety of a resend is not established); `yes` (safe to resend with the same idempotency key, after `retryAfterSeconds` when present).

| Code | Category | HTTP | Retry | Meaning |
|---|---|---|---|---|
| `ACCOUNTING_INVALID_INPUT` | invalid | 400 | conditional | Malformed or unsupported input |
| `ACCOUNTING_INVALID_MONEY` | invalid | 422 | conditional | Amount, currency, scale or rounding invalid |
| `ACCOUNTING_INVALID_DATE` | invalid | 422 | conditional | Date, local time or time zone invalid or ambiguous |
| `ACCOUNTING_INVALID_REFERENCE` | invalid | 422 | conditional | Reference absent, wrong type or outside the book |
| `ACCOUNTING_UNAUTHENTICATED` | unauthenticated | 401 | conditional | No resolved caller |
| `ACCOUNTING_FORBIDDEN` | forbidden | 403 | no | Permission, mandate or separation of duties refused |
| `ACCOUNTING_SCOPE_UNAVAILABLE` | not_found | 404 | no | Resource absent or concealed |
| `ACCOUNTING_ASSURANCE_REQUIRED` | unauthenticated | 401 | conditional | Step-up authentication needed; `requirement` returned |
| `ACCOUNTING_APPROVAL_REQUIRED` | forbidden | 403 | conditional | Independent approval is outstanding |
| `ACCOUNTING_PROCEDURE_REQUIRED` | forbidden | 403 | conditional | Governed procedure outcome outstanding |
| `ACCOUNTING_POLICY_UNQUALIFIED` | unavailable | 503 | conditional | Policy, rule profile or legal qualification missing |
| `ACCOUNTING_LEGAL_RESTRICTION` | forbidden | 403 | no | Legal or privacy restriction prevents the action |
| `ACCOUNTING_HOLD_ACTIVE` | forbidden | 403 | conditional | Legal hold or restriction blocks disposition or change |
| `ACCOUNTING_BOOK_NOT_READY` | conflict | 409 | conditional | Book not active or a required dependency is unqualified |
| `ACCOUNTING_ACCOUNT_INACTIVE` | conflict | 409 | conditional | Account inactive, summary-only or prohibited |
| `ACCOUNTING_PERIOD_CLOSED` | conflict | 409 | conditional | Effective date in a closing, closed or locked period |
| `ACCOUNTING_PERIOD_CONFLICT` | conflict | 409 | conditional | Overlap, gap or illegal period transition |
| `ACCOUNTING_UNBALANCED` | invalid | 422 | conditional | Functional debits and credits differ |
| `ACCOUNTING_RATE_MISSING` | conflict | 409 | conditional | No approved rate for the currency, date and method |
| `ACCOUNTING_SOURCE_CONFLICT` | conflict | 409 | conditional | Same source revision with different content, or a successor gap |
| `ACCOUNTING_SOURCE_UNVERIFIED` | unavailable | 503 | conditional | Source owner or evidence cannot be verified |
| `ACCOUNTING_DUPLICATE_CONFLICT` | conflict | 409 | no | Possible duplicate needing human resolution |
| `ACCOUNTING_ALLOCATION_EXCEEDED` | conflict | 409 | conditional | Allocation exceeds the open or remaining amount |
| `ACCOUNTING_RECONCILIATION_VARIANCE` | conflict | 409 | conditional | Unexplained reconciliation variance |
| `ACCOUNTING_VALUATION_UNQUALIFIED` | conflict | 409 | conditional | Valuation method or evidence not qualified |
| `ACCOUNTING_BUDGET_EXCEEDED` | conflict | 409 | conditional | Available budget insufficient without override |
| `ACCOUNTING_AUTHORITY_CONFLICT` | conflict | 409 | conditional | Write to a non-authoritative ledger or frozen authority |
| `ACCOUNTING_MAPPING_INCOMPATIBLE` | conflict | 409 | conditional | External mapping or capability cannot represent the request |
| `ACCOUNTING_UNSUPPORTED_OPERATION` | invalid | 422 | no | Mode, adapter or framework does not support the request |
| `ACCOUNTING_STALE_PROJECTION` | unavailable | 503 | yes | Projection beyond its freshness limit for the request |
| `ACCOUNTING_IMPORT_INVALID` | invalid | 422 | conditional | File, template or row validation failed |
| `ACCOUNTING_EXPORT_EXPIRED` | not_found | 404 | conditional | Export artefact expired or was withdrawn |
| `ACCOUNTING_RETURN_INVALID` | invalid | 422 | conditional | Return fails regime validation |
| `ACCOUNTING_FILING_REJECTED` | conflict | 409 | conditional | Authority rejected the filing |
| `ACCOUNTING_REVISION_CONFLICT` | conflict | 412 | conditional | `expectedRevision` is stale |
| `ACCOUNTING_IDEMPOTENCY_CONFLICT` | conflict | 409 | no | Idempotency key reused with different content |
| `ACCOUNTING_CURSOR_EXPIRED` | invalid | 400 | conditional | Cursor expired or does not match the query |
| `ACCOUNTING_DEPENDENCY_UNAVAILABLE` | unavailable | 503 | yes | Required dependency unavailable; nothing committed |
| `ACCOUNTING_TIME_UNTRUSTED` | unavailable | 503 | yes | Trusted time unavailable for a time-dependent commitment |
| `ACCOUNTING_EVIDENCE_UNAVAILABLE` | unavailable | 503 | yes | Required evidence custody unavailable |
| `ACCOUNTING_STORAGE_UNAVAILABLE` | unavailable | 503 | yes | File storage unavailable for the requested file operation |
| `ACCOUNTING_OUTCOME_UNKNOWN` | unavailable | 503 | conditional | Commit or external effect uncertain; inspect the operation, then resend with the same key or reconcile |
| `ACCOUNTING_RECONCILIATION_REQUIRED` | conflict | 409 | conditional | External state must be reconciled before continuing |
| `ACCOUNTING_JOB_CANCELLED` | conflict | 409 | no | Job was cancelled |
| `ACCOUNTING_DEADLINE_EXCEEDED` | unavailable | 503 | conditional | Attempt or job deadline exceeded |
| `ACCOUNTING_LIMIT_EXCEEDED` | invalid | 413 | conditional | Size, count or quota exceeded |
| `ACCOUNTING_RATE_LIMITED` | throttled | 429 | yes | Caller or tenant rate limit reached |
| `ACCOUNTING_INCOMPATIBLE_VERSION` | invalid | 400 | no | Unsupported contract, schema or event version |
| `ACCOUNTING_UNEXPECTED` | internal | 500 | unknown | Unclassified failure; correlation id only |

Rules:

- `outcome` is `rejected` for `invalid`, `unauthenticated` and `forbidden` errors, `not_committed` for conflicts and unavailability before commit, `cancelled` for `ACCOUNTING_JOB_CANCELLED`, `uncertain` only for `ACCOUNTING_OUTCOME_UNKNOWN` and `ACCOUNTING_DEADLINE_EXCEEDED`, and `unknown` for `ACCOUNTING_UNEXPECTED`; `committed` never accompanies an error.
- Errors never contain amounts, account names, party data, SQL, stack traces, secrets, provider messages or the existence of a concealed resource. `parameters` hold only tokens, counts, field paths and limits.
- A host that normalises errors through Error Normalisation registers `ACCOUNTING_ERROR_CATALOGUE` and maps by `code`; Accounting does not depend on the host's normaliser to produce its own errors.
- New codes may be added in a minor contract version; consumers must treat an unknown code by its `category`.

### 4.10 Events

Events announce committed facts only. They are written to the Accounting outbox in the same transaction as the change, and published at least once, unordered across records, through `composition.outbox` (§3.5).

```ts
interface AccountingEvent<T extends AccountingEventType = AccountingEventType> {
  readonly eventId: Uuid                          // stable across redelivery; deduplicate on it
  readonly type: T
  readonly schemaVersion: 1
  readonly source: 'accounting'
  readonly outcome: 'committed'
  readonly authorityEpoch: number | null           // null for entity-level events
  readonly tenantId: Uuid
  readonly entityId: Uuid
  readonly bookId: Uuid | null
  readonly resource: ResourceRef
  readonly resourceRevision: number               // monotonic per resource; discard lower or equal revisions
  readonly occurredAt: Instant                    // commit time
  readonly effectiveDate: LocalDate | null
  readonly correlationId: string
  readonly causationId: string | null
  readonly data: AccountingEventData[T]
}

type AccountingEventType =
  | 'accounting.book.activated' | 'accounting.policy.activated'
  | 'accounting.journal.posted' | 'accounting.journal.corrected'
  | 'accounting.open-item.changed' | 'accounting.settlement.allocated'
  | 'accounting.reconciliation.completed' | 'accounting.valuation.changed' | 'accounting.asset.changed'
  | 'accounting.budget.approved' | 'accounting.reservation.changed'
  | 'accounting.period.closed' | 'accounting.period.reopened'
  | 'accounting.report.issued' | 'accounting.return.status-changed'
  | 'accounting.authority.changed' | 'accounting.operation.reconciliation-required'
  | 'accounting.disposition.completed'

interface AccountingEventData {
  'accounting.book.activated': { functionalCurrency: CurrencyCode; framework: Token; authority: Book['authority']['mode'] }
  'accounting.policy.activated': { policyRevisionId: Uuid; effectiveFrom: LocalDate }
  'accounting.journal.posted': { journalId: Uuid; number: string; kind: Journal['kind']; periodId: Uuid; sourceFactIds: readonly Uuid[]; lineCount: number }
  'accounting.journal.corrected': { journalId: Uuid; correctionJournalId: Uuid; method: 'reverse' | 'reclassify' | 'adjust' }
  'accounting.open-item.changed': { openItemId: Uuid; direction: OpenItem['direction']; state: OpenItem['state']; sourceRef: ExternalRef }
  'accounting.settlement.allocated': { allocationId: Uuid; openItemIds: readonly Uuid[]; state: Allocation['state'] }
  'accounting.reconciliation.completed': { reconciliationId: Uuid; accountId: Uuid; statementId: Uuid }
  'accounting.valuation.changed': { costLayerIds: readonly Uuid[]; journalId: Uuid | null }
  'accounting.asset.changed': { financialAssetId: Uuid; state: FinancialAsset['state']; journalId: Uuid | null }
  'accounting.budget.approved': { budgetId: Uuid; kind: Budget['kind']; periodIds: readonly Uuid[] }
  'accounting.reservation.changed': { commitmentId: Uuid; state: Commitment['state']; sourceRef: ExternalRef }
  'accounting.period.closed': { periodId: Uuid; kind: Period['kind']; snapshotId: Uuid | null }
  'accounting.period.reopened': { periodId: Uuid; reason: Token }
  'accounting.report.issued': { snapshotId: Uuid; kind: ReportKind; audienceRef: Reference }
  'accounting.return.status-changed': { returnId: Uuid; state: TaxReturn['state']; regimeRef: Token }
  'accounting.authority.changed': { transitionId: Uuid; from: AuthorityTransition['from']; to: AuthorityTransition['to'] }
  'accounting.operation.reconciliation-required': { operationId: Uuid; kind: Token }
  'accounting.disposition.completed': { dispositionId: Uuid; action: Disposition['action']; recordClass: Token }
}

const ACCOUNTING_EVENT_SCHEMAS: Readonly<Record<AccountingEventType, object>>   // JSON Schema 2020-12, from /contracts
```

Rules:

- Event data contain identifiers, states and counts, never amounts, account names, party data, narratives or tax identifiers. Consumers that need values read them through the API with their own authority.
- Delivery is at least once with no ordering guarantee; consumers deduplicate by `eventId` and order by `resourceRevision`.
- A failed or rolled-back command emits nothing. A command with `certainty: 'pending'` emits only when its effect commits.
- Message Queue is optional: without it, the host may run `composition.outbox.relay(publish)` against any publisher, or leave events unpublished; pending outbox depth is visible in readiness. Accounting function never depends on event delivery.
- Breaking changes to an event's data require a new `schemaVersion`; Accounting publishes both versions for one major contract version.

### 4.11 Source fact intake

Business modules record accounting effects as owner-authored source facts; they never write journals, balances or accounting tables.

```ts
interface AccountingSourceRegistration {
  owner: Token                                    // stable source-owner id, e.g. 'billing'
  serviceId: string                               // service caller id that may submit for this owner
  componentTypes: readonly Token[]
  factKinds: readonly SourceFact['factKind'][]
}
// composition.handleSourceFact(event, input): the caller is resolved from the event and must be a registered service caller
```

- Registrations are effective values of `accounting.source-registrations` (§2.3); a fact from an unregistered owner, component or service caller is refused with `ACCOUNTING_SOURCE_UNVERIFIED`.
- Idempotency is `(tenantId, bookId, ownerRef.owner, ownerRef.id, sourceRevision, component)`. Identical resubmission returns the existing fact with `200`; different content returns `ACCOUNTING_SOURCE_CONFLICT`.
- A revised business record is a new `sourceRevision` naming its `predecessor`; Accounting supersedes the earlier fact and proposes correction of anything already posted. It never mutates the earlier fact.
- Admission validates scope, currency, dates and evidence references but not business semantics owned by the source; recognition is proposed and posted under the active policy, possibly automatically under a `StandingMandate`.
- Source owners poll `getSourceStatus` or consume `accounting.journal.posted` and `accounting.open-item.changed` to learn the accounting outcome.

### 4.12 Audit evidence, logging and diagnostics

Accounting produces audit assertions through its own durable evidence source; the host binds it to Audit with Audit's relay (`createAuditRelay({ audit, source: composition.auditSource })`).

```ts
interface AuditEvidenceSource {                   // composition.auditSource; the source shape Audit's relay consumes
  claim(): Promise<{ claimId: string; event: AccountingAuditContext; assertion: AccountingAuditAssertion } | null>
  checkpoint(claimId: string, receipt: unknown): Promise<void>   // Audit's accepted, retained receipt, stored as received
}
interface AccountingAuditContext {                // trusted server context; the host's resolveProducer reads it
  tenantId: Uuid; subjectId: Token | null; assurance: AccountingCaller['assurance']
  source: 'accounting'; actorKind: 'human' | 'service' | 'delegated' | 'automated'; assuranceRef?: Token
}
interface AccountingAuditAssertion {              // exactly Audit's assertion members: no payload or metadata
  sourceEventId: Uuid; type: AccountingAuditType; version: 1
  targetType: AccountingResourceType; targetId: Uuid
  outcome: 'attempted' | 'denied' | 'authorised' | 'committed' | 'failed' | 'compensated' | 'reversed' | 'cancelled' | 'unconfirmed' | 'pending'
  occurrenceTime: string; observationTime: string  // canonical UTC with milliseconds
  correlation?: string; sourceSequence?: number
}
interface AccountingAuditDefinition {             // one per type; the host adds policyRevision and retentionClass
  source: 'accounting'; type: AccountingAuditType; version: 1
  family: number; minimumTier: 'standard' | 'controlled' | 'critical'
  purpose: Token; sensitivity: Token
  allowedOutcomes: readonly AccountingAuditAssertion['outcome'][]
  allowedActors: readonly AccountingAuditContext['actorKind'][]
}
const ACCOUNTING_AUDIT_TYPES: readonly AccountingAuditDefinition[]
```

Audit accepts no arbitrary detail. Accounting keeps the actor, mandate and approval references, rule version, entity, book, before and after digests and safe reason in its own evidence record keyed by `sourceEventId`, readable through the audited resource with its permissions.

`critical` covers posting, correction, period close, reopen and lock, return submission, authority change and disposition; `controlled` covers other approvals, exports, restricted reads and denials; the rest are `standard`. Family numbers are Audit's.

| Audit type family | Types (`accounting.audit.<resource>.<action>`) | Audit family |
|---|---|---|
| Setup and policy | `entity.create`, `entity.change`, `book.create`, `book.change`, `book.activate`, `book.suspend`, `book.archive`, `policy.propose`, `policy.approve`, `policy.activate`, `rate.approve`, `account.change`, `configuration.change` | 4 administration |
| Recording | `source.admit`, `source.refuse`, `journal.prepare`, `journal.approve`, `journal.post`, `journal.correct`, `journal.cancel`, `settlement.allocate`, `settlement.reverse`, `reconciliation.match`, `reconciliation.approve`, `reconciliation.reopen`, `valuation.change`, `asset.change`, `schedule.change`, `budget.approve`, `budget.reserve`, `budget.commit`, `budget.release`, `budget.expire`, `exception.resolve` | 6 finance |
| Close and reporting | `period.open`, `period.close`, `period.reopen`, `period.lock`, `report.approve`, `report.issue`, `return.approve`, `return.submit`, `return.outcome`, `return.correct` | 6 finance |
| Authority and exchange | `authority.preview`, `authority.approve`, `authority.freeze`, `authority.activate`, `authority.abort`, `import.request`, `import.outcome`, `export.request`, `export.access`, `export.outcome` | 7 data access (exports) or 6 finance |
| Access | `record.read` (restricted fields and bulk reads), `access.deny`, `procedure.fail`, `entitlement.fail` | 2 authorisation, 7 data access |
| Lifecycle and operations | `hold.apply`, `hold.release`, `disposition.complete`, `restore.complete`, `job.intervene` | 8 data lifecycle, 9 privacy, 13 operations |

Rules:

- A commitment that requires audit evidence (posting, approval, close, issue, submission, authority change, export, disposition) is recorded with its evidence intent in the same transaction. If the evidence source cannot record the intent the command fails `ACCOUNTING_EVIDENCE_UNAVAILABLE` and nothing commits.
- Delivery to Audit is asynchronous and at least once; Accounting never treats Audit acceptance as part of its own commit, and readiness reports evidence backlog and age.
- `composition.auditTypes` are the definitions the host declares to Audit; Accounting does not register them itself.
- Log events (`ACCOUNTING_LOG_EVENTS`) are `accounting.log.<suffix>`: info `ready`, `shutdown`, `job-started`, `job-completed`, `import-rejected`; warning `source-gap`, `revision-conflict`, `provider-degraded`, `retry-scheduled`, `capacity-warning`, `reconciliation-pending`; error `posting-failed`, `provider-outcome-unknown`, `evidence-delivery-failed`, `outbox-failed`, `integrity-check-failed`, `restore-failed`, `unexpected`. `integrity-check-failed` is `critical` when corruption or loss of isolation requires suspension.
- Log entries and diagnostics (`DiagnosticPort`, `SignalPort`) carry identifiers, states, durations, counts and error codes only, never amounts, party data, narratives, tokens, files or SQL. Absence of logging or observability never changes behaviour.

### 4.13 Report source and discovery

- `composition.reportSource` (§4.16) supplies authorised, qualified snapshots and measures to a host-composed reporting capability, authorised as `report.read`. Snapshots are self-describing (basis, policy revision, rate set, ledger position, digest). Measures carry their currency, dimensions and ledger position, so consumers never recompute a ledger.
- `composition.discoverySource` returns, for host search and navigation, authorised summaries `{ resource: ResourceRef; title: Reference; state: string; route: string; updatedAt: Instant }` for books, journals, open items, reconciliations, reports and returns. It never returns amounts or party data; Search remains optional and Accounting search works without it.

### 4.14 Consistency, concurrency, idempotency, jobs and retry

**Consistency.** The ledger store is authoritative. A command that reports `certainty: 'confirmed'` has committed its ledger change, outbox entry and evidence intent atomically. Ledger, open-item and balance reads within the same book are read-your-writes after a confirmed command. Derived projections (reports in preview, dashboard summaries, budgets available, discovery) may lag by at most the effective `projection-max-age-minutes`; every query returns `Freshness`. Commands whose rules depend on a projection read authoritative state or fail `ACCOUNTING_STALE_PROJECTION`.

**Concurrency.** Mutations of an existing record require `expectedRevision`; mismatches fail `ACCOUNTING_REVISION_CONFLICT` without effect. Accounting serialises per book: journal numbering, period transitions, close, authority transition and allocation against an open item. Posting into a period that is closing waits for or fails against the close (`ACCOUNTING_PERIOD_CLOSED`); close never completes over a concurrent posting.

**Idempotency.** Every command carries `idempotencyKey`. The key is scoped to `(tenantId, caller subject or service, operation)` and retained for at least 30 days. Same key and same content returns the original result (including a pending operation); same key and different content fails `ACCOUNTING_IDEMPOTENCY_CONFLICT`. Source facts are also idempotent by source revision (§4.11), external submissions by provider idempotency key, events by `eventId`, and audit assertions by `sourceEventId`.

**Jobs.** Long or external work (statement and file import, large valuation, report preparation, schedule runs, close checks over large books, export, external submission and synchronisation, authority migration, disposition) returns `202` with an `Operation`. Jobs persist their progress, run through `composition.tasks` with at most `worker-concurrency` concurrent jobs per book, and resume after restart from the last checkpoint. Attempt deadline and job deadline come from Settings; exceeding the job deadline moves the job to `failed` with `ACCOUNTING_DEADLINE_EXCEEDED` or to `reconciliation-required` if an external effect is uncertain.

**Retry.** Accounting retries its own transient failures up to `retry-attempts` with exponential back-off from 30 seconds, capped at 15 minutes, with jitter. It never retries an external submission whose outcome is uncertain; it reads back or synchronises first and, if still uncertain, records `ACCOUNTING_RECONCILIATION_REQUIRED` and emits `accounting.operation.reconciliation-required`. Callers resend automatically only codes whose `retry` is `yes`, with the same idempotency key; after `ACCOUNTING_OUTCOME_UNKNOWN` they call `getOperation` first.

**Cancellation.** `controlOperation({ action: 'cancel' })` stops a job before its commit point and records `cancelled`; work already committed is not undone, and the result says what committed. A cancelled job cannot be resumed; a new command with a new key is required.

**Expiry.** Budget reservations expire at `expiresAt` (default from book settings) through `accounting.reservations`; expiry releases the amount and emits `accounting.reservation.changed`. Close previews expire after 30 minutes. Export artefacts expire after their retention period and then return `ACCOUNTING_EXPORT_EXPIRED`.

### 4.15 Degraded operation and dependency unavailability

| Dependency unavailable | Behaviour |
|---|---|
| Database | All operations fail `ACCOUNTING_DEPENDENCY_UNAVAILABLE`; readiness `blocked`; no fallback store. |
| Caller resolution or access decision | Fail closed: `ACCOUNTING_UNAUTHENTICATED` or `ACCOUNTING_DEPENDENCY_UNAVAILABLE`; no cached permit is reused for high or critical actions. |
| Trusted time | Time-dependent commitments (post, approve, close, issue, submit, reserve, authority change, disposition) fail `ACCOUNTING_TIME_UNTRUSTED`; reads continue with `quality` reported. |
| Configuration | Last validated snapshot is used for at most `projection-max-age-minutes`, then high-risk commands fail `ACCOUNTING_DEPENDENCY_UNAVAILABLE`. |
| Legal qualification or privacy constraint | Affected commands fail `ACCOUNTING_POLICY_UNQUALIFIED` or `ACCOUNTING_LEGAL_RESTRICTION`; disclosure is withheld; unaffected reads continue. |
| Evidence custody | Commitments that require evidence fail `ACCOUNTING_EVIDENCE_UNAVAILABLE`; delivery backlog to Audit grows and is visible. |
| Storage | File import, export download and attachment operations fail `ACCOUNTING_STORAGE_UNAVAILABLE`; ledger operations continue. |
| Message Queue | Events remain in the outbox; no functional effect. |
| Workflow or Scheduler | Procedure-gated actions fail `ACCOUNTING_PROCEDURE_REQUIRED`; Accounting's own tasks continue through `composition.tasks`. |
| External accounting or tax integration | Submissions remain `pending` or move to `reconciliation-required`; in external-authority modes, writes fail `ACCOUNTING_DEPENDENCY_UNAVAILABLE`; local reads are labelled with their synchronisation age. |
| Policy, Subscription, Party, Search, Caching, Notifications, Logging, Observability, Theme Manager, UI | Optional; absence removes only the described enhancement. Missing policy or entitlement outcome fails closed only for actions the active policy declares as requiring it. |

Readiness (`getHealth`, `composition.readiness()`) reports `ready`, `degraded` (optional dependency or backlog over threshold) or `blocked` (required dependency unavailable), without financial data.

### 4.16 Remaining public types

```ts
type AccountingCommandName = keyof AccountingCommandPayloads
type OperationName = AccountingCommandName | AccountingQueryName
type AccountingQueryName =
  | 'listEntities' | 'getEntity' | 'listBooks' | 'getBook' | 'listPolicies' | 'listAccounts' | 'listPeriods' | 'listFacts'
  | 'listJournals' | 'getJournal' | 'listRates' | 'listOpenItems' | 'getOpenItem' | 'listStatements' | 'listReconciliations'
  | 'getReconciliation' | 'listValuations' | 'listAssets' | 'listSchedules' | 'listBudgets' | 'getCommitment' | 'listTax'
  | 'getReturn' | 'queryFinancialReport' | 'getReport' | 'getAuthority' | 'getTransition' | 'getImport' | 'getExport'
  | 'listExceptions' | 'listOperations' | 'getOperation' | 'getSettings' | 'getSourceStatus' | 'getHealth'

type AccountingService =
  { [K in AccountingCommandName]: (event: unknown, input: CommandEnvelope<AccountingCommandPayloads[K]>) => Promise<CommandResult<AccountingCommandResults[K]>> } &
  { [K in AccountingQueryName]: (event: unknown, input: AccountingQueryInputs[K]) => Promise<QueryResult<AccountingQueryResults[K]>> }
// AccountingCommandResults, AccountingQueryInputs and AccountingQueryResults are defined in §4.6.

interface HttpResponseLike { status: number; headers: Readonly<Record<string, string>>; body: string | Uint8Array | null }

interface AccountingOutbox {
  claim(limit?: number): Promise<readonly { claimId: string; event: AccountingEvent }[]>     // limit 1–500, default 100
  checkpoint(claimId: string, result: { status: 'published' | 'failed'; retryAfterSeconds?: number }): Promise<void>
  relay(publish: (event: AccountingEvent) => Promise<void>, options?: { limit?: number }): Promise<{ published: number; failed: number }>
}

interface AccountingReportSource {
  list(event: unknown, input: { bookId: Uuid; kind?: ReportKind; from?: LocalDate; to?: LocalDate } & ListInput<never>): Promise<QueryResult<Page<ReportSnapshot>>>
  get(event: unknown, input: { bookId: Uuid; snapshotId: Uuid }): Promise<QueryResult<{ snapshot: ReportSnapshot; lines: Page<ReportLine> }>>
  measures(event: unknown, input: { bookId: Uuid; measures: readonly ReportMeasure[]; range?: { from: LocalDate; to: LocalDate }; asOf?: LocalDate; groupBy?: readonly ('period' | 'account' | 'category' | 'cost-centre' | 'project' | 'party')[] }): Promise<QueryResult<{ ledgerPosition: number; values: readonly MeasureValue[] }>>
}
type ReportMeasure = 'revenue' | 'cost' | 'profit' | 'assets' | 'liabilities' | 'equity' | 'cash' | 'receivables-outstanding' | 'payables-outstanding' | 'receivables-aged' | 'payables-aged' | 'budget' | 'valuation'
interface MeasureValue { measure: ReportMeasure; dimensions: Readonly<Record<string, string>>; money: Money | null; state: 'value' | 'zero' | 'not-applicable' | 'unknown' }
interface AccountingLogEntry {
  event: `accounting.log.${string}`; severity: 'info' | 'warning' | 'error' | 'critical'; at: Instant | null
  correlationId: Token; operation?: OperationName; code?: AccountingErrorCode; attempt?: number; durationMs?: number; scopeRef?: Uuid
}
interface AccountingDiscoverySource {
  discover(event: unknown, input: { text?: string; types?: readonly AccountingResourceType[] } & ListInput<never>): Promise<QueryResult<Page<{ resource: ResourceRef; title: Reference; state: string; route: string; updatedAt: Instant }>>>
}

type AccountingErrorCode = (typeof ACCOUNTING_ERROR_CATALOGUE)['definitions'][number]['code']   // the 49 codes of §4.9
interface AccountingErrorCatalogue {
  schemaVersion: 1; source: 'accounting'; revision: string
  definitions: readonly { inputCode: AccountingErrorCode; code: AccountingErrorCode; category: AccountingPublicError['category']; messageKey: string; retry: AccountingPublicError['retry'] }[]
}

interface AccountingSettingDeclaration {
  key: `accounting.${string}`; owner: 'accounting'; version: 1; scopes: readonly ('platform' | 'tenant')[]
  visibility: 'server'; sensitivity: 'organisational'; risk: 'low' | 'medium' | 'high'
  schema: unknown                    // Zod schema of the version Configuration's contract requires
  default: unknown; inherits: 'none'
  validate(input: { value: unknown }): Promise<boolean>
}

type AccountingAuditType = `accounting.audit.${string}.${string}`   // the closed list in §4.12
type AccountingPermissionName = (typeof ACCOUNTING_PERMISSIONS)[number]['name']   // §5.1

interface AuthorisationPermissionDefinition {   // the Authorisation contract's permission definition shape
  name: string; description: string; risk: 'low' | 'medium' | 'high' | 'critical'; effect: 'view' | 'change'
}
```

Every type in this document is exported from `@nuxt-layers/accounting/contracts`, which has no runtime dependency beyond the JSON Schemas and catalogues it exports. `ACCOUNTING_SETTING_DECLARATIONS` is a value of `/server` because it carries schemas.

### 4.17 Capacity, performance and recovery

On declared reference infrastructure, with 100 concurrent authorised sessions across 10 books, 1 million journal lines in a reference book, 100,000 open items, 10,000 statement lines, 10,000 assets and 1,000 active reservations:

| Subject | Target |
|---|---|
| Native paged reads | p95 ≤ 500 ms |
| Validated native journal post, ≤ 100 lines | p95 ≤ 2 s; 20 posts per second sustained across books, including local authority and evidence gates |
| Million-line trial balance; 10,000-line statement validation | ≤ 60 s each |
| Full JSON export of the reference dataset | ≤ 5 minutes |
| Progress or status of long work | available within 2 s |
| Recovery | no confirmed native effect lost on restart; service restored ≤ 4 hours; backup recovery point ≤ 15 minutes, verified by the host's restore |

A warning is raised at 80 per cent of a configured quota. Overload is bounded by queues and `ACCOUNTING_RATE_LIMITED`; no lock is held across remote work. A restored installation is isolated and reconciled, including with other owners, before promotion. Cached values are derived authorised summaries keyed by installation, tenant, book, caller scope, revision, filters and authority epoch, live at most 5 minutes, and never decide posting, capacity, approval or balances.

## 5. Permissions

### 5.1 Permission catalogue

`ACCOUNTING_PERMISSIONS` (from `/contracts`, also returned as `composition.permissions`) follows the Authorisation naming rule `<resource>:<action>`. The host registers it with its access-decision provider; Accounting calls `decide(caller, permission, resource)` for every operation, server-side, before any effect or disclosure.

| Design right | Permission | Risk | Effect | Grants |
|---|---|---|---|---|
| `read` | `accounting.books:view` | low | view | Entities, books, policies, accounts, periods, facts, journals, rates, schedules, settings, authority, exceptions |
| `administer` | `accounting.books:administer` | high | change | Create and change entities, books and accounts |
| `policy.manage` | `accounting.policy:manage` | high | change | Propose policy revisions, approve rates, request settings changes |
| `source.submit` | `accounting.source:submit` | medium | change | Record source facts (registered service callers or qualified accountants); service callers read the status of their own sources |
| `journal.prepare` | `accounting.journal:prepare` | medium | change | Save, validate, cancel and correct draft journals; propose write-offs; preview recognition |
| `journal.post` | `accounting.journal:post` | high | change | Post validated and approved journals |
| `approve` | `accounting.approval:decide` | high | change | Approve or reject policies, journals, budgets, returns and reports |
| `subledger.read` | `accounting.subledger:view` | medium | view | Receivables and payables open items |
| `bank.read` | `accounting.bank:view` | medium | view | Statements and reconciliations |
| `valuation.read` | `accounting.valuation:view` | medium | view | Cost layers and financial assets |
| `budget.read` | `accounting.budget:view` | medium | view | Budgets and commitments |
| `tax.read` | `accounting.tax:view` | medium | view | Tax records and returns |
| `report.read` | `accounting.report:view` | medium | view | Financial reports and snapshots |
| `reconcile.manage` | `accounting.reconciliation:manage` | medium | change | Allocate, dispute, import statements, match |
| `reconcile.approve` | `accounting.reconciliation:approve` | high | change | Finish and reopen reconciliations; resolve exceptions |
| `valuation.manage` | `accounting.valuation:manage` | high | change | Prepare valuations and change financial assets |
| `schedule.manage` | `accounting.schedule:manage` | medium | change | Save and run schedules |
| `budget.manage` | `accounting.budget:manage` | medium | change | Propose budgets and allocations |
| `budget.reserve` | `accounting.budget:reserve` | medium | change | Reserve, commit, consume and release budget |
| `period.manage` | `accounting.period:manage` | high | change | Define, open and prepare periods; preview close |
| `period.close` | `accounting.period:close` | critical | change | Close, reopen and lock periods |
| `tax.manage` | `accounting.tax:manage` | high | change | Prepare returns |
| `tax.submit` | `accounting.tax:submit` | critical | change | Submit returns and record filing evidence |
| `report.issue` | `accounting.report:issue` | high | change | Issue approved reports |
| `authority.manage` | `accounting.authority:manage` | high | change | Preview authority transitions |
| `authority.change` | `accounting.authority:change` | critical | change | Execute and resolve authority transitions |
| `exchange.import` | `accounting.exchange:import` | high | change | Stage, validate and commit imports |
| `exchange.export` | `accounting.exchange:export` | high | change | Request and download exports |
| `operation.read` | `accounting.operation:view` | low | view | Own operations; all book operations with `accounting.operation:manage` |
| `operation.manage` | `accounting.operation:manage` | medium | change | Cancel, resume and reconcile operations |
| `operations.health` | `accounting.health:view` | low | view | Readiness without financial data |
| `privacy.manage` | `accounting.data:manage` | critical | change | Request disposition, restriction and restoration |

Wildcard grants never cover high or critical permissions (Authorisation rule). Accounting defines no roles; hosts compose roles such as bookkeeper, approver, controller and auditor from these permissions.

### 5.2 Resources and decisions

- `AccountingAccessResource.type` equals the permission's resource part (for example `accounting.journal`); `id` is the book (or entity for entity operations, or the installation identifier for `accounting.health:view`); `owningGroupId` is the entity's controller group; `attributes` carry only `entityId`, `bookId`, `periodState`, `amountBand` (`within-limit` or `above-limit` against `approvalLimits`) and `sensitivity`.
- Decisions are per request; Accounting caches no permit beyond the request.
- A `forbidden` decision for a resource the caller cannot see returns `ACCOUNTING_SCOPE_UNAVAILABLE` (concealment). Denials of high and critical actions are recorded as `accounting.audit.access.deny`.

### 5.3 Step-up and separation of duties

- The provider's `requirement` is honoured. Independently, Accounting requires `aal2` with phishing-resistant authentication no older than 600 seconds for: policy approval and activation; opening balances; manual or control-account posting; corrections and write-offs; approvals above `approvalLimits`; period close, reopen and lock; return submission; authority execution and resolution; bulk exports of restricted fields; and disposition. A shortfall returns `ACCOUNTING_ASSURANCE_REQUIRED` with `requirement`.
- The approver of a journal, policy, budget amendment or override, reconciliation finish, report or return must differ from its preparer, and a poster of a manual journal must differ from its preparer unless a `StandingMandate` covers the effect. Violations return `ACCOUNTING_FORBIDDEN` with `parameters.reason = 'separation-of-duties'`.
- Service callers may only perform `source.submit` (including `getSourceStatus` for their own owner), `operation.read`, `operations.health` and actions covered by a `StandingMandate`; they never approve, close, issue, submit or change authority.
- Delegated callers act only within `delegation` scope and expiry; delegation never satisfies separation of duties for its delegator.

### 5.4 Tenancy and isolation

- `tenantId` comes only from `resolveCaller`. Every record, query, event, audit assertion, job, file and cache key carries it; every database read and write is constrained by tenant and enforced by row-level security for the runtime identity.
- Entity and book are nested scopes within a tenant; one command affects exactly one book (consolidation reads approved snapshots of other books in the same tenant only).
- The installation operator's own books are an ordinary tenant's entities; operator staff gain no access to tenant books through installation administration.
- Cursors, idempotency keys, export links and cache entries are bound to tenant and caller and cannot be replayed across them.

### 5.5 Data protection

- Financial records are `organisational`; party identifiers, bank details, employee-linked liabilities and tax identifiers are `restricted`. Restricted fields are returned only with the relevant view permission and a `PrivacyConstraintPort.disclosure` permit, otherwise masked; masking is stated in the query result's `Freshness.coverage` (`partial`) and the masked field is `null`, never a fabricated value.
- Disposition follows retention and hold qualification: legal holds block erasure (`ACCOUNTING_HOLD_ACTIVE`); where retention requires keeping the ledger, personal data in narratives and references are pseudonymised, never the amounts.
- Exports carry a manifest with digest, scope, fields and expiry; download is authorised per request and audited.
- Secrets never pass through Accounting: external connections are referenced by `connectionRef` and used only through the Integrations-backed port.

## 6. Screens

### 6.1 Presentation requirements

Presentation is optional and enabled by default (`presentation: true`). When enabled, the host must extend `@nuxt-layers/ui` and provide Theme Manager's styles; Accounting components use only UI components (`UiWorkspace`, `UiNavigation`, `UiTable`, `UiButton` and the form, dialog and status components of the UI contract) and Theme Manager tokens, never their own colours, fonts or global styles. Screens call the typed client (§4.1) and hold no authority, totals or rules of their own; they display server results, freshness and certainty exactly as returned.

### 6.2 Default pages

Routes are relative to `pages.prefix` (default `/accounting`) and individually overridable through `pages.paths.<screen>`. A page is shown only when the caller holds its view permission; otherwise the route returns the host's not-found page.

| Screen key | Route | Component | View permission |
|---|---|---|---|
| `dashboard` | `/` | `AccountingDashboard` | `accounting.books:view` |
| `books` | `/settings/books` | `AccountingBooksSetup` | `accounting.books:view` |
| `chart` | `/settings/accounts`, `/settings/policies` | `AccountingChartPolicies` | `accounting.books:view` |
| `journals` | `/journals`, `/journals/:journalId` | `AccountingJournals` | `accounting.books:view` |
| `receivables`, `payables` | `/receivables`, `/payables` | `AccountingOpenItems` (`direction`) | `accounting.subledger:view` |
| `bank` | `/bank`, `/bank/:reconciliationId/reconcile` | `AccountingBank` | `accounting.bank:view` |
| `valuation` | `/valuation` | `AccountingValuation` | `accounting.valuation:view` |
| `assets` | `/assets` | `AccountingFinancialAssets` | `accounting.valuation:view` |
| `schedules` | `/schedules` | `AccountingSchedules` | `accounting.books:view` |
| `budgets` | `/budgets` | `AccountingBudgets` | `accounting.budget:view` |
| `periods` | `/periods` | `AccountingPeriodClose` | `accounting.books:view` |
| `reports` | `/reports` | `AccountingReports` | `accounting.report:view` |
| `tax` | `/tax` | `AccountingTax` | `accounting.tax:view` |
| `authority` | `/settings/authority` | `AccountingAuthority` | `accounting.books:view` |
| `exchange` | `/exchange` | `AccountingExchange` | `accounting.exchange:import` or `accounting.exchange:export` |
| `operations` | `/operations` | `AccountingOperations` | `accounting.operation:view` |
| `data` | `/settings/data` | `AccountingDataGovernance` | `accounting.data:manage` |

All pages render inside `AccountingWorkspace`, which provides book and entity selection, navigation filtered by permission, and the help entry point. Selected scope is carried in the route query (`?entity=&book=`), never in client storage.

### 6.3 Components

Every component listed in §6.2, plus `AccountingWorkspace`, is auto-registered with the `Accounting` prefix and accepts:

```ts
interface AccountingComponentProps {
  scope?: { entityId?: Uuid; bookId?: Uuid }
  apiBase?: string                                  // default: the configured http.base
  messages?: Partial<Record<AccountingMessageKey, string>>
  resourceId?: Uuid                                 // open one record: journal, open item, reconciliation and so on
}
interface AccountingComponentEmits {
  navigate: [route: string]
  select: [resource: ResourceRef]
  outcome: [result: { action: OperationName; certainty: Certainty; operationId: Uuid; error: AccountingPublicError | null }]
}
```

Embeddable components for other artefacts' screens, read-only, with the same props and emits:

| Component | Extra props | Shows | Permission |
|---|---|---|---|
| `AccountingFinancialSummary` | `{ bookId: Uuid; asOf?: LocalDate }` | Key balances and freshness | `accounting.report:view` |
| `AccountingOpenItemStatus` | `{ bookId: Uuid; sourceRef: ExternalRef }` | Open, settled or disputed state of a source document | `accounting.subledger:view` |
| `AccountingCommitmentStatus` | `{ bookId: Uuid; sourceRef: ExternalRef }` | Reservation and commitment state | `accounting.budget:view` |

An embeddable without permission renders nothing and emits nothing.

Instances share no mutable presentation state. Unmounting cancels outstanding reads and releases local resources; it never cancels committed work. Component inputs select scope and grant no authority.

### 6.4 Behaviour obligations of screens

- Commands show the action, scope, effective date and consequences before submission, and require explicit confirmation for posting, approval, close, issue, submission, authority change, export and disposition.
- Every command result shows its `certainty`. `pending` shows progress and links to the operation; `unknown` shows the reconciliation instruction and never a success message.
- Amounts are formatted from exact decimals with currency, scale and sign conventions of the locale; never re-computed in the browser.
- Stale projections are labelled with their `confirmedAt`; masked fields are labelled as restricted.
- Long lists are paginated with server cursors; tables support keyboard navigation and announce sort and filter changes.
- Enter confirms a local value and never posts or approves. Recoverable errors keep draft input; discarding an edited draft warns. A local total is labelled as an estimate until the server confirms it.
- Bulk actions show the selection, totals by currency and per-item results, never select unseen pages, and never combine separately required approvals.
- Every state is distinct: loading, confirmed empty, restricted, unavailable or stale, validation or conflict, pending or unknown, and confirmed. Missing data is never shown as zero or success.
- Screens reflow at 320 CSS pixels and by container width without losing an essential action, offer 44 by 44 CSS pixel touch targets and need no hover.
- Charts draw only report-source results, have a table alternative, state measure, period, currency and freshness, and never draw missing values as zero or add incompatible currencies.
- If the required theme or UI composition is missing, presentation fails to activate; the headless surface is unaffected.

### 6.5 Accessibility and localisation

- Screens must meet WCAG 2.2 level AA: semantic structure, visible focus, keyboard operation for every action, no information conveyed by colour alone, accessible names for every control, error messages associated with their fields, and status changes announced through a polite live region.
- All visible text comes from the message catalogue `ACCOUNTING_MESSAGES` (default locale `en-GB`, owned under `i18n/`), keyed by `AccountingMessageKey` (`keyof typeof ACCOUNTING_MESSAGES`). Key families: `accounting.screen.<context>.(title|description|empty|loading|unavailable)`, `accounting.field.<model-field>.(label|hint|validation)`, `accounting.action.<operation>.(label|confirm|success|pending|failure)`, `accounting.state.<state>`, `accounting.error.<suffix>`, `accounting.report.<kind>`, `accounting.permission.<suffix>` and `accounting.help.<context>`. Parameters are named and limited to amount and currency, count, date and time, safe field or action, limit, operation reference and permitted period. Keys are part of this contract; new keys may be added in a minor version, existing keys are not repurposed.
- Hosts override wording through `messages` (§2.2) or component props; overrides never change meaning or remove required warnings.
- Dates, numbers and currencies are formatted with the user's locale; financial dates are always shown in the book's time zone, labelled.

### 6.6 Help

`ACCOUNTING_HELP_CONTEXTS` lists stable help context identifiers: `accounting.home`, `accounting.setup`, `accounting.policy`, `accounting.journal`, `accounting.open-items`, `accounting.bank`, `accounting.valuation`, `accounting.assets`, `accounting.schedules`, `accounting.budgets`, `accounting.close`, `accounting.reports`, `accounting.tax`, `accounting.authority`, `accounting.exchange`, `accounting.operations`, `accounting.data`, `accounting.errors`, `accounting.integration`, `accounting.recovery`. Each screen exposes its context; native topics are owned under `help/<locale>/<topic>.md`, published as `ACCOUNTING_HELP_TOPICS` (`{ context, locale, audience, title, markdown }`) from `@nuxt-layers/accounting/help`, and may be supplemented by the host. Audience is user, finance administrator, operator or developer, filtered by permission. Unavailable help never disables a financial function. Help explains procedures; it never states legal or tax advice as qualified.

## 7. Headless surface

With `presentation: false` (or `pages.enabled: false` for components without pages), the following remain complete and unchanged:

- the typed service (`composition.service`) and HTTP API (§4.6, §4.7);
- the typed client (`createAccountingClient`, `useAccounting`);
- source fact intake, occurrence handling, outbox, audit source, report source and discovery source (§4.10–§4.13);
- tasks, readiness, permissions, error catalogue, audit types, setting declarations, JSON Schemas, message catalogue, help topics and contexts.

No page, component, route, stylesheet or UI dependency is registered; `@nuxt-layers/ui` and Theme Manager are not required. Every function available through a screen is available through the headless surface with identical rules; no rule exists only in a screen.

## 8. You will hit this

| Situation | What happens | What to do |
|---|---|---|
| Composition throws `MISSING_PROVIDER` | A required provider in §3.1 is absent | Supply it; there is no Accounting default |
| Composition throws `RUNTIME_ROLE_MISMATCH` | The pool connects as a role other than `runtimeRole`, or as the migration owner | Use the runtime identity; run migrations separately with `migrateAccounting` |
| `ACCOUNTING_BOOK_NOT_READY` on every command | Book still in `setup` or a required qualification is missing | Read `getBook().readiness` and complete the listed items |
| `ACCOUNTING_PERIOD_CLOSED` when posting | Effective date falls in a closing, closed or locked period | Post into an open period or request a governed reopen |
| `ACCOUNTING_RATE_MISSING` | Foreign-currency line without an approved rate | Approve a rate with `approveRate` and pass `rateId` |
| `ACCOUNTING_ASSURANCE_REQUIRED` | High-risk action with insufficient authentication | Step up per `requirement` and resend with the same idempotency key |
| `ACCOUNTING_FORBIDDEN` with `separation-of-duties` | Approver or poster is the preparer | Have another authorised person act |
| `ACCOUNTING_IDEMPOTENCY_CONFLICT` | Key reused with different content | Generate a new key for a new intent; reuse keys only for resends |
| `certainty: 'unknown'` | Commit or external effect uncertain | Call `getOperation`; follow `reconciliation.instruction`; never resend with a new key |
| `ACCOUNTING_SOURCE_UNVERIFIED` from a module | Service caller or owner not in `accounting.source-registrations` | Register the source owner and service id through Configuration |
| `ACCOUNTING_TIME_UNTRUSTED` | Time port reports `degraded` or `unknown` quality | Restore UTC assurance; reads continue meanwhile |
| Events never arrive | Outbox not relayed | Run `composition.outbox.relay` or bind Message Queue |
| Audit backlog grows | Audit relay not running over `auditSource` | Run Audit's relay; evidence-requiring commands continue only while intents can be recorded |
| Pages missing | `presentation` or `pages.enabled` is `false`, or UI layer not extended | Enable and extend `@nuxt-layers/ui` with Theme Manager styles |
| Totals differ from an external product | Book is external-authority or synchronisation is behind | Check `getAuthority` and freshness; resolve synchronisation exceptions |
| CSV cell rejected | Value starts with a formula character | Quote the value as a typed number column or remove the prefix |

## 9. Compatibility, versioning and deprecation

- The public contract version follows Semantic Versioning, independently of the package version. `1.0.0-target` becomes `1.0.0` when the first implementation is accepted against this document.
- **Major** (breaking): removing or renaming an operation, field, permission, event type, error code, message key, setting, route, component or entry point; narrowing an accepted input; widening an output in a way consumers cannot ignore; changing a default that alters financial outcome; changing semantics of a state or certainty.
- **Minor** (additive): new optional input fields, new operations, permissions, events, error codes, message keys, settings with backward-compatible defaults, new optional providers, new record fields that consumers may ignore.
- **Patch**: clarifications and corrections that do not change any interface or behaviour.
- The HTTP base carries the major version (`/v1`). For one major transition, both versions are served for at least 12 months. Event `schemaVersion` changes follow §4.10.
- Deprecations are announced in CHANGELOG.md, marked in `/contracts` with `@deprecated`, and kept for at least one minor version and 6 months before removal in the next major.
- Stored records, policy revisions, report snapshots and exports remain readable by every later version; migrations never rewrite posted history.
- Consumers must ignore unknown record fields, treat unknown error codes by category, unknown event types by skipping them, and unknown states as non-final.
- Compatibility with providers is declared in [capability.json](capability.json) (`requires[].contractVersion`).

## 10. Contract-conformant substitutes

`@nuxt-layers/accounting/testing` will export `createAccountingTestDouble(options)`. It and any other mock, stub, fake or simulator claiming to substitute Accounting must:

1. implement every operation in §4.6 with the same names, input types, result shapes, error codes, categories, retry and outcome values and HTTP status codes;
2. enforce the validation of §4.8, balancing, period, revision and idempotency rules, permission checks through a supplied `decide`, and tenant isolation;
3. represent every certainty (`confirmed`, `pending`, `not-committed`, `unknown`) and allow tests to force each, together with each code in §4.9;
4. emit events and audit assertions in the shapes of §4.10 and §4.12 with stable identifiers and allow duplicate delivery to be simulated;
5. use a controllable clock and deterministic identifiers;
6. never fabricate financial outcomes that the real artefact would refuse, and never present simulated filings, bank data or external-authority results as real;
7. refuse to start when `NODE_ENV` is `production` or `testOnly: true` is not passed, and never persist outside process memory;
8. declare the contract version it implements and fail on an incompatible major version.

Substitutes for Accounting's providers used in Accounting's own tests must likewise conform to those providers' published contracts; where a provider has no published contract (§12), a substitute may implement only the port shape fixed in §3 and must be labelled provisional.

## 11. Conformance and acceptance

Before implementation, the owner prepares a test specification from the governing design and this contract under the engineering standard. An implementation conforms only when all of the following are evidenced; none is satisfied by this document alone.

| Area | Evidence required |
|---|---|
| Interface | Exported types and JSON Schemas match §3–§4; every operation in §4.6 is callable through service, HTTP and client with identical results |
| Ledger invariants | Balanced posting, immutability of posted journals, correction by reversal, period locking, exact decimal arithmetic and deterministic rounding, verified by property-based tests |
| Errors and HTTP | Each code in §4.9 is produced by at least one test, with category, status, retry and outcome |
| Permissions and tenancy | Every operation is denied without its permission; cross-tenant and cross-book access is impossible under row-level security; separation of duties and step-up are enforced |
| Concurrency and idempotency | Concurrent posting, close and allocation tests; idempotent resend and conflict tests; recovery after crash at each commit point |
| Events and evidence | Outbox atomicity; at-least-once delivery with deduplication; evidence intent recorded with each commitment |
| Degraded operation | Each row of §4.15 exercised |
| Headless and presentation | Headless suite passes with `presentation: false`; screens pass automated accessibility checks and keyboard walkthroughs at WCAG 2.2 AA |
| Performance | §4.17 targets met on the reference infrastructure |
| Composition | A fresh host composes headless and with screens from this document alone within 50 non-blank lines |
| Ergonomics | Representative users complete the design's journeys, and the owner approves the visual review set |
| Substitutes | `createAccountingTestDouble` passes the same contract test suite as the implementation |
| Infrastructure | `infrastructure-requirements.json` gates (`DB-01`, `UTC-01`) pass for the target installation |

Until that evidence exists, this artefact is **not implemented, not operational and not verified**.

## 12. Provider contracts and outstanding reconciliation

Accounting fixes its side of every interface above. The table records, for each provider, the binding and whether the provider's published contract already offers it. "Reconciled" means the provider's published contract matches; anything else is outstanding and must be resolved by the provider's owner or by architecture before implementation of the affected port.

| Provider (interface) | Accounting port | Provider contract state | Status and required resolution |
|---|---|---|---|
| IAM Integration (`caller-resolution`, `access-decision-port`) | `resolveCaller`, `decide` (§3.1) | Contract present but describes the earlier package set; `resolveCaller` and `decide` are declared by ADR-0012 and not yet offered | **Outstanding.** IAM Integration to publish the ADR-0012 shapes; until then hosts adapt Authentication's `getAuthenticatedPrincipal` and Authorisation's `authorise` |
| Authorisation (via IAM Integration) | Permission definitions (§5.1) | Contract present; definition shape `{ name, description, risk, effect }` | Reconciled for naming and shape. Design right names are mapped to `<resource>:<action>` (§5.1); architecture to confirm the mapping in the capability record |
| Authentication (via IAM Integration) | `AccountingCaller` | Contract present: opaque `principalId`, kinds person, service and guest, assurance level `null` for service and guest | Reconciled by the host mapping in §3.1. Accounting's 600-second step-up is stricter than Authorisation's 900-second critical default by design |
| Clock (`current-time`, `temporal-validation`, `temporal-arithmetic`, `time-zone-interpretation`) | `time.read()` returning `TimeReading`; core package | Contract present: `now()` and readings are never verified; quality evidence is a host obligation; requires Node.js 26.13 or later | Reconciled. The host combines the instant with `UTC-01` evidence |
| Configuration (`setting-declaration`, `effective-settings`) | `settings.read`, `ACCOUNTING_SETTING_DECLARATIONS` | Contract present: `defineConfigurationSetting`, `catalogue`, `getConfiguration`; scopes platform, tenant, group, account | Reconciled for installation and tenant settings. No book scope: book settings are Accounting-owned policy revisions (§2.4) |
| Error Normalisation (`normalise-error`) | `ACCOUNTING_ERROR_CATALOGUE` | Contract present: catalogue schema 1 | Reconciled |
| Audit (`evidence-intake`) | `auditSource` (claim and checkpoint), `ACCOUNTING_AUDIT_TYPES` | Contract present: producer relay, host-declared definitions, assertion without payload | Reconciled for shapes. The contract leaves the receipt type and the source claim semantics to the host binding; family assignments are for the Audit owner to confirm |
| Message Queue (`message-handoff`, optional) | `outbox` | Contract present: source-owned claim/checkpoint outbox | Reconciled |
| Storage (`file-placement`, `file-delivery`, `file-deletion`, optional) | `AccountingFileStore` (subset of `StorageService`) | Contract present: `storageFor(consumer)` | Reconciled for the subset used |
| Theme Manager (`effective-theme`), UI (`component-library`), optional | Presentation (§6) | Contracts present; Theme Manager composition API not yet published | **Outstanding.** Presentation cannot be composed until Theme Manager publishes its composition API; headless operation is unaffected |
| Legal Compliance (`qualified-constraint`, `rule-qualification`) | `LegalQualificationPort` | No published contract | **Outstanding.** Owner to publish |
| Privacy (`disclosure-constraint`, `retention-coordination`) | `PrivacyConstraintPort` | No published contract | **Outstanding.** Owner to publish |
| UUID Generator (`generate-uuid`) | Package dependency (version 7 identifiers) | Published target contract 1 | Independent implementation acceptance pending |
| Cryptographic (`content-digests`, `cryptographic-profiles`) | Package dependency (§3.2) | Target contract present: `generateDigest`, `verifyDigest`, profile `sha256-v1`; not yet released | Reconciled for the interface; implementation waits on an accepted Cryptographic release |
| Policy (optional, when governed policy applies) | `PolicyOutcomePort` | No published contract; the design names no interface identifier, so it is absent from `requires` | **Outstanding.** Policy owner to publish |
| Workflow (`approval-case`, `approval-outcome`, optional) | `ProcedurePort` | No published contract | **Outstanding.** Owner to publish |
| Scheduler (`schedule-registration`, `occurrence-dispatch`, optional) | `OccurrencePort`, `handleOccurrence` | No published contract | **Outstanding.** Owner to publish |
| Integrations (`connection-management`, `provider-operation`, `synchronisation`, optional) | `ExternalAccountingPort` | No published contract | **Outstanding.** Owner to publish, including tax-filing transport |
| Subscription (`entitlement-decision`, optional) | `EntitlementPort` | No published contract | **Outstanding.** Owner to publish |
| Party (`party-reference`, optional) | `PartyReferencePort` | No published contract | **Outstanding.** Owner to publish |
| Export, Notifications, Logging, Observability, Caching, Search (optional) | `DocumentRenderingPort`, `NoticePort`, `DiagnosticPort`, `SignalPort`, `CachePort`, `SearchQueryPort` | No published contracts | **Outstanding.** Owners to publish; Accounting functions fully without them |
| Infrastructure | `accounting-postgresql`, `utc-assurance` | Infrastructure catalogue offers `application-postgresql` and `utc-assurance` | Reconciled for Desktop; other targets not yet catalogued |

Accounting depends on no consumer. Each consumer uses the public operations below under its own host-granted permissions; if Accounting is unavailable it keeps its own facts, shows the accounting outcome as pending and resubmits with the same identifiers. Consumer contracts are not yet published, so each row awaits the consumer's reconciliation.

| Consumer | Submits | Reads | Rule |
|---|---|---|---|
| Billing, Order | `recordFact`: charges, obligations, adjustments | `getSourceStatus`, events | Their own effect never depends on posting |
| Invoice | `recordFact`: issued documents and corrections | `getSourceStatus` (allocated and outstanding amounts), `AccountingOpenItemStatus` | Invoice owns documents; Accounting owns allocation |
| Payment Gateway | `recordFact`: verified movements, fees, settlements | `getSourceStatus` | A provider capture is not a cleared bank receipt |
| Subscription | — | `listReconciliations`, `getSourceStatus` | No payment-backed activation without verified evidence |
| Payroll | `recordFact`: balanced summary liabilities by accounting key, no payee detail | `getSourceStatus` | Posting status is shown separately from the approved run |
| Employment, Recruitment | — | `listBudgets` | The approved budget id and revision is the financial mandate; it is evidence, not a reservation |
| Project | `recordFact` where it owns a source | `listBudgets`, `listRates`, `queryFinancialReport` (`budget-actual`) | Missing actuals are unknown, never zero |
| Manufacturing, Inventory, Asset | `recordFact`: quantities, cost drivers, custody and disposal facts | `listValuations`, `listAssets` | Physical records stay with their owners |
| Reporting | — | `reportSource` | Never reads Accounting storage |
| Search | — | `discoverySource` | No amounts or party data |

No port shape in §3 is a claim about another artefact's interface; it is the narrowest shape Accounting will consume, to be bound by the host to the provider's published contract once available.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identities. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(7)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.
