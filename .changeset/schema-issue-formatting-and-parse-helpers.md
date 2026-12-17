---
"@zambit/elevate-ts": minor
---

Schema: add issue-formatting and parsing helpers. `flatten(issues)` groups issue
messages by dotted path (field-map shape for forms / API 400 bodies), `format(issues)`
renders issues as one `path: message` line each for logs, and `parseOrThrow(schema, input)`
decodes and returns the value directly or throws a branded `SchemaError` (a plain `Error`
carrying the structured `issues`; narrow with `isSchemaError`) for call sites that do not thread
`Validation`. All additive; no existing API changes.
