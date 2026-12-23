# Astroneer Cluster

Self-host ASTRONEER dedicated servers on Linux. Astroneer Cluster combines a Wine-based launcher with Rust tooling for monitoring and operating multiple game worlds.

## Get started

[Follow the Astro Game Server setup guide](https://github.com/astroneer-cluster/astro-game-server) to run the dedicated server on a Linux host. The public launcher is based on [AstroTuxLauncher](https://github.com/birdhimself/AstroTuxLauncher) and retains its [GPL-3.0 license](https://github.com/astroneer-cluster/astro-game-server/blob/main/LICENSE).

## How the cluster works

![K3s layered architecture showing operator HTTPS requests, player UDP traffic, the per-server game and checker Pod, and persistent storage](https://raw.githubusercontent.com/astroneer-cluster/.github/main/profile/assets/cluster-architecture.png)

- **Server management** gives operators an authenticated API to check status, view players and saves, and start or stop individual servers.
- **Server checker** confirms when a world is ready and handles Remote Console (RCON) commands.
- **Game routing** forwards UDP traffic to the selected server. On Kubernetes, each server uses its own persistent volume so its saves and configuration survive pod replacement.

The project uses Docker Compose for local setups and K3s, a lightweight Kubernetes distribution, for cluster deployments.

## Get help

Report launcher bugs or request launcher features in [Astro Game Server Issues](https://github.com/astroneer-cluster/astro-game-server/issues).
