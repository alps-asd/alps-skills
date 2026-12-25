---
name: alps-to-sql
description: Generate SQL DDL from ALPS profile. Converts ALPS semantic descriptors to database table definitions with automatic type inference and index suggestions. Use when user says "ALPS to SQL", "alps2sql", "generate SQL from ALPS", "generate DDL", "create tables from ALPS", "ALPSからSQL", "SQLを生成", "テーブル定義を生成", or asks to create database schema from ALPS.
---

# ALPS to SQL DDL

Design the tables that the application in the profile needs, for PostgreSQL unless the user names another database.

A state is a screen, not a table. `BlogPostList` and `BlogPostDetail` show the same entity, and `Cart` may join three. Find the entities behind the states, then design the tables for them. A many-to-many relationship needs a junction table even though no state shows it. In the same way, add what the behavior needs ("stays in the history" needs a `returned_at`), and derive what can be computed (`available`) instead of storing it.

## Conventions

- Tables and columns are snake_case, and tables are singular: `BlogPost` is `blog_post`, `postId` is `post_id`.
- An ID column keeps the type that the profile suggests, or `VARCHAR(64)` if it suggests none. The ID of the entity is the primary key; the ID of another entity is a foreign key.
- Apart from the keys, a column is `NOT NULL` unless its `doc` says `(optional)` or a create transition does not supply it and it has no default.
- Express a rule in a `doc` as a constraint where the database can enforce it, such as a partial unique index for "fails if already on loan".
- Add an index for a foreign key and for the fields that a `safe` transition searches or sorts by, not for every column that might be useful.
- Order the tables so that the file runs from top to bottom.
- Put a `--` comment above each table that names the states it serves.

ALPS does not state types, uniqueness, or what a delete does to related rows. Infer them from `def`, the names, and the `doc`. Write `ON DELETE CASCADE` only where the profile says that the related rows go too, and otherwise leave the default, which refuses the delete. SQLite checks foreign keys only on connections that run `PRAGMA foreign_keys = ON`, so for SQLite tell the user that the application must do that. Tell the user the choices they may want to change.

Write no `DROP TABLE` unless asked.

## Validating

Run the DDL in an empty throwaway database of the right kind if one is available, never in one that the project uses. If none is available, say that the DDL has not been run.
