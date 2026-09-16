---
name: docker-vm-runner-agent
description: Run OS-level and installer workflows in real VMs with docker-vm-runner. Use when containers are insufficient for systemd, kernels, firmware, boot media, disk layouts, or GUI installers.
license: MIT
---

# docker-vm-runner

Run work in a `docker-vm-runner` guest when it depends on a full operating
system rather than ordinary container behavior.

## Requirements

Assume Docker or a compatible Docker CLI/runtime is available unless the user
says otherwise. Do not install Docker or change the host container runtime unless
explicitly asked.

The host must be able to run `ghcr.io/munenick/docker-vm-runner:latest`.
`/dev/kvm` is recommended but optional unless the workflow requires hardware
acceleration. Advanced device, network, and storage workflows may require
additional Docker permissions or mounts.

## Default approach

For AI agent command execution, prefer a background ephemeral VM and
`guest-exec`. Add `/data`, `GUEST_NAME`, or other persistence settings only
when the user asks to keep VM state across runs:

```bash
docker run --rm -dit --name command-vm \
  --device /dev/kvm \
  -e DISTRO=ubuntu-24.04-cloud-amd64 \
  ghcr.io/munenick/docker-vm-runner:latest

docker exec command-vm guest-exec --wait "uname -a"
```

It is safe to run `guest-exec --wait` immediately after `docker run -dit`;
`--wait` waits for the VM domain to appear and for the QEMU guest agent to
connect before executing the command. Use `docker logs -f command-vm` when you
want to watch startup progress.

If `/dev/kvm` is unavailable, remove `--device /dev/kvm`. If the task requires
hardware acceleration, set `-e REQUIRE_KVM=1` and fail early when KVM is not
available.

## Choose the workflow

Load only the needed reference file:

- `references/guest-exec.md`: run shell commands in a guest without SSH.
- `references/workflows.md`: start common disposable, persistent, GUI, SSH,
  service, installer, bridge, or Redfish VMs.
- `references/access-gui.md`: connect through serial, SSH, VNC, noVNC, or
  Redfish and expose guest ports.
- `references/boot-network-storage.md`: boot sources, ISO install, iPXE,
  container/bridge/direct networking, filesystem sharing, disks, and devices.
- `references/operations.md`: preview complex configurations, check readiness,
  retain state, inspect logs, stop, or clean up VMs.
- `references/options.md`: look up supported flags and environment variables.

## Rules

- Do not run host-mutating commands directly when the user asked for VM
  isolation; run them through `guest-exec` or another VM access path.
- Do not invent environment variables. Use `references/options.md` when adding
  docker-vm-runner options.
- Publish Docker ports with `-p` whenever the workflow expects host access to
  SSH, VNC, noVNC, Redfish, or forwarded guest services.
- Use `GUEST_NAME` with persistent `/data` volumes only when the VM identity
  must be stable across runs.
- For bridge, direct, host block devices, GPU, USB, TPM, and filesystem sharing,
  include the matching Docker device, mount, capability, or network option.
