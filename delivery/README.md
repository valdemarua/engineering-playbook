# Delivery

How a change goes from a push to a running release: what CI checks, how an application is packaged, and how it is deployed. These are shared defaults; an application's own instructions record where it differs.

| Page | What it covers |
| --- | --- |
| [Continuous integration](ci.md) | What CI runs, how its jobs are laid out, and what it costs |
| [Containers](containers.md) | How an application is packaged and run as Docker Compose services |
| [Deployment](deployment.md) | How a release reaches our servers through Dokploy |

The choice of platform is [decision 0002](../decisions/0002-containers-docker-compose-dokploy.md).
