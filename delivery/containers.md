# Containers

Every application ships as containers built from one Dockerfile and runs as a Docker Compose project, in production and, for its dependencies, in development. A few applications may need something else; their own instructions say why.

## The image

- Build in stages: a build stage with compilers and build tools for dependencies and assets, and a runtime stage with only what the application runs on.
- Copy the dependency manifests (for example `Gemfile`, `Gemfile.lock`, `package.json`, `package-lock.json`) and install them before copying the code, so a code-only change reuses the dependency layers.
- Keep tests, documentation, version control and local environment files out of the build context with `.dockerignore`.
- Keep the runtime version in step with the application's version file; a Dockerfile `ARG` can't read it, so a version upgrade changes both.

## Services

One image runs as several services, each with its own command:

- `web`: the application server.
- A worker for background jobs and a scheduler for recurring ones, when the application has them.
- A one-shot setup service that runs database migrations and exits; the application services start after it succeeds (`depends_on` with `condition: service_completed_successfully`).

The production database runs outside the application's Compose project, as its own Dokploy service, so a redeploy never touches it. Caches and queues the application owns can run as services in the project.

Give the application a readiness endpoint that checks the database and pending migrations.

## Development

A development Compose file runs the dependencies only (database, cache, queue), with their ports on `127.0.0.1`. The application itself runs natively, with the stack's development command.

## Not written yet

- Running as a non-root user.
- Container healthchecks.
- Image size targets.
