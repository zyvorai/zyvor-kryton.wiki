# Kryton

Kryton is a control plane for Windows and Linux machines. Portals, CI and automation talk to one REST + CloudEvents API (OpenAPI at `/openapi.yaml`); Kryton translates it into one of four backends (providers):

- `demo`: in-memory, evaluation only
- `dockur`: real Windows via [dockur/windows](https://github.com/dockur/windows) on a Docker/Podman + KVM lab host
- `libvirt`: Linux cloud images on a single KVM host
- `kubevirt`: Windows and Linux VMs on Kubernetes (the GA path)

Latest release: **v1.3.0** (2026-10-17). See [[Releases]].

## Who it is for

Teams that want a stable machine API (stable UUIDs, lifecycle, snapshots, events, jobs) instead of handing applications raw KubeVirt YAML or per-backend tooling. If your callers already speak the Kubernetes API and need nothing more, the README says plain KubeVirt is the better choice.

## Quickstart (evaluation only, auth disabled)

```bash
git clone https://github.com/zyvorai/zyvor-kryton.git && cd zyvor-kryton
make demo                      # needs Go 1.27.1+; serves http://localhost:8080
go run ./cmd/krytonctl list
go run ./cmd/krytonctl create win-dev-01
go run ./cmd/krytonctl doctor
```

## Pages

[[Install]] | [[Usage]] | [[Configuration]] | [[Architecture]] | [[Releases]] | [[Troubleshooting]] | [[Contributing]] | [[Related Projects]]

Repository: https://github.com/zyvorai/zyvor-kryton (Apache-2.0). This wiki summarizes the repo docs; the repo (README, `docs/`) is authoritative.
