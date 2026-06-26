# Safe JSON Debugging

This page treats JSON as data that may contain private or sensitive values and should be handled deliberately. Safe JSON Debugging is a practical topic because JSON is rarely viewed in isolation. It is copied from logs, returned by APIs, stored in files, validated by schemas, transformed by scripts, and reviewed by humans during debugging.

```mermaid
flowchart LR
  Raw[Raw JSON] --> Redact[Redact Secrets]
  Redact --> Validate[Validate Locally]
  Validate --> Share[Share Minimal Example]
```

## Why it matters

Good JSON habits reduce wasted debugging time. A payload can be syntactically valid but still be wrong for the application. It can also be technically correct while containing private values that should not be shared. Treat every JSON document as both data and context. Ask where it came from, who will read it, and what system will parse it next.

For safe json debugging, the useful workflow is simple: start with a small representative sample, check syntax first, inspect the shape second, and only then make transformations. This keeps failures narrow and makes error messages easier to understand.

## Practical example

```json
{
  "id": "user_123",
  "name": "Nadia Ibrahim",
  "active": true,
  "roles": ["admin", "editor"],
  "profile": {
    "timezone": "UTC+1",
    "language": "en"
  }
}
```

Read the example from the outside in. Identify the top-level value, then inspect important fields such as identifiers, status fields, timestamps, nested objects, and arrays. If the data is for an API, also check whether optional fields are truly optional and whether null has a different meaning from a missing property.

## Practical checklist

- Confirm the payload is valid JSON before debugging application logic.
- Keep examples small enough to review by eye.
- Prefer local or client-side inspection for sensitive snippets. If you need a quick browser-based formatter while reading this guide, you can use [JSTools JSON Formatter](https://www.jstools.space/json-formatter), but still redact secrets before pasting data anywhere.
- Preserve field names and nesting when creating reduced test cases.
- Redact tokens, API keys, session IDs, email addresses, and internal hostnames before sharing.
- Document assumptions about required fields, optional fields, and null values.
- Prefer clear error messages that point to the failing field or path.

## Common mistakes

- Treating JSON like JavaScript and expecting comments, trailing commas, or single-quoted strings to work.
- Assuming every parser reports errors with the same line and column format.
- Formatting data in a way that changes meaning, especially around strings, null, and numeric precision.
- Sharing production payloads when a reduced fixture would be safer and easier to understand.

## Related pages

- [Client-Side JSON Tools](./client-side-tools.md)
- [JSON Privacy Checklist](./privacy-checklist.md)
- [Validate JSON](../working-with-json/validate-json.md)
