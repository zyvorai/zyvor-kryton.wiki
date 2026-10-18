# Install

Requires Go 1.27.1+ to build from source (`go.mod`).

## From source

```bash
make build
sudo install -m755 bin/krytond bin/krytonctl /usr/local/bin/
```

`make build` produces `krytond`, `krytonctl` and `kryton-image` in `bin/` (statically built, `CGO_ENABLED=0`). The README's install line copies the first two; copy `kryton-image` too if you use Linux templates.

## Container

```bash
docker build -t kryton:dev .
```
Run with `KRYTON_PROVIDER=demo`, `KRYTON_AUTH_MODE=disabled`, `KRYTON_ALLOW_INSECURE=true` for evaluation. The README says CI publishes a multi-arch image to `ghcr.io/zyvorai/kryton`. The distroless container has no libvirt CLI or disk tools, so it suits demo and KubeVirt, not the libvirt provider (docs/LINUX-TEMPLATES.md).

## Per provider

| Goal | Where to look |
|---|---|
| Lab Windows (dockur) | docs/DOCKUR.md; `make deploy-remote H=<host> U=<user> ARGS='--quick --key'` |
| Linux on a KVM host | docs/LINUX-TEMPLATES.md; `--provider libvirt` flag of `scripts/deploy-remote.sh` |
| Production Kubernetes | Helm chart in `deploy/helm/kryton` (see its README), docs/DEPLOYMENT.md, docs/GOLDEN-IMAGES.md, docs/KUBEVIRT.md; `make setup-kubevirt-production BUILD=1` |

Auth for non-demo setups: `./scripts/ensure-api-keys.sh` writes a lab token to `~/.kryton/lab.token` (docs/AUTH.md).

Limit: this wiki was written by reading the repo; none of these install paths were executed.
