# 0001: Use rbcop with maintained Standard presets

- Status: Accepted
- Date: 2026-12-22
- Scope: Shared default for Ruby/Rails projects

## Context

We want fast linting and formatting with one runner, a repeatable setup, and no manually managed RuboCop rule list. Maintained presets keep style decisions consistent without adding configuration work to each project.

## Decision

Run rbcop for checks and safe corrections. Inherit the maintained Standard Ruby, performance, and Rails presets through Bundler. Pin rbcop, commit the lockfile, and keep only project file exclusions in the configuration. Omit standard-custom and accept its single-line block-brace rule difference.

## Consequences

rbcop provides native checks and a result cache for fast feedback. Standard gems stay as preset dependencies. Adoption requires compatibility and formatting checks; unsupported custom cops can introduce Ruby fallback. Single-line `do ... end` blocks are accepted, keeping the setup free of custom rules and an additional lint engine for that formatting rule.

The [setup guide](../stacks/ruby-rails/linting-formatting.md) contains configuration, commands, and adoption checks.
