# Storage behind a repository interface, SQLite by default, relational only

The rest of the system never touches a database directly; storage sits behind a repository interface, with a SQL implementation over SQLite as the default, holding configuration. Credentials never go in the database; they live in the Secret backend. We stay relational for now; an object or key-value store (MongoDB, DynamoDB, Cassandra) may come later behind the same interface.

## Consequences

The SQL implementation uses Bob with `bobgen-sql` code generation over `modernc.org/sqlite`, with forward-only goose migrations run at startup; see [SQL query builder](https://github.com/devinsba/mcp-gateway/issues/26).

In Milestone one the database holds Upstream entries (with their Credential slots, never their values), Rules and Approvals. Upstream entries are edited in the web panel and synced to and from a JSON file with `config pull` / `config push`; see [Upstream configuration: file vs SQLite, and its shape](https://github.com/devinsba/mcp-gateway/issues/27). The Audit record is a separate JSONL file.
