# defra-sensitive-data-tracer

A Copilot CLI plugin that finds where personal data, such as a customer reference number (CRN), could leak from a Defra service. It follows sensitive data from where it enters the service to every place it can leave (logs, error messages, upstream response bodies, metrics, traces, events) and writes a report.

The report names the field, file and lines for each finding. It never quotes a sensitive value.

## What it provides

- **Agent** `defra-sensitive-data-tracer` — read and search tools only, plus `create` to write the report.
- **Skill** `defra-sensitive-data-tracer` — the checks (SD-01 to SD-10), the CDP logging rules with their sources, severity levels, the report format, and the sensitivity profiles.

### Sensitivity profiles

- **Defra default** — CRN, SBI, names, addresses, contact details, NI numbers, bank details, file names and credentials.
- **SFD** — extends the default with agreed Single Front Door allowances, such as a CRN masked to its last four digits.

## Install

```sh
copilot plugin marketplace add DEFRA/defra-ai-plugins
copilot plugin install defra-sensitive-data-tracer@defra-ai-plugins
```

## Use

Run from the root of the repository to audit:

```sh
copilot -p "Audit this repository for personal data leaks" \
  --agent defra-sensitive-data-tracer:defra-sensitive-data-tracer
```

The report is written to `sensitive-data-report.md` in the repository root. Do not commit it if it names fields you would not share.

## Related

- `defra-security-pii` (in `defra-shared`) — the standard this review supports.
- CDP [PII exposure in logs guidance](https://portal.cdp-int.defra.cloud/documentation/how-to/pii-exposure-in-logs.md) — what to do if a leak reaches production logs.
