# Storage behind a repository interface, SQLite by default, relational only

The rest of the system never touches a database directly; storage sits behind a repository interface, with a SQL implementation over SQLite as the default, holding configuration. Credentials never go in the database; they live in the Secret backend. We stay relational for now; an object or key-value store (MongoDB, DynamoDB, Cassandra) may come later behind the same interface.

## Consequences

Which Go query builder the SQL implementation uses is open (https://github.com/devinsba/mcp-gateway/issues/3).
