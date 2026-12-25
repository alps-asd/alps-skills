---
name: alps-to-openapi
description: Generate OpenAPI specification from ALPS profile. Converts ALPS semantic descriptors to RESTful API definitions with automatic validation. Use when user says "ALPS to OpenAPI", "alps2openapi", "convert to OpenAPI", "generate API spec", "generate OpenAPI from ALPS", "ALPSからOpenAPI", "OpenAPIを生成", "APIスペックを生成", or asks to create REST API documentation from ALPS.
---

# ALPS to OpenAPI

Write an OpenAPI 3.1 document in YAML that a developer could implement from. ALPS holds the meaning; this step decides the HTTP.

## Conventions

- `operationId` is the transition id, unchanged. It is the link back to the profile.
- `tag` in ALPS is a space-separated string; it becomes the `tags` of the operation.
- `title` becomes `summary`, and `doc` becomes `description`, in the language of the profile.
- A field is required, in requests and responses, unless its `doc` says `(optional)`.
- For a path, use the plural kebab-case noun of the resource:

| Transition | Operation |
|------------|-----------|
| `goTodoList` | `GET /todos` |
| `goTodoDetail` | `GET /todos/{todoId}` |
| `doCreateTodo` | `POST /todos` |
| `doUpdateTodo` | `PUT /todos/{todoId}` |
| `doDeleteTodo` | `DELETE /todos/{todoId}` |

- An operation that is not a plain create, update, or delete is named after what it changes: `doBorrowTool` creates a loan, so it is `POST /loans`. When no resource fits, use a sub-resource for the action, `PUT /loans/{loanId}/return`.
- `rt` is where the user goes next, not necessarily the response body. Return the resource that the operation created or changed.
- `safe` is GET and `unsafe` is POST. For `idempotent`, judge from the meaning: PUT replaces, DELETE removes. PATCH is not idempotent by definition, so use it only when the request sets values rather than flips or increments them.
- `TodoDetail` is the schema of one item. A row in a list keeps the id that the profile gives it, or is `TodoListItem` if it has none. Share the `Error` schema and the error responses through `components`.

ALPS does not state types, formats, status codes, or authentication. Infer them from `def`, the names, and the `doc`, and tell the user the choices they may want to change.

## Validating

```bash
echo 'extends: ["spectral:oas"]' > /tmp/spectral.yaml
npx -y @stoplight/spectral-cli lint openapi.yaml --ruleset /tmp/spectral.yaml
```

Use the project's own ruleset if it has one. The document is finished when there are no errors and every transition in the profile has an operation.
