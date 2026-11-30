---
icon: lucide/layout-grid
---

# Host services

Everything this repo runs on `hgd1-hv01..03` that I have to keep up to
date, in one list. If one of these breaks, everything on top breaks with
it, so update them with care and one at a time.

Checked against the live cluster on 2026-11-30. To check it again:

```sh
labctl health      # everything ok?
labctl host list   # clusterd version and deployed commit per host
labctl vm list     # the k3s nodes
```

!!! k8s "On top: the platform and apps on k3s"

    Flux, Keycloak, Postgres, the tunnels and every app (Cloudreve,
    buunk-hub, Cypht) are listed in the Kubernetes docs.

    [Hosted applications](https://jurrebuunk.github.io/hgd1-k8s/reference/hosted-applications/){ .md-button }

## Services

Versions follow the `nixpkgs` pin in `flake.lock` (NixOS 26.05) unless the
table says otherwise. See [Update dependencies](../how-to/update-dependencies.md),
then [deploy](../how-to/deploy.md).

| Service | Version | Where it's set | Read |
| --- | --- | --- | --- |
| NixOS | 26.05 | `flake.nix` (`nixpkgs`) | [Hosts](../concepts/hosts.md) |
| Ceph (mon, mgr, OSDs, RBD) | 20.2.4 tentacle | `modules/ceph.nix` | [Ceph](../concepts/ceph.md) |
| S3 endpoint (Ceph RGW, HA) | 20.2.4 | `modules/s3-ha` | [S3 endpoint](../concepts/s3.md) |
| microVMs (5 k3s nodes) | microvm.nix | `modules/microvm` | [VMs](../concepts/vms.md) |
| k3s, with CoreDNS | v1.35.8+k3s1 | `modules/microvm/guest/k3s` | [k3s](../concepts/k3s.md) |
| VIPs (keepalived) | nixpkgs | a `vip.nix` next to each service | [Host network](../concepts/network.md) |
| Monitoring: VictoriaMetrics, VictoriaLogs, vmagent, Vector | nixpkgs | `modules/monitoring` | [Monitoring](../concepts/monitoring.md) |
| Cloudflare Tunnel `hgd1-admin` | nixpkgs | `modules/remote-access.nix` | [Remote access](../concepts/remote-access.md) |
| `clusterd` (Platform API) | 1.2.1 | flake input `clusterd` (release tag) | [Platform API](../concepts/api.md) |

`clusterd` and `labctl` are built in their own repo,
[`clusterd`](https://github.com/jurrebuunk/clusterd); this repo only pins the
release. The laptop pins the same tag in `~/nixos`.

## Related

- [Repositories](repositories.md) · [Health check](../operate/index.md) ·
  [Update dependencies](../how-to/update-dependencies.md)
