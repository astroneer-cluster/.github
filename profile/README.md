# Astroneer Cluster

Self-host ASTRONEER dedicated servers on Linux. Astroneer Cluster combines a Wine-based launcher with Rust tooling for monitoring and operating multiple game worlds.

## Get started

[Follow the Astro Game Server setup guide](https://github.com/astroneer-cluster/astro-game-server) to run the dedicated server on a Linux host. The launcher is based on [AstroTuxLauncher](https://github.com/birdhimself/AstroTuxLauncher) and retains its [GNU GPL v3 license](#licenses).

## Home server access

Players outside your home network need a reachable public IPv4 address and UDP port. For a server behind a home router, set up UDP port forwarding or use a tunnel that provides a public UDP endpoint.

![Home server access from the internet. Direct game traffic goes to the router's public IPv4 and is forwarded to the private game entry. With Playit.gg or another UDP relay, a local agent opens an outbound tunnel and delivers game packets to the same private entry.](https://raw.githubusercontent.com/astroneer-cluster/.github/main/profile/assets/home-server-network.png)

**Router port forwarding.** With a reachable public WAN IPv4, forward the game's assigned UDP port (commonly `8777/UDP`) to a stable LAN address and allow it through the router and host firewalls. For Compose, target the host's published game port. For Kubernetes, target the LAN-reachable UDP ingress that leads to the relay Service. A home router rule alone cannot open an upstream CGNAT mapping. [Router port forwarding guide](https://www.tp-link.com/uk/support/faq/785/)

### UDP tunnel with Playit.gg

> [!WARNING]
> **The IPv4 address and UDP port advertised to PlayFab must exactly match the tunnel provider's public endpoint.** Use the provider's assigned public IPv4 and public UDP port. The LAN IP or Kubernetes ClusterIP belongs in the tunnel's private origin settings. A mismatch can cause Steam joins to fail even when the tunnel is online.
>
> For a public tunnel endpoint of `147.185.221.217:6644`, advertise `147.185.221.217` and UDP port `6644` to PlayFab. Use the values assigned in your own tunnel dashboard. In the project's K3s Playit profile, also use that UDP port at every hop from the tunnel origin through the game listener. [Playit public endpoint example](https://playit.gg/support/unturned-dedicated-server-windows/#join-through-playit)

![The Steam client exchanges game traffic with a public UDP relay. A local agent opens an outbound tunnel to that relay and forwards UDP to the private game origin.](https://raw.githubusercontent.com/astroneer-cluster/.github/main/profile/assets/udp-tunnel-flow.png)

1. Run the Playit agent where it can reach the private game endpoint. The agent opens the outbound tunnel without an inbound port-forwarding rule on the home router. [Playit.gg](https://playit.gg/)
2. Create a **UDP** tunnel and set its origin to the Compose host's published game port or the K3s relay Service's private IPv4 and UDP port.
3. Share the tunnel's public IPv4 and UDP port with players. Test a Steam join from outside the home network.

A public VPS running a UDP reverse proxy such as frp can provide the same public-to-private path. Keep management and RCON on separate access paths. [frp UDP documentation](https://gofrp.org/en/docs/features/tcp-udp/)

Single-node K3s Playit v2 validation covered two worlds receiving external UDP and registering in PlayFab. It also verified a Steam rejoin and restored gameplay progress after replacing one world's Pod on its original PVC.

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

### Multi-node world storage

The project’s multi-node overlay requests `astro-worlds` for each world PVC. The site operator supplies that StorageClass and chooses its replicated CSI backend.

- **K3s and Longhorn.** The project used Longhorn 1.13.1 with the V1 engine in an isolated two-VM K3s lab. After a graceful shutdown, the same test PVC reattached on the other node and the replacement Pod read the original data. Game-node failure, blocking writes from the old node during a fault, and restoring an off-cluster backup remain open checks. Longhorn is installed separately in `longhorn-system`. [K3s Longhorn setup](https://docs.k3s.io/add-ons/storage#setting-up-longhorn)
- **MicroK8s and OpenEBS.** Canonical provides OpenEBS Mayastor as an optional replicated-storage add-on in the `mayastor` namespace. For this project, Mayastor is an option to evaluate for `astro-worlds`, with integration and recovery testing still pending. OpenEBS LocalPV volumes stay on one node. [MicroK8s Mayastor add-on](https://canonical.com/microk8s/docs/addon-mayastor) · [OpenEBS storage modes](https://openebs.io/docs/)

## IDC game hosting on Kubernetes

The IDC reference design spreads game workers, management services, and storage across racks. Each world runs as one StatefulSet with at most one active game Pod. Hosting more worlds means adding worker capacity and reserving more UDP endpoints. The project ships a multi-node K3s starting overlay that expects a site-provided `astro-worlds` StorageClass. Its management overlay deploys one API replica and one controller. The topology below shows the infrastructure needed to move toward a highly available IDC deployment.

![IDC game hosting across racks. Restricted HTTPS reaches management API replicas. Public game UDP enters through the filtered IDC edge and load balancer. One router Lease holder scales game workloads. Each world has one game Pod and a retained PVC using the site-provided astro-worlds StorageClass. Longhorn is the K3s lab baseline, with OpenEBS Mayastor listed as an option to evaluate.](https://raw.githubusercontent.com/astroneer-cluster/.github/main/profile/assets/idc-kubernetes-hosting.png?v=2)

| Area | IDC design and validation |
| --- | --- |
| Public UDP edge | Budget public IPv4 addresses and UDP ports per world. Place upstream DDoS protection in front of an IDC UDP load balancer, such as an appliance or MetalLB with BGP peering to the site's routers. Verify session distribution, source and reply addresses, and Steam reconnection after a relay or uplink failure. [MetalLB BGP behavior](https://metallb.io/concepts/bgp/) · [Kubernetes source IP](https://kubernetes.io/docs/tutorials/services/source-ip/) |
| Management and control | Use an HA Kubernetes control plane and etcd quorum across independent failure domains. Spread `astro-api` replicas and router controller candidates across racks. Use one Lease holder for lifecycle writes. Provide a policy-enforcing CNI, scoped RBAC and admission, and restricted HTTPS access for operators. [HA control plane](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/) · [Leases](https://kubernetes.io/docs/concepts/architecture/leases/) |
| Worker capacity | Measure per-world CPU, memory, and disk I/O under representative player and save activity. Set requests from those measurements, spread workloads across racks, and reserve capacity for a rack outage. Load-test startup bursts, simultaneous joins, UDP packets per second, API pressure, and the available endpoint pool. [Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [Large-cluster guidance](https://kubernetes.io/docs/setup/best-practices/cluster-large/) |
| World storage | Replicate retained PVCs across rack failure domains with a suitable CSI provider. Prevent the former Pod from writing before reattaching its volume. Keep off-site backups and measure restore time, save loss, and Steam rejoin time after a real worker or rack failure. |
| Customer isolation | Give operators and customers scoped credentials and per-server permissions. For distinct customer trust boundaries, define network isolation and resource quotas, and evaluate separate clusters where stronger isolation is required. [Kubernetes multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/) |
| Fleet operations | Monitor UDP packet loss, relay saturation, available endpoints, game readiness, and PVC attachment failures. Roll out game and service updates in batches and verify player reconnection and save integrity before expanding a rollout. |

Production capacity and end-to-end multi-rack failover remain pending validation. Use the measured world count, join latency, and recovery results to set the supported limits for an IDC deployment.

## Licenses

| License | Repositories |
| --- | --- |
| [MIT](https://opensource.org/license/mit) | `orchestrator`, `astroctl`, `astro-api`, `astro-checker`, `astro-router`, `astroneeer-cluster` |
| [GNU GPL v3](https://github.com/astroneer-cluster/astro-game-server/blob/main/LICENSE) (`GPL-3.0-only`) | `astro-game-server` (launcher) |

We plan to make the remaining private repositories public. Each repository's `LICENSE` file contains the full terms.

The ASTRONEER game, dedicated server binaries and third-party components remain subject to their own licenses.

## Get help

Report launcher bugs or request launcher features in [Astro Game Server Issues](https://github.com/astroneer-cluster/astro-game-server/issues).
