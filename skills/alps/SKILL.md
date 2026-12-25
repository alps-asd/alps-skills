---
name: alps
description: Create, validate, and improve ALPS profiles. Generate from natural language (nl2alps), validate existing profiles, and get improvement suggestions. Use when user says "create ALPS", "generate ALPS", "validate ALPS", "improve ALPS", "nl2alps", "ALPSを作成", "ALPSプロファイルを生成", "ALPSを検証", "ALPSを改善", or asks to design an API profile.
---

# ALPS Profile Assistant

Write, validate, and improve ALPS profiles. The goal is a profile that someone who has never seen the app can read and understand.

## What a Good Profile Is

- **States are what the user sees** (`ProductList`, `Cart`). **Transitions are what the user does** (`goProductDetail`, `doAddToCart`).
- It describes meaning, not implementation: no HTTP methods, URLs, or table names. `unsafe` and `idempotent` say what an operation is like, not which HTTP method it uses.
- `title` says what a thing is. `doc` says what the title cannot: behavior, side effects, when a transition is available. A `doc` that repeats the title is noise.
- Every state can be reached, and every transition is offered by some state. An unreachable state or an unused transition is usually a design mistake, not a detail to tidy up.
- It is as small as the application allows. A mechanical CRUD listing of every entity is not a design.

When the request leaves the application open, choose the scope yourself, start from the main user journey, and say what you assumed.

## Conventions

| Kind | Form | Example |
|------|------|---------|
| Semantic field | camelCase | `productName` |
| State | PascalCase | `ProductDetail` |
| Safe transition | `go` + the target state | `goProductDetail`, not `goNext` or `goBack` |
| Unsafe / idempotent transition | `do` + verb + object | `doAddToCart`, `doRemoveFromCart` |

- Use JSON unless asked for XML. Order the descriptors as fields, states, transitions.
- Put a descriptor without children on one line.
- Define every field and transition once at the top level, and reference it with `{"href": "#id"}`. `asd` leaves a transition defined inside a state out of the diagram.
- A transition lists the data it needs as child descriptors.
- Link a field to schema.org with `def` when a term really matches. The converter skills infer types from it.
- `tag` is one space-separated string: `"tag": "cart flow-purchase"`. Use a feature name, and `flow-*` for a user journey, when the profile is large enough that a reader will want to filter it.

## Example

```json
{
  "$schema": "https://alps-io.github.io/schemas/alps.json",
  "alps": {
    "title": "Simple Blog",
    "doc": {"value": "A blog where anyone can read posts and comment on them"},
    "descriptor": [
      {"id": "postId", "title": "Post ID", "def": "https://schema.org/identifier"},
      {"id": "headline", "title": "Headline", "def": "https://schema.org/headline"},
      {"id": "body", "title": "Body", "def": "https://schema.org/articleBody"},
      {"id": "commentBody", "title": "Comment", "def": "https://schema.org/text"},
      {"id": "comments", "title": "Comments", "doc": {"value": "All comments on the post, oldest first; empty until someone comments"}, "descriptor": [
        {"href": "#commentBody"}
      ]},

      {"id": "PostList", "title": "Posts", "descriptor": [
        {"href": "#postId"},
        {"href": "#headline"},
        {"href": "#goPostDetail"},
        {"href": "#doCreatePost"}
      ]},
      {"id": "PostDetail", "title": "Post", "descriptor": [
        {"href": "#postId"},
        {"href": "#headline"},
        {"href": "#body"},
        {"href": "#comments"},
        {"href": "#goPostList"},
        {"href": "#doCreateComment"},
        {"href": "#doDeletePost"}
      ]},

      {"id": "goPostList", "type": "safe", "rt": "#PostList", "title": "See all posts", "doc": {"value": "Newest first"}},
      {"id": "goPostDetail", "type": "safe", "rt": "#PostDetail", "title": "Read a post", "doc": {"value": "Shows the post with its comments"}, "descriptor": [
        {"href": "#postId"}
      ]},
      {"id": "doCreatePost", "type": "unsafe", "rt": "#PostDetail", "title": "Write a post", "doc": {"value": "Published immediately; there is no draft"}, "descriptor": [
        {"href": "#headline"},
        {"href": "#body"}
      ]},
      {"id": "doCreateComment", "type": "unsafe", "rt": "#PostDetail", "title": "Comment on a post", "doc": {"value": "Open to readers who are not logged in"}, "descriptor": [
        {"href": "#postId"},
        {"href": "#commentBody"}
      ]},
      {"id": "doDeletePost", "type": "idempotent", "rt": "#PostList", "title": "Delete a post", "doc": {"value": "Deletes its comments too"}, "descriptor": [
        {"href": "#postId"}
      ]}
    ]
  }
}
```

## Validating

A profile is finished when `asd --validate <file>` exits with 0. If `asd` is not installed, `npx @alps-asd/app-state-diagram` runs the same command.

The output is text, one issue per line with its code and location. `E` codes are errors and must be fixed. `W` and `S` codes are advice: follow it, or say why not. Each issue links to its explanation at https://app-state-diagram.com/docs/issues.

The validator does not find unreachable states or transitions that no state offers, so check those yourself. `asd <file> -f mermaid -e` prints the graph; a transition that no state offers is missing from it.

`asd <file>` writes the HTML documentation next to the profile. `asd --help` lists the other formats and options.

## Improving an Existing Profile

Look at what the profile is meant to describe (the site, the code, the documentation), not only at the profile. Gaps between them are worth more than polish.

Changing an `id` breaks whatever refers to it, including code and other profiles, so propose a rename instead of just doing it.

If the project keeps a `handover.json`, read it first, and leave the next session what it needs to know. Finish by saying what changed and what is still missing.
