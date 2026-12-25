---
name: alps-to-jsonschema
description: Generate JSON Schema from ALPS profile. Converts ALPS semantic descriptors to JSON Schema for request/response validation with automatic type inference. Use when user says "ALPS to JSON Schema", "alps2jsonschema", "convert ALPS to JSON Schema", "generate JSON Schema from ALPS", "ALPSからJSONスキーマ", "JSONスキーマを生成", or asks to create validation schemas from ALPS.
---

# ALPS to JSON Schema

Write JSON Schemas (draft 2020-12) that validate the requests and responses of the application in the profile.

## Conventions

```text
schemas/
├── response/BlogPost.json                 a state
├── response/BlogPostList.json             {"items": [...]} with a $ref to the row, response/{row id}.json
└── request/CreateBlogPostRequest.json     the fields of doCreateBlogPost
```

- A `do` transition becomes `{Verb}{Object}Request.json`. A `go` transition with parameters becomes `{State}Query.json`.
- `$id` is the file path under `schemas/`, such as `response/BlogPost.json`, and a `$ref` is relative to it.
- Schemas hold the data. Leave out the transitions of a state.
- A row in a list keeps the id that the profile gives it, or is `BlogPostListItem` if it has none.
- A state inside a state is a `$ref`, not a copy. Move a schema to `definitions/` only when several files share it.
- `title` and `doc` become `title` and `description`.
- Requests set `additionalProperties: false`. Responses do not, so that the server can add fields.
- An update request requires only the ID. Every other request requires all its fields. A field whose `doc` says `(optional)` is never required.

ALPS does not state types or limits. Infer types and formats from `def`, the names, and the `doc`, and tell the user the choices they may want to change. Do not invent a `maxLength` or a `pattern` that the profile does not support.

## Validating

```bash
failed=0
for f in schemas/*/*.json; do
  refs=(); for r in schemas/*/*.json; do [ "$r" = "$f" ] || refs+=(-r "$r"); done
  npx -y -p ajv-cli -p ajv-formats ajv compile --spec=draft2020 -c ajv-formats -s "$f" "${refs[@]}" || failed=1
done
[ "$failed" = 0 ]
```

`-r` loads the other files, which a `$ref` may point to. The schemas are finished when they all compile.
