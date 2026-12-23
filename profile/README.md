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

## Kubernetes deployment

![Single-node deployment on K3s or MicroK8s. Traefik sends HTTPS to astro-api in astro-router. A separate UDP entry sends game packets through the relay to the game server in astro-servers, where each world has its own PVC. The comparison lists DNS, CNI, ingress, load balancing, and storage components for each platform.](https://raw.githubusercontent.com/astroneer-cluster/.github/main/profile/assets/cluster-deployment-architecture.png)

The project ships K3s manifests. The MicroK8s 1.35+ column shows how to adapt the same layout using its add-ons.

- **HTTPS management.** Supply a TLS Secret for the management hostname. For MicroK8s, match the Ingress class and entry point to the installed Traefik controller and update the API NetworkPolicy selectors for that controller. [K3s networking](https://docs.k3s.io/networking/networking-services) · [MicroK8s ingress add-on](https://canonical.com/microk8s/docs/addon-ingress)
- **Game UDP.** The relay Services are private by default. For external players, configure a site UDP load balancer and allow its traffic in the relay NetworkPolicy. Use one IP per world when each uses UDP 8777, or assign distinct ports on a shared IP. For separate IPs on the same K3s node and UDP port, use a controller that supports separate virtual IPs, such as MetalLB in place of ServiceLB. [K3s ServiceLB](https://docs.k3s.io/networking/networking-services#service-load-balancer) · [MicroK8s MetalLB add-on](https://canonical.com/microk8s/docs/addon-metallb)
- **World storage.** Use `local-path` on K3s or select `microk8s-hostpath` on MicroK8s for single-node storage. These StorageClasses bind world data to a node. Use replicated CSI storage if worlds need to move between nodes. [K3s storage](https://docs.k3s.io/add-ons/storage) · [MicroK8s hostpath storage](https://canonical.com/microk8s/docs/addon-hostpath-storage)

## Get help

Report launcher bugs or request launcher features in [Astro Game Server Issues](https://github.com/astroneer-cluster/astro-game-server/issues).
