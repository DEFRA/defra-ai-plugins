---
name: defra-sensitive-data-tracer
description: 'Traces sensitive data from where it enters a Defra Node.js service to every place it can leave (logs, error messages, upstream response bodies, metrics, tracing, queues, files). Use when: auditing any service for PII leaks, reviewing logging for personal data, checking redaction, preparing a data protection review.'
---

# Defra Sensitive Data Tracer

Service-agnostic method: find sensitive data **sources**, follow it to **sinks**, and report each path that is not protected. The checks describe code shapes, not specific repositories. Nothing in this skill may depend on one service's file names.

## Method

1. **Identify sources.** Where sensitive fields enter: request payloads, query and path params, auth credentials and tokens, upstream API responses, database reads, queue messages, config.
2. **Identify sinks.** Where data can leave: logger calls, thrown error messages, HTTP error responses, metrics labels, trace attributes, queue and event payloads, files and uploads, third-party calls.
3. **Check each path** with the checks below, using the active profile to decide what counts as sensitive and what is allowed.
4. **Check guard rails**: redaction config, tests, lint rules.

## Sensitivity profiles

A profile lists which identifiers are sensitive and the **allowances** a service owner has agreed for them: which values may leave the service, through which sink, and in what form. The checks never change. Only the profile does.

- Sinks are `logs`, `errors`, `responses`, `events` and `downstream:<recipient>`. Forms are `omitted`, `masked` and `allowed`. `responses` means HTTP responses returned to callers, and an allowance should say who the caller is (for example the same user who submitted the value).
- The default profile has **no allowances**. Anything sensitive reaching a sink is a finding.
- Each allowance must cite the decision that agreed it. An allowance with no decision reference is not valid. Report it as a finding instead of honouring it.
- The agent applies exactly one profile. Use the one the user names, else the default.

### Defra default (base)

Sensitive: customer reference number (CRN), names, addresses, email addresses, phone numbers, National Insurance numbers, bank details, dates of birth, NHS numbers, IP addresses linked to a user account, uploaded file names and file contents, and credentials (tokens, API keys, passwords, session ids, cookies).

Not sensitive on its own: the single business identifier (SBI) and opaque ids such as `fileId`, `uploadId` and `correlationId`. An SBI identifies a business and is not a credential. Report it only when it is logged together with sensitive personal data in the same record.

Match by field name (`crn`, `email`, `firstName`, `fileName`, `token` and close variants) and by what flows into it. Never match or report by printing a value.

A CRN is not a secret, but it is a login identifier and becomes personal data once tied to a real customer. Treat it as sensitive at every sink.

### SFD profile (extends default)

| Identifier            | Sink           | Form                                                       | Decision                                                                              |
| --------------------- | -------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| CRN                   | logs           | `masked`: all but the last four characters replaced by `*` | Mask CRN in Application Logs, accepted 2026-07-24                                     |
| CRN, file name, title | downstream:FDM | `allowed`                                                  | FDM service owner agreement, recorded under Decision Records in Confluence (FLS1-132) |

The SFD services log the SBI in full by design. It is not treated as sensitive, so it needs no row.

Also agreed: retention of stored data is unchanged, and the ESLint rule blocks the build.

To reuse this pattern in another service, write your own table and cite your own decisions.

## CDP logging rules

Sources: [Logging](https://portal.cdp-int.defra.cloud/documentation/how-to/logging.md), [Check logs locally](https://portal.cdp-int.defra.cloud/documentation/how-to/check-logs-locally.md), [PII exposure in logs](https://portal.cdp-int.defra.cloud/documentation/how-to/pii-exposure-in-logs.md), [Log retention](https://portal.cdp-int.defra.cloud/documentation/faq/log-retention.md).

- **Search is not storage.** OpenSearch keeps only an allowed set of ECS fields (`include_keys`), so a custom field missing from search can still exist elsewhere. Logs shipped to S3 are kept indefinitely, and `broken_logs` entries are sent to S3 "as is". Treat any logged value as stored.
- **Redaction is partial.** The ingestion pipeline obfuscates only "obvious and known" field names and some patterns in `message` (for example email addresses). A CRN or SBI in a message or custom field is not guaranteed to be redacted. Do not rely on it.
- **Rejected lines are still data.** A wrong field type sends the whole line to `broken_logs`.
- **`req`/`res` are remapped.** Request URL, query, headers and user agent become indexed fields, so sensitive values in URLs, query strings or headers are searchable.
- **Allowed namespaces** include `error.*`, `event.*`, `http.*`, `url.*`, `user.id`, `tenant.*`, `message`. Tenant-set free text fields (`message`, `error.message`, `event.reason`, `tenant.message`, `url.query`) are the main carriers of leaked values.
- **Not for audit data.** The schema is for generic application logs, not audit data needing stronger controls.
- **Remediation if a leak is confirmed:** CDP purge process via `#cdp-support`, then notify the security team. Do not put the leaked value or an OpenSearch link in the first message.
- **Local verification:** `LOG_FORMAT=ecs npm run dev | npx @defra/cdp-log-pipeline --explain` shows what is stored and redacted.

## Checks

Each check: id, code shape to look for, why it leaks, severity, and a non-compliant and compliant example using synthetic values.

| Id    | Code shape                                                                                              |
| ----- | ------------------------------------------------------------------------------------------------------- |
| SD-01 | Logger call or thrown error whose message or fields interpolate a source value                          |
| SD-02 | Validation or schema errors that echo the rejected value                                                |
| SD-03 | Whole request, response, payload or upstream body logged, attached to an error or returned to a caller  |
| SD-04 | Caught errors logged or returned whole, so message, cause, stack or response data carries source values |
| SD-05 | Sensitive field in metrics labels, trace or span attributes, URLs or query strings                      |
| SD-06 | Sensitive field in events, queue messages or outbound calls beyond what the profile allows              |
| SD-07 | Logging helpers or builders that accept sensitive fields, including unused ones                         |
| SD-08 | Missing or incomplete redaction configuration for the logger                                            |
| SD-09 | No test that fails when a sensitive value reaches a log (canary test)                                   |
| SD-10 | No blocking lint rule against the code shapes above                                                     |

### Detection guidance

All examples use synthetic values and are illustrative only. Never copy a real value from the code under review into a finding.

**SD-01 Interpolated source value (High).** Template literals, concatenation or merge objects that put a sensitive field into a log message, error message or structured field. Includes `request.payload.*`, `request.query.*`, `request.params.*`, decoded token claims and DB documents. Allowed if the profile permits it (SFD: masked CRN, last four digits only). Check that the masking is real, applied on every path, and handles non-string input.

```js
logger.info(`Case created for CRN ${payload.crn}`) // non-compliant
logger.info(`Case created for CRN ending ${last4(crn)}`) // compliant under SFD profile
```

**SD-02 Validation errors echo the value (High).** Schema validators (Joi, Zod, Ajv) put the rejected value in `detail.context.value`, `error.message` or `error.details`. Any code that logs, rethrows or returns these verbatim leaks the field. Also check hand-built messages that append `received:` or the value. Safe pattern: log field path and rule type only.

**SD-03 Whole bodies (High).** Logging or attaching `request.payload`, `response.data`, `res.body`, `await response.text()` or `JSON.stringify(body)` to a log or error. Upstream bodies (file scanner, CRM, identity provider) often echo submitted data. Safe pattern: status code, upstream error code and a fixed message. Also check HTTP responses: passing an upstream body or a validation error object straight through to the caller leaks it unless the profile allows `responses` for that caller.

**SD-04 Errors logged whole (Medium, High if the error carries a body).** `logger.error(err)`, `logger.error({ err })` or rethrowing HTTP client errors whose `message`, `cause`, `response` or `config` include request URLs, bodies or headers. Check what the HTTP client puts in its errors and what the logger's error serialiser actually writes (message and stack only, or every property). The key the error is logged under does not change whether a value leaks. Also check `err.message` copied into a log field (`event.reason`, `error.message`) when the error comes from a validator, publisher or driver whose message text this repository does not control. Read that library's source (for example under `node_modules`) if it is available. If the message names only field paths, report Low, because a later version could start echoing values. If it embeds submitted values, report High. Also check error handlers that return `err.message`, `err.stack` or `err.response` in the HTTP response. With Boom, 5xx helpers such as `Boom.internal(err)` hide the message from the client, but 4xx helpers such as `Boom.notFound(err)` and `Boom.badRequest(msg)` send the message to the caller, so check what the message contains.

**SD-05 Metrics, traces, URLs (High).** Sensitive fields as metric dimensions or labels, span attributes, baggage, path or query parameters of outbound or inbound URLs, or custom headers. URLs and query strings are indexed by CDP.

**SD-06 Over-sharing downstream (Medium).** Fields in published events, queue messages, audit events or third-party calls beyond what the profile allows. Compare payload builders with the allowed field list. Do not flag an allowance in the profile (SFD: FDM receives CRN, file name and title).

**SD-07 Risky helpers (Low to Medium).** Log builders or helper functions that accept whole requests, payloads or sensitive fields, including exported helpers with no callers (they are one import from a leak). Report unused helpers separately so they can be deleted.

**SD-08 Redaction config (Medium).** Check the logger setup for redaction paths covering sensitive fields and for the error serialiser. Missing redaction is a guard-rail gap, not a leak by itself. Remember redaction cannot cover free text in `message`.

**SD-09 Canary tests (Medium).** Look for a test that logs or exercises error paths with a synthetic sensitive value and asserts it is absent from captured log output. Report if none exists.

**SD-10 Lint rule (Low).** Look for an ESLint (or equivalent) rule that fails the build on SD-01 to SD-04 shapes. If a rule exists, check it runs in CI and is an error, not a warning.

### Severity

- **High:** a sensitive value reaches a log, error response, URL or metric in normal operation, or whenever an outside caller sends crafted input. You must have read the code that shows this.
- **Medium:** a sensitive value reaches a sink only under some condition, such as an unusual failure, or a guard rail that would stop leaks is missing. State the condition.
- **Low:** latent risk (unused helper) or hardening.
- **Accepted:** permitted by the active profile. List these separately so reviewers can see what was considered.

## Report format

Write the report as Markdown. Never include a sensitive value, a real-looking sample, or a quoted line of code that contains one. Refer to code by file path and line numbers. Do not list an SBI, or any identifier the active profile treats as not sensitive, as a finding on its own. Do not report a field the profile treats as not sensitive, such as an opaque id.

- Give exact line numbers, never approximate ones.
- Find the commit by locating the git directory first. If `.git` is a directory, use it. If `.git` is a file (linked worktree or submodule), it holds `gitdir: <path>`, relative to the file's directory unless absolute. Read `HEAD` there. If it holds a `ref:` line, read that ref file in the git directory, or in the directory named by its `commondir` file, or look it up in `packed-refs` in the same places. Write the full SHA. Never write "not determined".
- List every call site that matches a check, not a sample. If a pattern appears in many files, name each file and line.
- Do not write counts or totals anywhere in the report. The Summary is one or two sentences.
- "Accepted under profile" holds only items covered by an allowance that cites a decision. Anything without a cited decision is a finding.
- Write for a developer reading the report cold. Do not use the check codes (SD-01 and so on), the words "source" or "sink", or other jargon. Those are your working labels only.
- Group findings that need the same fix into one finding, and list every file and line under it.
- Do not include items that are not leaks, such as "none today" or fields the profile treats as not sensitive.
- Check each claim against the code or schema before writing it. For example, read the validation schema to see which values can actually fail and be logged. Do not say a field is logged unless it can be.

```
# Sensitive data report

Service: <name>   Commit: <sha>   Profile: <default|sfd>

## Summary
<two or three plain sentences: what is mostly fine, and what the main problems are>

## What to fix
### <Plain-language title, for example "Upstream error bodies are written to the logs"> (High|Medium|Low)
**What happens:** <one or two plain sentences>
**When it happens:** <the exact condition under which a sensitive value is logged, for example "only when a sender puts text in a field that fails validation". If you could not confirm that a sensitive value is ever present, say so.>
**Why it matters:** <one sentence on what could leak and where it ends up>
**Where:**
- <file>:<lines>
- <file>:<lines>
**How to fix:** <one or two sentences>

## Flows with no recorded agreement
<Data sent to another system or queue where the profile has no decision. For each: what is sent, where it goes, and what decision is needed. Keep it short.>

## Missing safeguards
<Redaction, tests and lint rules that are missing or partial, in plain sentences.>

## Allowed by agreement
<What was checked and is fine, with the decision that allows it.>

## Baseline comparison   (only when the caller supplied a baseline)
```
