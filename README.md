# JSON Handbook

JSON Handbook is a practical guide to reading, writing, validating, debugging, securing, and transforming JSON. It is written for developers who work with APIs, frontend applications, backend services, logs, configuration files, fixtures, webhooks, and data exports.

If you need a quick browser-based formatter while reading this guide, you can use [JSTools JSON Formatter](https://www.jstools.space/json-formatter).

```mermaid
flowchart LR
  Source[JSON Source] --> Validate[Validate Syntax]
  Validate --> Shape[Understand Shape]
  Shape --> Transform[Transform or Query]
  Transform --> Share[Share Safely]
```

## What you will learn

- JSON syntax, data types, objects, arrays, strings, numbers, booleans, and null.
- How to format, minify, validate, search, sort, escape, and unescape JSON.
- How JSON is used in REST APIs, GraphQL, webhooks, error responses, and pagination.
- How to diagnose invalid JSON and common parser errors.
- How to process large JSON files with streaming and JSON Lines.
- How JSON Schema, JSONPath, JSON Patch, JSON Merge Patch, JSON5, and NDJSON fit into real projects.
- How to handle secrets, tokens, privacy, and client-side JSON tools safely.

## Who this guide is for

This guide is for beginner and intermediate developers who want practical JSON knowledge without hand-waving. It also works as a reference for experienced developers who need clear examples, safer debugging habits, or quick reminders while working with real payloads.

## Main sections

- [Introduction](introduction/what-is-json.md)
- [Basics](basics/syntax.md)
- [Working With JSON](working-with-json/format-json.md)
- [JSON in APIs](json-in-apis/requests-and-responses.md)
- [Common Errors](common-errors/invalid-json.md)
- [Security](security/safe-json-debugging.md)
- [Advanced](advanced/json-schema.md)
- [Recipes](recipes/pretty-print-javascript.md)
- [Reference](reference/cheat-sheet.md)

## How to use this handbook

Start with [What Is JSON?](introduction/what-is-json.md) if you are new to the format. If you are debugging broken text, go to [Invalid JSON](common-errors/invalid-json.md). If you are working with APIs, start with [JSON Requests and Responses](json-in-apis/requests-and-responses.md). For security-sensitive data, read [Safe JSON Debugging](security/safe-json-debugging.md) and [JSON Privacy Checklist](security/privacy-checklist.md).
