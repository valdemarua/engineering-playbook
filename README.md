# Engineering playbook

Our shared reference for building and operating applications and services: architecture approaches, preferred stacks, and the decisions that explain why we use them. Keep reusable practices here and implementation details in the application that owns them.

| Section | What belongs here |
| --- | --- |
| [Architecture](architecture/README.md) | Approaches, boundaries, and tradeoffs across systems |
| [Stacks](stacks/README.md) | Language, framework, tooling, and runtime conventions |
| [Delivery](delivery/README.md) | CI, containers, and deployment |
| [Decisions](decisions/README.md) | Accepted choices, their context, and consequences |
| [Systems](systems/README.md) | Reusable application and service profiles |

Start with [Ruby/Rails](stacks/ruby-rails/README.md), including our [linting and formatting setup](stacks/ruby-rails/linting-formatting.md), and [Delivery](delivery/README.md) for how applications are tested in CI and deployed.

Contributions go directly to `master`. [AGENTS.md](AGENTS.md) explains the repository's purpose and working rules. Existing application instructions take precedence when applying these defaults to a project.
