# JSON Schema

This page introduces formats, query languages, validation systems, and patch formats built around JSON. JSON Schema is a practical topic because JSON is rarely viewed in isolation. It is copied from logs, returned by APIs, stored in files, validated by schemas, transformed by scripts, and reviewed by humans during debugging.

```mermaid
flowchart TD
  Data[JSON Data] --> Validator[Validator]
  Schema[JSON Schema] --> Validator
  Validator --> Valid[Valid Data]
  Validator --> Errors[Validation Errors]
```

## Why it matters

Good JSON habits reduce wasted debugging time. A payload can be syntactically valid but still be wrong for the application. It can also be technically correct while containing private values that should not be shared. Treat every JSON document as both data and context. Ask where it came from, who will read it, and what system will parse it next.

For json schema, the useful workflow is simple: start with a small representative sample, check syntax first, inspect the shape second, and only then make transformations. This keeps failures narrow and makes error messages easier to understand.

## Practical example

```json
{
  "type": "object",
  "required": ["id", "email"],
  "properties": {
    "id": { "type": "string" },
    "email": { "type": "string", "format": "email" }
  }
}
```

Read the example from the outside in. Identify the top-level value, then inspect important fields such as identifiers, status fields, timestamps, nested objects, and arrays. If the data is for an API, also check whether optional fields are truly optional and whether null has a different meaning from a missing property.

## Practical checklist

- Confirm the payload is valid JSON before debugging application logic.
- Keep examples small enough to review by eye.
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

- [JSONPath](./jsonpath.md)
- [Search JSON](../working-with-json/search-json.md)
