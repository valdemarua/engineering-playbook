# Ruby / Rails testing

A fast suite is mostly a suite without per-example overhead. Profile first (`rspec --profile 20`, or per-example times from `--format json`), then remove the setup that repeats, before reaching for anything else.

## Database state

- Run every example in a transaction that is rolled back; only browser specs, whose server uses its own connection, need truncation.
- Code that opens a transaction with an isolation level runs inside the example's transaction as a savepoint since Rails 8.1, so it needs no special cleaning. Keep deletion cleanup (`DatabaseCleaner` `:deletion`) for specs of what only a real transaction shows: its own commit, rollback and isolation, or a lock held from another connection.
- Data a group of examples only reads can be written once before the group and deleted after it, while each example still rolls back its own changes. A small `before(:context)` helper is enough; its block can't read `let`s, so the group's `let`s look the records up. Keep examples that need an empty database in a group of their own.

In one Rails suite of about 1,900 examples, moving builds the examples only read into shared groups, and stats builds back into transactions, took the suite from 201 to 148 seconds locally and the CI test step from 258 to about 190 seconds. A file of 158 page examples that rebuilt the same records each time went from 27 to 9 seconds.

## Factories

- Start factory ids for tables the application names real ids of (registries, reviewed exceptions) well above those ids, for example by restarting the sequences at 1,000,000 before the suite. A factory record that happens to get a real id picks up that record's special cases.
- Watch factory cascades: a record that builds its parents, and theirs, can cost dozens of queries per `create`.

## Browser specs

Keep them for flows that need JavaScript, one per behaviour; cover edge cases in request and component specs. The first browser spec pays the browser's start-up, which can be several seconds on CI.

## Expensive checks

A spec that builds a large world for one number (a page's size, a long property search) is worth its time only if nothing cheaper covers the behaviour. Check that the smaller specs cover what it asserts before keeping it, and build its world once if it stays.
