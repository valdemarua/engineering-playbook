# AGENTS.md

## Purpose

This repository is our shared engineering playbook: architecture approaches, technology stacks, and the decisions behind different applications and services. It helps people and agents reuse established choices, understand their rationale, and identify where a project's requirements call for a different approach.

Keep it practical and small. Document decisions we have actually made; label proposals and experiments explicitly. This is a living reference, not an application or a catalogue of every possible technology.

## Working here

- Commit and push directly to `master` for this repository. Do not create branches or pull requests unless the user explicitly requests them. This rule applies to the playbook, not automatically to application repositories.
- Read the relevant guide and decision records before changing a recommendation. Follow an application's own instructions when applying the playbook there.
- Put reusable architecture guidance in `architecture/`, language/framework practices in `stacks/`, CI, containers and deployment in `delivery/`, decision records in `decisions/`, and application/service context in `systems/`.
- Add each new page to its section index. Prefer links to existing guidance over repeated copies.
- State the scope, motivation, tradeoffs, and evidence behind a preference. Distinguish shared defaults from project-specific choices. Do not turn one project's stack or version into a universal requirement.
- Keep guidance generic: do not name our applications or include their repository links, CI run links, or identifying details. Anonymized performance measurements are welcome; state what was measured and avoid promising the same result everywhere. Keep application-specific details in the application's own repository.
- Keep decisions concise: status, date, scope, context, decision, and consequences. Preserve history by marking an old decision superseded and linking its replacement.
- For Ruby/Rails, use rbcop for linting and formatting with the maintained Standard presets. Keep setup reproducible through Bundler; do not maintain individual RuboCop rules or todo files. See [the guide](stacks/ruby-rails/linting-formatting.md) for the accepted rule difference.
- This is a public repository. Include public examples and links, never credentials, private infrastructure details, database dumps, or copied application environment files.
- Before committing, review the diff, check relative links and code examples, and ensure commands agree across pages. Documentation-only edits do not require an application test suite or a new documentation toolchain.

## Structural references

These projects informed the organization, not our technical policies:

- [thoughtbot/guides](https://github.com/thoughtbot/guides): concise shared practices grouped by language, framework, and engineering topic.
- [Microsoft's engineering playbook](https://github.com/microsoft/code-with-engineering-playbook): a shared reference that captures experience and improves how teams build software.
- [MADR](https://github.com/adr/madr): short architecture decision records that retain context and consequences.
