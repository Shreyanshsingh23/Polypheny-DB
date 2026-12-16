Repo: polypheny/Polypheny-DB (base: master) <- Shreyanshsingh23:fix-594-missing-bindings
Title: Reject prepared executions that miss a parameter binding

## Summary

An indexed prepared statement executed with fewer bound values than it has parameters now fails before anything runs, instead of writing a partial row.

**Fixes:** #594

### Changes

* `PIPreparedIndexedStatement.execute` checks the number of bound values against the parameter metadata before parsing or executing, and throws a `PIServiceException` with SQLSTATE 42P02 (class 42, so the Python connector raises `ProgrammingError`).
* `executeBatch` checks the number of parameter columns and that all columns have the same number of rows.
* The parameter index now advances for every value, so a Java `null` can no longer shift later values into the wrong slots.
* Behavior change: binding more values than parameters is now rejected too (strict equality, as `executeSequentialBatch` already does).

---

### Bug Fixes

* Missing parameter bindings no longer insert rows with NULL in the unbound columns (#594).
* An explicit NULL binding still works as before.

---

### Tests

New cases in `PreparedIndexedStatementTest`:

* a missing binding raises 42P02 and the table stays empty
* an explicit NULL binding inserts a row
* the statement is still usable after the error
* a batch with a missing parameter column raises 42P02, table stays empty
* a batch with uneven columns is rejected, table stays empty

`./gradlew :plugins:prism-interface:test` passes locally (JDK 17). Without the fix, 4 of the 5 new tests fail; the explicit NULL test passes either way.

---

### ToDo

- [x] Verify design and implementation
- [ ] Verify test coverage and CI build status
- [ ] Verify documentation (including upgrade notes)

I used an AI assistant while working on this; I reviewed and tested the change.
