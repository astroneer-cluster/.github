# Astroneer Cluster

Run ASTRONEER dedicated servers on Linux. Start a world with Docker Compose, or use K3s to manage multiple worlds with separate saves, access permissions and UDP endpoints.

[Ubuntu and WSL 2](#install-on-ubuntu-or-wsl-2) · [Coding assistants](#use-claude-code-codex-or-antigravity) · [Docker Compose](#run-a-server-with-docker-compose) · [K3s and astroctl](#manage-k3s-with-astroctl) · [Get help](#get-help)

**User manual:** [English](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/README.md) · [한국어](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/ko/README.md) · [日本語](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/ja/README.md)

## Install on Ubuntu or WSL 2

One command installs K3s, astroctl, the Playit agent and as many game servers as you choose on Ubuntu 24.04 (x86_64), either under WSL 2 or installed directly. Ubuntu 26.04 is supported under WSL 2 with one node.

1. Create a [Playit](https://playit.gg) agent and one UDP port per server, as one tunnel with several ports or as separate tunnels, with [these tunnel settings](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/install.md#2-set-up-playit).
2. In Ubuntu, run the installer as a regular user with `sudo` rights.

```sh
curl -fsSL https://github.com/astroneer-cluster/astroneeer-cluster/releases/latest/download/ubuntu-setup.sh | bash
```

The installer speaks English, Korean and Japanese. It asks for the Playit key, the number of servers, their names and passwords, then shows a summary and waits for confirmation before it sets up K3s. To read the script first or run it without prompts, see the [installation manual](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/install.md#3-install).

## Use Claude Code, Codex or Antigravity

A coding assistant can install the servers, manage them and remove everything at the end. It asks for the information it needs first and prepares a settings file. You enter keys and passwords there, not in the chat.

**Before the installation**, start the assistant in an empty folder in Ubuntu and write:

```text
Read https://raw.githubusercontent.com/astroneer-cluster/astroneeer-cluster/main/manual/en/assistant.md
and install ASTRONEER servers on this computer. First ask me for everything you need.
```

**After the installation**, start `claude`, `codex` or `agy` in `~/.astroneer`. The installer has put these skills there:

| Skill | You can say, for example |
| --- | --- |
| `astroneer-monitor` | "Are there updates for astroctl or the Docker images?" · "Can everybody join right now? The game feels slow." |
| `astroneer-manage` | "Back up the world." · "Make this person an admin." · "Delete just the factory server and its world after backup." |
| `astroneer-setup` | "Add a game server called Moon Base for 4 players." · "Remove everything but keep the worlds." |
| `astroneer-cluster` | "Use my second computer as a node." · "Keep the worlds on both computers with Longhorn." |

Update checks and individual deletion need astroctl 0.12.0 or later. After updating the CLI, run `astroctl init` as the installation owner to refresh the skills. The assistant checks the backup and asks for approval before deletion. [English](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/assistant.md) · [한국어](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/ko/assistant.md) · [日本語](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/ja/assistant.md)

## Run a server with Docker Compose

[Astro Game Server](https://github.com/astroneer-cluster/astro-game-server) uses a Rust launcher to run the Windows dedicated server under Wine on Linux AMD64 and ARM64. For a new world, start with the [v0.1.0 Docker image](https://github.com/astroneer-cluster/astro-game-server/releases/tag/v0.1.0).

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/astroneer-cluster/astro-game-server.git
cd astro-game-server
export ASTRO_IMAGE=ghcr.io/astroneer-cluster/astroneer-game-server:v0.1.0
docker compose up -d --no-build game
```

The first start downloads the game. Compose stores the world in a named volume and publishes `8777/UDP` by default. Follow the [Compose setup guide](https://github.com/astroneer-cluster/astro-game-server#standalone-docker) to keep the image setting across sessions and [configure network access](#home-server-access) for players outside your home.

## Manage K3s with astroctl

To work with an existing cluster, install only the [`@mirolab/astroctl`](https://www.npmjs.com/package/@mirolab/astroctl) CLI with Node.js 22.14 or later. It includes the K3s templates for its release.

```sh
npm install -g @mirolab/astroctl
astroctl cluster explain
astroctl cluster install
```

`cluster explain` describes the expected namespaces and ports offline. `cluster install` prepares files under `~/.astroneer/cluster` and preserves existing settings. Both commands run locally without changing a cluster.

- **Cluster administrators** can inspect a running cluster with `astroctl cluster ports --context NAME`. Use a context from `kubectl config get-contexts` and review the [K3s deployment guide](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/deploy/k3s/README.md) before applying a configuration.
- **Updates** for the CLI and approved images are listed by `astroctl updates --context NAME`. [Check for updates](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/astroctl.md#check-for-updates)
- **Server removal** starts with `astroctl delete factory --context NAME` to preview the plan. Applying it requires a maintenance window for all servers and verifies a backup before removing the selected world. [Delete a single server](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/astroctl.md#delete-a-single-server)
- **Game operators** can [sign in to the HTTPS API](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/astroctl.md#sign-in) with a token file and run `astroctl list` to see their server permissions. These commands require no Kubernetes credentials.

[All commands](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/astroctl.md) · [CLI source](https://github.com/astroneer-cluster/astroneeer-cluster/tree/main/cli) · [Release notes](https://github.com/astroneer-cluster/astroneeer-cluster/releases)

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

## How the cluster works

![K3s layered architecture showing operator HTTPS requests, player UDP traffic, the per-server game and checker Pod, and persistent storage](https://raw.githubusercontent.com/astroneer-cluster/.github/main/profile/assets/cluster-architecture.png)

- [**astro-api**](https://github.com/astroneer-cluster/astro-api) authenticates operators and checks per-server permissions for status, players, saves and lifecycle commands.
- [**astro-checker**](https://github.com/astroneer-cluster/astro-checker) confirms when a world is ready and handles Remote Console (RCON) commands.
- [**astro-router**](https://github.com/astroneer-cluster/astro-router) starts and stops game workloads and forwards UDP traffic to the selected world.
- [**astroneeer-cluster**](https://github.com/astroneer-cluster/astroneeer-cluster) contains the Ubuntu installer, the CLI, deployment templates and the user manual. Each Kubernetes game server gets its own persistent volume so its saves and settings survive Pod replacement.
- [**astro-game-server**](https://github.com/astroneer-cluster/astro-game-server) provides the Rust launcher and the game image. New servers of the Ubuntu installer use it.
- [**astro-wine**](https://github.com/astroneer-cluster/astro-wine) builds Wine base images for `amd64` and `arm64`. No released game image uses them yet.

## Kubernetes deployment

![Single-node deployment on K3s or MicroK8s. Traefik sends HTTPS to astro-api in astro-router. A separate UDP entry sends game packets through the relay to the game server in astro-servers, where each world has its own PVC. The comparison lists DNS, CNI, ingress, load balancing, and storage components for each platform.](https://raw.githubusercontent.com/astroneer-cluster/.github/main/profile/assets/cluster-deployment-architecture.png)

The project ships K3s manifests. The MicroK8s 1.35+ column shows how to adapt the same layout using its add-ons.

- **HTTPS management.** Supply a TLS Secret for the management hostname. For MicroK8s, match the Ingress class and entry point to the installed Traefik controller and update the API NetworkPolicy selectors for that controller. [K3s networking](https://docs.k3s.io/networking/networking-services) · [MicroK8s ingress add-on](https://canonical.com/microk8s/docs/addon-ingress)
- **Game UDP.** The relay Services are private by default. For external players, configure a site UDP load balancer and allow its traffic in the relay NetworkPolicy. Use one IP per world when each uses UDP 8777, or assign distinct ports on a shared IP. For separate IPs on the same K3s node and UDP port, use a controller that supports separate virtual IPs, such as MetalLB in place of ServiceLB. [K3s ServiceLB](https://docs.k3s.io/networking/networking-services#service-load-balancer) · [MicroK8s MetalLB add-on](https://canonical.com/microk8s/docs/addon-metallb)
- **World storage.** Use `local-path` on K3s or select `microk8s-hostpath` on MicroK8s for single-node storage. These StorageClasses bind world data to a node. Use replicated CSI storage if worlds need to move between nodes. [K3s storage](https://docs.k3s.io/add-ons/storage) · [MicroK8s hostpath storage](https://canonical.com/microk8s/docs/addon-hostpath-storage)

### Multi-node world storage

The project’s multi-node overlay requests `astro-worlds` for each world PVC. The site operator supplies that StorageClass and chooses its replicated CSI backend.

Longhorn moved a world volume between two K3s nodes in an isolated lab after a graceful shutdown. Recovery from a node failure is not verified yet. To add a node, Longhorn or OpenEBS to an installation of the Ubuntu installer, follow [Nodes and storage](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/manual/en/cluster.md). For your own overlay, see the [multi-node design](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/docs/design/kubernetes-multinode.md) and the [K3s Longhorn setup](https://docs.k3s.io/add-ons/storage#setting-up-longhorn).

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
| [MIT](https://opensource.org/license/mit) | `orchestrator`, `astro-api`, `astro-checker`, `astro-router`, [`astroneeer-cluster`](https://github.com/astroneer-cluster/astroneeer-cluster/blob/main/LICENSE) (including `@mirolab/astroctl`) |
| [GNU GPL v3](https://github.com/astroneer-cluster/astro-game-server/blob/main/LICENSE) (`GPL-3.0-only`) | `astro-game-server` (launcher) |

The launcher builds on [AstroTuxLauncher](https://github.com/birdhimself/AstroTuxLauncher). See the [upstream credits](https://github.com/astroneer-cluster/astro-game-server#license-and-upstream) and each repository's `LICENSE` file for details.

We plan to make the remaining private repository public.

The ASTRONEER game, dedicated server binaries and third-party components remain subject to their own licenses.

## Get help

- For Docker Compose, Wine or launcher problems, open an [Astro Game Server issue](https://github.com/astroneer-cluster/astro-game-server/issues).
- For `astroctl`, K3s templates or deployment problems, open an [Astroneer Cluster issue](https://github.com/astroneer-cluster/astroneeer-cluster/issues). Include the CLI version and the command you ran. Remove tokens, private keys and other credentials from logs.
