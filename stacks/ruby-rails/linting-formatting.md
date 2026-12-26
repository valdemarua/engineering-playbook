# Ruby linting and formatting

Use **rbcop** as the single linting and formatting runner, with **Standard's maintained Ruby, performance, and Rails presets** as the rule source. We keep project file exclusions, but no individual cop overrides, generated rule snapshots, or todo files.

## Why

One command-line tool handles checking and formatting; upstream presets remove the work of managing style rules ourselves. Bundler and a small configuration make the setup easy to repeat across projects.

rbcop runs the supported checks natively and caches unchanged results, keeping local feedback and CI linting fast. Measure cold and warm runs when adopting it; the benefit depends on the codebase and enabled plugins.

For a codebase of **846 Ruby files**, the CI lint step fell from **24 seconds with Standard to 2 seconds with rbcop**—about **12× faster**, with no restored rbcop result cache. This measures the lint step, not the full CI workflow.

## Setup

Use the latest rbcop release; the version below is the latest at the time of writing. Pin it exactly while rbcop is pre-1.0 and commit the resulting lockfile. Each minor release can follow a newer RuboCop, so read its release notes, rerun the check, and review any correction diff when adopting or upgrading. Check compatibility with a project's Ruby version at the same time.

```ruby
group :development, :test do
  gem "rbcop", "0.6.0", require: false
  # Maintained configuration presets for rbcop.
  gem "standard", "~> 1.57", require: false
  gem "standard-rails", "~> 1.6", require: false
end
```

Standard and standard-rails remain installed to supply configuration; we execute rbcop. Standard also brings the standard-performance preset into the bundle.

Add `.rubocop.yml`:

```yaml
plugins:
  - rubocop-performance
  - rubocop-rails

inherit_gem:
  standard: config/base.yml
  standard-performance: config/base.yml
  standard-rails: config/base.yml

inherit_mode:
  merge:
    - Exclude

AllCops:
  DisabledByDefault: true
  SuggestExtensions: false
  Exclude:
    - .git/**/*
    - node_modules/**/*
    - vendor/**/*
    - bin/*
    - db/*schema.rb
    - tmp/**/*
```

`DisabledByDefault` keeps the enabled rule set under the inherited presets' control. Adjust file exclusions to match the project. For a plain Ruby project, omit standard-rails, the rubocop-rails plugin, and its inherited preset.

This intentionally omits the Ruby-only `standard-custom` plugin and its `Standard/BlockSingleLineBraces` rule: single-line `do ... end` blocks are accepted. This is our documented difference from exact Standard formatting; we avoid the Ruby fallback needed for that custom rule.

## Everyday commands

```sh
bundle install
bundle exec rbcop       # Check all configured Ruby files
bundle exec rbcop -a    # Format and apply safe automatic corrections
```

Review the correction diff and rerun the check. Use the same commands locally and in CI; remove the previous Standard runner configuration and update scripts, editor tasks, and contributor instructions together.

## GitHub Actions

After Ruby setup and `bundle install` (or `ruby/setup-ruby` with `bundler-cache: true`), use:

```yaml
- name: Restore linter cache
  uses: actions/cache@v6
  with:
    path: ${{ runner.temp }}/rbcop
    key: ${{ runner.os }}-${{ runner.arch }}-rbcop-${{ hashFiles('.ruby-version', 'Gemfile.lock', '.rubocop.yml') }}-${{ github.sha }}
    restore-keys: |
      ${{ runner.os }}-${{ runner.arch }}-rbcop-${{ hashFiles('.ruby-version', 'Gemfile.lock', '.rubocop.yml') }}-

- name: Check code style
  env:
    RUBOCOP_CACHE_ROOT: ${{ runner.temp }}/rbcop
  run: bundle exec rbcop
```

Check the full configured file set on every run; the result cache avoids repeating unchanged work. Keep the cache path absolute and set `runner.temp` in the step, where that context is available. Include configuration files in CI triggers.

Avoid duplicate push and pull-request builds: ordinarily run PR checks for changes targeting the default branch, and push checks only on that branch. Preserve the application's required check names and deployment gates.

## Editors and adoption checks

Configure formatting through the native CLI, using `-a` or an editor integration with `--stdin`. rbcop's `--lsp` delegates to RuboCop's Ruby language server, so it does not provide the same native performance.

When adopting this in another project, compare inspected files and findings against the previous runner, check a representative formatting diff, and confirm a second correction pass makes no changes. Record cold and warm lint timings separately. Inspect any skipped-cop or Ruby-fallback messages before claiming the project runs entirely on native checks.

Configuration lookup through `inherit_gem` still needs Ruby; do not add `--no-ruby` to this setup. Additional custom plugins may trigger Ruby fallback and reduce the speed benefit.

References: [rbcop 0.6.0 usage and compatibility](https://github.com/costajohnt/rbcop/blob/v0.6.0/README.md), [rbcop releases](https://github.com/costajohnt/rbcop/releases), [Standard](https://github.com/standardrb/standard), [standard-rails](https://github.com/standardrb/standard-rails), and [our decision](../../decisions/0001-ruby-linting-formatting.md).
