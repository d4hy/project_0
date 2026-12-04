# RDS banking smoke test guide

[`RdsBankingSmokeTest.java`](../scripts/RdsBankingSmokeTest.java) is a manually run integration check for the banking application against the PostgreSQL database selected by your connection settings. It exercises the real services, JDBC repositories, stored procedure, and console controller.

Use it after database setup, JDBC changes, or changes to the banking flows when you want to verify the application against AWS RDS. Run the normal banking application through `org.example.Main` or its application JAR.

## How it relates to the other tests

| Command | Purpose | Database used |
|---|---|---|
| `mvn clean verify` | Runs the 65 service-layer JUnit/Mockito tests, builds the JAR, and checks JaCoCo coverage | None; service dependencies are mocked |
| `java -cp target/project_0-1.0-SNAPSHOT.jar scripts/RdsBankingSmokeTest.java` | Runs this manual live integration check | PostgreSQL configured by `.env` |
| `java -cp target/project_0-1.0-SNAPSHOT.jar scripts/RdsPresentationRehearsal.java` | Rehearses the exact presentation in two application processes, verifies results, and removes its test records | Separate temporary schema in the configured PostgreSQL database |
| `java -jar target/project_0-1.0-SNAPSHOT.jar` | Starts the banking application for interactive use | The configured PostgreSQL database |

The smoke script runs separately from the automated JUnit suite and does not update the JaCoCo report. Its persistence checks use fresh JDBC connections within one Java process; they do not restart the application process or RDS instance.

The separate presentation rehearsal does restart the application process. Its exact inputs, expected results, and cleanup evidence are in the [personal walkthrough](PRESENTATION_SCRIPT.md) and [rehearsal results](PRESENTATION_REHEARSAL_RESULTS.md). It has its own recovery marker, `target/presentation-rehearsal-schema.txt`; resolve an interrupted rehearsal before another run or a clean build.

## Before running

The local RDS connection uses the `project_0` schema in the `postgres` database through `currentSchema=project_0` in `.env`'s JDBC URL. This schema contains this project's three tables and `bank_add_joint_owner` procedure. Existing `public` and `project_1` data is separate. For a new environment, create `project_0` first, then run both setup scripts with `SET search_path TO project_0;` in the same SQL session.

1. Use JDK 11 or newer for Java source-file launching. The project has been verified on JDK 25.0.2.
2. Start from the project root, where `.env`, `scripts`, and `src` are located. The script resolves its files relative to that working directory.
3. Configure `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` in the required `.env` file as described in the [project setup instructions](../README.md).
4. Apply [`schema.sql`](../src/main/resources/db/schema.sql), then [`procedures.sql`](../src/main/resources/db/procedures.sql), to the application's normal database schema. The preflight checks that the three tables and `bank_add_joint_owner` procedure already exist and that the connection uses TLS.
5. Use a database login that can read the normal application tables and create a schema with its own tables, indexes, sequences, and PostgreSQL procedure. The login must also be able to write test records and remove the schema it creates.
6. Resolve any existing `target/rds-smoke-schema.txt` marker using the recovery steps below before building or starting another smoke run. `mvn clean` removes that recovery marker.

## Run the check

After resolving any leftover run, build the application JAR:

```powershell
mvn clean verify
```

Then run the script from the same project-root terminal:

```powershell
java -cp target/project_0-1.0-SNAPSHOT.jar scripts/RdsBankingSmokeTest.java
```

It reads connection settings automatically and needs no interactive input. Run one smoke check at a time. Allow a few minutes for the live database calls to finish.

The script bootstraps its own fixture employee with generated test credentials inside
the temporary schema. It does not use the private master employee credentials from
`.env` or create/reset the application's normal master account.

## What the script checks

| Area | Checks performed |
|---|---|
| Database readiness | Table/column access, stored-procedure presence, and TLS |
| Setup and migration | Both SQL scripts can be applied repeatedly; original applicants are backfilled as owners without losing co-owners |
| Authentication | Customer registration/login, isolated master-employee bootstrap and repeatability, no password reset or customer promotion, employee-only staff creation through Scanner, hashed password storage, duplicate usernames, and incorrect passwords |
| Applications | Pending-account restrictions, employee approval/denial, and role checks |
| Money operations | Deposits, withdrawals, transfers, exact balances, positive amounts, precision, ownership, and overdraft protection |
| Transaction rollback | A temporary constraint deliberately rejects the destination update after the source update; both balances must remain unchanged |
| Joint accounts | Actual procedure invocation, both owners' access and transactions, unrelated customers blocked, and invalid co-owners leaving no partial application |
| Persistence and console | Saved users/statuses/ownership/balances across new connections; public staff signup blocked; captured Scanner employee login, staff creation through employee option 6, customer/account views, pending applications, approval/denial, joint application, and logout flows |

## Database changes and isolation

The preflight uses read-only, zero-row queries against the application's normal tables, so it checks access and structure without retrieving customer records.

The write tests then create a separate schema inside the same configured PostgreSQL database:

```text
bank_smoke_<32 hexadecimal characters>
```

Every connection used by the test DAOs selects and verifies that schema before performing work. All test users, accounts, ownership links, constraints, and procedures are created there. Test transactions make real commits, which lets the script verify saved data through new connections. Cleanup removes the test schema rather than rolling back one large outer transaction.

After creating its schema, the script records the exact name in `target/rds-smoke-schema.txt`. A successful run drops the schema and its contents, verifies that the schema is absent, then removes the matching marker. The cleanup guard permits removal only after this process successfully created the schema.

The script attempts cleanup in `finally`, including when a check fails. Forced termination, lost database access, or a filesystem problem can interrupt cleanup.

## Reading the result

Each completed group prints a line beginning with `PASS`. A successful run ends with:

```text
PASS isolated test schema removed
PASS all live PostgreSQL banking checks
```

In PowerShell, inspect the exit status immediately afterward:

```powershell
$LASTEXITCODE
```

| Exit code | Meaning |
|---|---|
| `0` | Every check and cleanup step completed successfully |
| `1` | An assertion, configuration/database operation, or cleanup step failed |

A failure reports its stage, exception type, and an SQLState when available. Controlled assertion labels explain failed expectations. Driver messages, stack traces, connection credentials, and captured console contents are not printed. Earlier `PASS` lines can still appear before a later failure, so use the final result and exit code to assess the whole run.

## Troubleshooting

| Failure area | What to check |
|---|---|
| Loading configuration or connecting | Save `.env` in the project root, check all three required settings, and confirm AWS network access and database credentials |
| Application-table preflight | Apply both SQL scripts to the same database/schema selected by the application; confirm table access and TLS |
| Creating the isolated schema | Confirm the login has schema-creation permission and resolve an existing recovery marker |
| A banking or console check | Read the reported stage and controlled assertion label, then inspect the matching service, repository, SQL routine, or controller behavior |
| Removing the isolated schema | Follow recovery below; the schema may already be gone if only marker-file removal failed |

## Recover an interrupted or failed cleanup

Resolve cleanup before another smoke run or `mvn clean`. A clean build deletes files under `target`, including the marker that identifies the leftover schema.

1. Confirm the previous smoke process has finished.
2. Read and record the exact schema name:

   ```powershell
   Get-Content -LiteralPath .\target\rds-smoke-schema.txt
   ```

   Cleanup failures may also print `CLEANUP_SCHEMA=<name>`. A run normally creates the marker immediately after creating its schema. If neither a marker nor a cleanup name is available, inspect the database and identify the specific run before removing anything.

3. In a SQL client connected to the same database, check whether that exact schema exists. Replace the placeholder below with the recorded full name:

   ```sql
   SELECT nspname
   FROM pg_namespace
   WHERE nspname = 'EXACT_SCHEMA_NAME_FROM_THIS_RUN';
   ```

4. If it still exists, confirm it is the temporary schema from this run, then remove that exact schema:

   ```sql
   DROP SCHEMA "EXACT_SCHEMA_NAME_FROM_THIS_RUN" CASCADE;
   ```

   `CASCADE` removes everything inside the selected schema. Use the full recorded name, not a wildcard or a list of all schemas beginning with `bank_smoke_`.

5. Repeat the schema lookup and confirm it returns no rows. If the schema was already absent, only the marker may need cleanup. After confirming absence, remove the marker:

   ```powershell
   Remove-Item -LiteralPath .\target\rds-smoke-schema.txt
   ```

6. Run the smoke check again once the original failure has been addressed.
