# Continuous integration

CI runs on GitHub Actions. Its job is to run the checks, lint and tests, and, when they pass on the default branch, to start the deploy: build and push the image when CI builds it, then call Dokploy. Once it has started the deploy, its work is done.

## Triggers

- Run on pull requests and on pushes to the default branch only, so no commit is tested twice by a branch push and its pull request.
- Skip documentation-only pushes to the default branch with `paths-ignore`. Run every pull request: a required check that a path filter skips stays pending and blocks the merge.
- Let a new commit cancel the older run of the same pull request; give default-branch runs their own concurrency groups, so one push never cancels another's deploy.

## Jobs

GitHub bills each job separately, rounded up to a whole minute, from its start to its end, setup and post steps included. Queued and skipped jobs cost nothing.

- Run lint and tests in one job that keeps the required check's name. A fast linter takes seconds and doesn't earn a job and its setup of its own.
- Make the deploy the test job's last step, on default-branch pushes only (`if: github.ref == 'refs/heads/master' && github.event_name == 'push'`, with the application's branch). As a job of its own it bills another whole minute on every push.
- Keep a short job that runs in parallel with a long one separate: merged, it saves under a minute and adds its time to the wait. Fold in a job that already `needs:` another, as the deploy does.

In one Rails application, a separate deploy job of about 45 seconds had billed 379 minutes over 345 default-branch pushes before it became the test job's last step.

## Setup

- Start a database the tests need in the first step, in the background (`docker run --detach ... &`), and wait for it over TCP just before loading the schema. A service container holds the job until it is pulled and healthy, before any step runs. Use the same image and collation as development rather than the runner's own database.
- Install dependencies through the setup actions' caches (`ruby/setup-ruby` with `bundler-cache`, `actions/setup-node` with `cache`).
- Load the schema instead of running every migration.

Starting PostgreSQL in the background took the job's database wait from 23 seconds to none, as Ruby and Node installed in the meantime.

## Test time

Tests are usually most of the job. Remove per-example overhead before anything else; the stack guides say how, starting with [Ruby/Rails testing](../stacks/ruby-rails/testing.md).

Standard runners for private repositories have 2 vCPUs, shared with the database container. Parallel test processes didn't help there in our measurements; offer them as a local command instead.

## Measuring

- Print the slowest examples in the log (`rspec --profile 20`).
- Track billed minutes per push, each job's seconds rounded up. The [ci-optimize skill](https://github.com/valdemarua/skills/tree/main/skills/ci-optimize) has the commands and the order for auditing a pipeline: whether a job should run at all, whether it should run on this push, and only then how to make it faster.
