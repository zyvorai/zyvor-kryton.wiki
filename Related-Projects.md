# Related Projects

Kryton is the Windows and Linux **machine** control plane in the Zyvor family. Everything below is described at the level of roles; check each repo for specifics. Only the Kryton relationships in this repo's README are verified here.

```mermaid
flowchart LR
  CH[Chimera: simulator] -.-> T
  N[Nutanix / vSphere] --> T[Transiva: exports, dashboard]
  T --> H[h2kvm: fix / convert]
  H --> G[guestkit: inspection engine]
  H --> V[libvirt / KubeVirt]
  V --> KR[Kryton / Machina: machines, platform]
  KR -.-> Z[Zorvia, Kairon: Kubernetes side]
```

| Project | Role | Repo |
|---|---|---|
| Chimera | Simulator | https://github.com/zyvorai/chimera |
| Transiva | Takes exports from Nutanix/vSphere; dashboard | https://github.com/zyvorai/zyvor-transiva |
| h2kvm | Fixes and converts VM disks for KVM | https://github.com/zyvorai/h2kvm |
| guestkit | Guest inspection engine | https://github.com/zyvorai/guestkit |
| Kryton (this repo) | Machine API over demo, dockur, libvirt, KubeVirt | https://github.com/zyvorai/zyvor-kryton |
| Machina | Machines/platform | https://github.com/zyvorai/zyvor-machina |
| Zorvia | Kubernetes side | https://github.com/zyvorai/zyvor-zorvia |
| Kairon | VMs on Kubernetes without KubeVirt, including Windows guests (per this README) | https://github.com/zyvorai/zyvor-kairon |

Verified links in the Kryton repo to the family: the Windows golden-image build is gated on guestkit boot-readiness and shows the guestkit Cutover Passport (CHANGELOG 1.3.0); the README lists Kairon as the neighbor for VMs on Kubernetes without KubeVirt. The README also names Atlas (storage control plane, docs/ATLAS.md) and Haven (CORS support), which sit outside this list. The exact Transiva/h2kvm hand-off to Kryton was not verified from this repo.
