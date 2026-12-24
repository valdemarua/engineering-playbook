# 0002: Ship applications as containers and deploy them with self-hosted Dokploy

- Status: Accepted
- Date: 2026-12-24
- Scope: Shared default for applications and services

## Context

We run our applications on our own servers. We want one way to package and deploy every application, defined in each application's repository and started by CI once its checks pass.

## Decision

Every application ships as containers built from one Dockerfile and runs as a Docker Compose project. [Dokploy](https://dokploy.com/), hosted on our servers, deploys it: CI starts the deploy, and either Dokploy builds the images from git or CI builds the image and Dokploy pulls it.

## Consequences

An application's Dockerfile and Compose file are the whole deployment definition, and the same files run its dependencies in development. We operate the servers, Dokploy and its upgrades, and backups ourselves. An application that doesn't fit Docker Compose records its exception in its own instructions.

The guides are in [Delivery](../delivery/README.md).
