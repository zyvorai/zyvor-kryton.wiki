# Releases

Latest: **v1.3.0**, 2026-10-17 (tags v1.1.0, v1.2.0, v1.3.0 exist locally). Source: CHANGELOG.md and RELEASE_NOTES.md.

## 1.3.0 highlights

- Linux support: eleven amd64 cloud-image templates (Ubuntu 22.04/24.04/26.04, Debian 12/13, Rocky 9/10, AlmaLinux 9/10, CentOS Stream 10, Fedora 44) with typed `initialization` (cloud-init user and SSH keys).
- Native `libvirt` provider for a single KVM host (not GA; no snapshots or browser console).
- `kryton-image`: checksum-pinned acquisition, digest-named artifacts, provenance manifests, CDI/libvirt/cloud-init exports.
- Real boot gate `scripts/e2e-linux-templates.sh`; per docs/LINUX-TEST-RESULTS.md all eleven pass on a libvirt/KVM host, while KubeVirt guest boot passes but the gate did not yet (lab Cilium DNS).
- Operator console rebuilt in React + Vite; console tickets for browser consoles under API-key auth.
- `deploy-remote.sh --provider` and `--apikey`; golden-image capture gated on guestkit boot-readiness, guestkit Cutover Passport shown in the API and Images UI.
- Fixes include Debian libvirt boot (virtio-scsi seed, VGA adapter), console proxy escaping/credential stripping, Go 1.27.1 minimum.

## Earlier

- **1.2.0** (2026-09-02): API rate limiting, machine list pagination, Helm ServiceMonitor/PDB, KubeVirt production scripts, lab auto-auth, CI hardening (golangci-lint, govulncheck, gosec, Trivy).
- **1.1.0** (2026-09-01): full `spec.dockur` options, expanded catalog (12 dockur images), embedded noVNC, `krytonctl create --dockur-*`.
- **1.0.0**: initial release.

The local checkout was at a commit after v1.2.0 whose history I did not confirm contains the v1.3.0 tag; the v1.3.0 entries come from the CHANGELOG at that tag.
