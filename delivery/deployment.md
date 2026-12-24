# Deployment

We deploy with [Dokploy](https://dokploy.com/), hosted on our own servers. Each application is a Docker Compose project in Dokploy, built from the files described in [Containers](containers.md).

## How a release goes out

When the checks pass on the default branch, CI's last step starts the deploy in one of two ways:

- **Dokploy builds the images.** CI calls Dokploy's API; Dokploy pulls the commit from git, builds the images with the Compose file and starts them.
- **CI builds the image.** CI builds the image, pushes it to a registry and calls Dokploy's API; Dokploy pulls the image and starts it.

The step starts the deploy and ends.

## Who builds the image

| | Dokploy builds | CI builds |
| --- | --- | --- |
| Setup | No registry; the Compose file builds from the repository | A registry, and its credentials in CI and Dokploy |
| Build resources | The server's CPU and memory | CI minutes |
| What ships | Built from the tested commit | The image the pipeline built, byte for byte |
| Unchanged code | Rebuilt on every deploy, from the layer cache | Built and deployed only when the image's inputs change |

Neither is the default for every application; record which one an application uses in its own instructions.

When a deploy is skipped because nothing in the image changed, compare with the **last deployed commit**, not the push's previous commit: after a failed push, a fix that touches only tests would otherwise skip the deploy, and the earlier change would never ship. Without a record of the deployed commit, deploy every push.

## Configuration and secrets

- Application environment variables live in Dokploy, never in the repository.
- CI holds only what it needs to start a deploy, such as Dokploy's URL, an API key and the project's identifier, as repository secrets.

## Migrations

Migrations run in the one-shot setup service before the application services start. A failing migration fails the deploy, and the application services aren't started on the new image.

## Not written yet

- Rollbacks.
- Zero-downtime deploys.
- Backups and restores.
- Monitoring and alerts.
- Server provisioning and upgrades, Dokploy's included.
