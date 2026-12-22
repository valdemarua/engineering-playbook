# 0001: Use rbcop with maintained Standard presets

- Status: Accepted
- Date: 2026-12-22
- Scope: Shared default for Ruby/Rails projects; verified first in Footstat

## Context

We want fast linting and formatting with one runner, a repeatable setup, and no manually managed RuboCop rule list. A parallel Ruby runner reduced Footstat's original 24-second CI lint step to 17 seconds, which did not meet the desired improvement.

## Decision

Run rbcop for checks and safe corrections. Inherit the maintained Standard Ruby, performance, and Rails presets through Bundler. Pin rbcop, commit the lockfile, and keep only project file exclusions in the configuration. Omit standard-custom and accept its single-line block-brace rule difference.

## Consequences

Footstat's verified native configuration checks 846 Ruby files in a 2-second CI lint step, retaining 472 enabled checks. Standard gems stay as preset dependencies. New projects still need compatibility and formatting checks; unsupported custom cops can introduce Ruby fallback. We accept the documented formatting difference instead of maintaining custom rules or running two lint engines for it.

The [setup guide](../stacks/ruby-rails/linting-formatting.md) contains commands, measurements, and adoption checks. Adoption elsewhere is incremental; this decision does not assert that every Ruby project has already migrated.
