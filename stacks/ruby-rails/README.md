# Ruby / Rails

- Use [mise](https://mise.jdx.dev/) to manage Ruby and declare the application's version in `.ruby-version`. Keep CI and container runtime versions consistent with it.
- Use Bundler and commit `Gemfile.lock` so local development and CI install the same dependencies.
- Use [rbcop with maintained Standard presets](linting-formatting.md) for Ruby linting and formatting. One runner handles both; we do not curate individual RuboCop rules.
- Keep the suite fast by removing per-example overhead: [testing](testing.md).

Linting and testing are the shared conventions recorded so far. Add other Rails practices as they are agreed, and keep app-specific architecture in [system profiles](../../systems/README.md).
