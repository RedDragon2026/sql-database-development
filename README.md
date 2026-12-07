# SQL Database Development

Francisco Padilla | Academic SQL coursework, January 2025.

- [Library management database](library-management-database/schema.sql): four related tables, four primary keys and three foreign keys.
- [SQL project](sql-project/schema.sql): library schema plus contact_details and a SELECT query.

## Run
With SQLite installed, run `sqlite3 :memory: -cmd "PRAGMA foreign_keys=ON" < path/to/schema.sql`. No sample records were supplied.

## Security considerations
Client dates of birth and contact emails are potential PII. Use synthetic data, restrict access, and consider NOT NULL constraints, retention policies and parameterized application queries. These are recommendations, not implemented controls.
