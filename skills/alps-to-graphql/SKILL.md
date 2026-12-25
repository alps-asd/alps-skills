---
name: alps-to-graphql
description: Generate GraphQL schema from ALPS profile. Converts ALPS semantic descriptors to GraphQL types, queries, and mutations with automatic type inference. Use when user says "ALPS to GraphQL", "alps2graphql", "convert ALPS to GraphQL", "generate GraphQL from ALPS", "ALPSからGraphQL", "GraphQLスキーマを生成", or asks to create GraphQL types from ALPS.
---

# ALPS to GraphQL

Write a GraphQL schema in SDL that serves the application in the profile. The profile describes screens and operations; the schema describes a graph, so translate the meaning instead of turning each state into a type.

## Conventions

| ALPS | GraphQL |
|------|---------|
| State of one item, `BlogPost` or `BlogPostDetail`, and its row in a list | One `type BlogPost` |
| `BlogPostList` | `[BlogPost!]!`, not a type of its own |
| Another entity inside a state | A field of that type |
| `goBlogPost`, `goBlogPostDetail` | `blogPost(postId: ID!): BlogPost` |
| `goBlogPostList` | `blogPosts: [BlogPost!]!` |
| `doCreateBlogPost` | `createBlogPost(input: CreateBlogPostInput!): BlogPost!` |

- The other `do` transitions follow the same pattern as `doCreateBlogPost`. `rt` is where the user goes next, not necessarily the result: return the object that the operation created or changed, so `borrowTool` returns the `Loan`. A delete returns `Boolean!`.
- An update input requires only the ID. Every other input requires all its fields. A field whose `doc` says `(optional)` is nullable everywhere.
- `title` and `doc` become descriptions.
- Declare the custom scalars that you use, such as `DateTime`.

ALPS does not state types or nullability. Infer them from `def`, the names, and the `doc`, and tell the user the choices they may want to change. Suggest pagination where a list can grow; do not add it unasked.

## Validating

```bash
npx -y -p graphql@16 -p @graphql-inspector/cli graphql-inspector introspect schema.graphql --write /tmp/schema.json
```

This fails if the schema does not build. The schema is finished when it builds and every transition in the profile has a query or mutation.
