---
name: sleske2-vm-cluster
description: Set up a SLESKE2 (openSUSE Leap + RKE2 + Rancher) cluster inside local KVM/libvirt virtual machines on this server or workstation, single-node or multi-node. Use this whenever the user asks to install, test, try out, or demo SLESKE2 in a VM, to spin up a SLESKE2 VM, or to build or join a multi-node SLESKE2 cluster locally -- even if they only say "set up SLESKE2," "test the ISO," or "add a node to the cluster," as long as the target is a local VM rather than physical hardware. Covers downloading the published ISO, creating the VM with virt-install (including the Secure Boot firmware workaround), watching the unattended install, verifying Rancher comes up, and joining additional nodes via an offline grub.cfg edit. Do not use this for installing SLESKE2 on physical hardware, for building or publishing the SLESKE2 image itself in OBS, or for general Kubernetes/libvirt/VM questions unrelated to SLESKE2.
---

# SLESKE2 in a local VM

**openSUSE Leap + RKE2 + Rancher, on one ISO.**

SLESKE2 is an unattended installer image. Boot any x86_64 machine (or VM) from it, wait, and you end up with openSUSE Leap 16.1 running [RKE2](https://docs.rke2.io/), managed by [Rancher](https://www.rancher.com/) — no questions asked during install, no manual Kubernetes setup afterward. By default each machine forms its own single-node cluster; see **Multi-node clusters**, below, to join several machines into one.

This skill installs SLESKE2 into local KVM/libvirt virtual machines and verifies that Rancher comes up.

> **This is a prototype.** It is an online installer: RKE2's container images and Rancher's Helm charts are downloaded on first boot, so the target needs working internet access and the first boot takes several minutes. Nothing is bundled for air-gapped use.

## Before you start

If a person is available, ask:

1. **Single node or multi-node?** *Default: single node.* Multi-node needs a second VM and the offline disk-edit steps in **Multi-node clusters** — more involved, so only do it if asked.
2. **Does this host run Docker and/or firewalld?** *Default: assume no, try the plain `network=default` setup in step 2 first.* If RKE2 later fails to pull images with a `dial tcp ... timeout` error, that's the signal this was actually "yes" — switch to the `passt` option documented there.
3. **Does Rancher need to be reachable from other machines on the LAN, or just from this host?** *Default: just this host* — the plain NAT/`passt` setup in step 2 is enough. Only attempt the bridged setup in **Reaching it from other machines** if LAN access is actually needed, and know going in that it often doesn't work over Wi-Fi.
4. **How much RAM/disk/CPU can this VM use?** *Default: 8 GB RAM, 4 vCPUs, 60 GB disk per node* — what's used throughout this skill, and what's been verified to work.

If no one's available to ask, proceed with all four defaults and adjust only if something actually fails in a way that points to a different answer (as in question 2).

## What you get

- openSUSE Leap 16.1, installed unattended (traditional, non-immutable root filesystem, XFS)
- RKE2, started automatically
- Rancher, installed automatically once the cluster is ready, reachable over HTTPS
- A unique hostname and a random root password, generated fresh on first boot and shown on the console — nothing is baked into the image
- No SSH password login — console access only, by design

## Prerequisites

- A 64-bit x86 Linux host with KVM support (check with `ls /dev/kvm`)
- `libvirt`, `libvirt-daemon-qemu`, and `virt-install` (install and enable `libvirtd` if not already running)
- At least 8 GB of RAM and 60 GB of free disk to allocate to the VM
- An internet connection for the host (to download the image) and the VM (for the online install)
- Working DNS on the host. If the host's resolver is slow or unreachable (for example a VPN-only nameserver listed first while the VPN is down), the VM inherits the same resolution path and first boot can fail even though the VM itself is fine. Check before starting:

  ```bash
  dig +time=2 +tries=1 download.opensuse.org
  ```

  If that doesn't return quickly, fix the host's DNS first (on openSUSE, check `/etc/sysconfig/network/config` for a stale `NETCONFIG_DNS_STATIC_SERVERS` and run `netconfig update -f` after clearing it).
- If the host runs Docker and/or firewalld, read the networking note in step 2 before creating the VM — it changes which `--network` option to use.

## 1. Download the installer image

The current build is published at:

```
https://download.opensuse.org/repositories/home:/rspencer:/SLESKE2/images/iso/
```

List that directory to find the current file — the name includes a build number that changes between releases (for example `SLESKE2.x86_64-0.1.0-Build6.1.install.iso`). Ignore the accompanying `.sha256`, `.sha256.asc`, `.cdx.json`, `.spdx.json`, and `.mirrorlist` files except to verify the checksum, which you should always do before using the image.

Place the downloaded ISO under `/var/lib/libvirt/images/` rather than a personal home directory. The system's QEMU process runs as a dedicated, restricted user that typically cannot read files under `/home`.

If you don't have root on the host, you can still get the ISO there through libvirt itself, as a member of the `libvirt` group:

```bash
virsh pool-define-as default dir --target /var/lib/libvirt/images  # only if no pool exists yet
virsh pool-start default
virsh pool-autostart default
virsh vol-create-as default <iso-filename> <size-in-bytes> --format raw
virsh vol-upload --pool default <iso-filename> <path-to-downloaded-iso>
```

## 2. Create the virtual machine

```bash
virt-install \
  --connect qemu:///system \
  --name sleske2 \
  --memory 8192 --vcpus 4 \
  --disk path=/var/lib/libvirt/images/sleske2.qcow2,size=60,format=qcow2 \
  --cdrom /var/lib/libvirt/images/<downloaded-iso> \
  --os-variant opensuse-unknown \
  --network network=default \
  --graphics vnc,listen=127.0.0.1 --video qxl --serial pty \
  --noautoconsole \
  --boot uefi,firmware.feature0.name=secure-boot,firmware.feature0.enabled=no,firmware.feature1.name=enrolled-keys,firmware.feature1.enabled=no
```

The explicit `firmware.feature...` flags matter: SLESKE2's bootloader isn't signed for Secure Boot, and a plain `--boot uefi` lets libvirt auto-select Secure-Boot-enabled firmware anyway, which rejects it. If you still hit that error, see **Troubleshooting**.

**Networking:** `--network network=default` puts the VM on a NAT'd network private to this host. If the host also runs **Docker with firewalld**, Docker's default `FORWARD` chain policy (`DROP`) can silently block the VM's outbound traffic on this network — RKE2 will start but time out trying to pull its container images. If that happens (or you know Docker/firewalld are both active), use passt user-mode networking instead, which doesn't go through that chain:

```bash
# instead of --network network=default:
--network passt,portForward=8443:443
```

with `passt` installed on the host. This changes two things, covered in steps 3 and 4 below: the VM is reachable at the **host's own IP** rather than its own address, and Rancher is reached on port **8443**, not 443 (passt runs unprivileged and can't bind ports below 1024).

See **Reaching it from other machines**, below, for a LAN-visible setup instead of either of these.

## 3. Watch the install

SLESKE2's console output doesn't appear until GRUB hands off to the kernel, so take a screenshot rather than assuming the VM is unresponsive:

```bash
virsh --connect qemu:///system screenshot sleske2 /tmp/sleske2.png
```

Expect, in order:

1. GRUB automatically selects "Install SLESKE2" — no input needed.
2. The installer writes the disk image and reboots.
3. The installed system's console prints the generated hostname and root password, then its setup progress:

   ```
   Host:          <generated-hostname>
   Root password: <generated-password>

   Waiting for network...
   Starting RKE2 (this pulls container images; can take a few minutes)...
   RKE2 is up. Waiting for cert-manager...
   cert-manager is up. Installing Rancher...
   ```

4. Finally:

   ```
   Rancher is ready:
   https://<ip>.sslip.io/dashboard/?setup=<bootstrap-password>
   ```

   If you used the passt networking option above, `<ip>` here is the **host's** IP address, not the VM's own — append `:8443` to the URL when you open it (see step 4).

Budget 10–15 minutes end to end — this is an online install, so total time depends on network speed. If it stays on one step for a long time, that's expected while images download; the console text always shows what it's currently waiting on.

If first boot fails (the console shows `SLESKE2 setup failed: ...`), the setup service doesn't retry on its own — fix whatever the error points at (see **Troubleshooting**) and recreate the VM rather than rebooting the same one.

## 4. Open Rancher

Open the printed URL in a browser (add `:8443` before `/dashboard` if you used passt networking). The certificate is self-signed, so the browser will show a warning — accept it to continue. You should land on Rancher's setup page with the `local` cluster shown as active.

To check instead from the command line:

```bash
curl -sk -o /dev/null -w "%{http_code}\n" "https://<the-sslip.io-url>/dashboard/"
```

A `200` confirms Rancher is responding.

## Multi-node clusters

By default, every SLESKE2 machine creates its own independent single-node cluster — the image can't ask installer questions, so it has no way to know on its own whether it's the first node of a cluster or should join one already running.

Instead, that decision is made by whoever boots the additional node — you, following this skill, since you already know the topology — by passing kernel parameters at boot:

```
sleske2.join_server=https://<first-node-ip>:9345
sleske2.join_token=<token>
sleske2.role=agent        # default; use "server" to add another control-plane node instead of a worker
```

A node booted with no `sleske2.join_server` parameter behaves exactly as described above: it creates a fresh cluster. Once that first node's console shows "Rancher is ready", it also prints the server URL and token the *next* node needs, for example:

```
To add another node to this cluster, boot it with these kernel
parameters (role=server joins as control-plane instead of a worker):
  sleske2.join_server=https://192.168.122.10:9345 sleske2.join_token=K10a1b2c3...
  sleske2.role=agent
```

A node booted with `sleske2.join_server` set skips cert-manager and Rancher entirely (they're already installed and are cluster-wide state, not per-node) and just joins RKE2 itself, then reports on its console whether the join succeeded. For an **agent** join, confirm from the *first* node: `kubectl get nodes` should show the new node `Ready` with no role (a worker). For a **server** (control-plane) join, the joining node has its own local `kubectl` too, and shows `control-plane,etcd` in its role.

**How to set the kernel parameters, verified:** create the second VM the same way as the first (step 2), let the unattended install finish writing its disk, but **stop the VM before its first real boot** — watch for the install's "Verifying /dev/vda" dialog to reach 100%, then `virsh destroy` it immediately. At that point the disk holds a freshly-installed, never-booted system, which you can edit offline:

```bash
sudo modprobe nbd max_part=8
sudo qemu-nbd --connect=/dev/nbd0 /var/lib/libvirt/images/<second-vm-disk>.qcow2
sudo partprobe /dev/nbd0
sudo mount /dev/nbd0p3 /mnt           # the root (XFS) partition
sudo grep -n '^\tlinux' /mnt/boot/grub2/grub.cfg | head -1   # find the default entry's kernel line
```

Append the three `sleske2.*` parameters to the end of that line (for example with `sed -i '<line-number>s|$| sleske2.join_server=... sleske2.join_token=... sleske2.role=agent|' /mnt/boot/grub2/grub.cfg`), then:

```bash
sudo umount /mnt
sudo qemu-nbd --disconnect /dev/nbd0
virsh --connect qemu:///system change-media <second-vm> sda --eject --config   # don't re-run the installer
virsh --connect qemu:///system start <second-vm>
```

It then boots for the first time with the join parameters already on its kernel command line, no further interaction needed. (A live GRUB edit, interrupting the boot countdown over the serial console, is possible in principle — GRUB's own text is visible there — but getting the arrow-key edit sequence right under a 10-second countdown proved too fragile to rely on; the offline method above is what's actually verified, so use it.)

**A real pitfall, worth avoiding:** if a node has already run as the *first* node of its own cluster (even briefly) before you decide to make it a joiner instead, disabling `rke2-server.service` and clearing its data directory is **not enough** — it had already registered itself as a second etcd member on the target cluster, and abruptly removing it that way leaves the first node's etcd below quorum (`etcdserver: request timed out`, permanently, until manually recovered). If a node has ever started `rke2-server.service` on its own, don't try to repurpose it as a joiner — start over with a freshly-installed disk instead.

If the two VMs need to reach each other — for instance both on NAT'd `network=default` — make sure they're attached to the same libvirt network so they share a subnet; two VMs each on their own isolated NAT network can't reach one another.

## Reaching it from other machines

The default `network=default` and `passt` setups above are both private to the host running the VM. To make it reachable from elsewhere on the LAN, bridge the VM onto the host's own network interface instead, so it gets a normal DHCP address:

```
--network type=direct,source=<host-network-interface>,source_mode=bridge,model=virtio
```

This works reliably over a wired Ethernet connection. Over Wi-Fi it frequently does not: most access points reject the additional MAC address a bridged VM presents, so the VM receives only an IPv6 link-local address and no IPv4 lease. SLESKE2 detects this condition and reports it plainly on the console (`no network address after 120s`) rather than hanging silently — if you see that message after attempting a Wi-Fi bridge, fall back to `network=default` or `passt` and verify from the host itself instead.

## Troubleshooting

**Firmware rejects the bootloader with "Access Denied — rejected probably by Secure Boot."**
If you used the `firmware.feature...` flags in step 2, this shouldn't come up. If it does anyway, fix it by editing the VM's firmware configuration directly:

```bash
virsh --connect qemu:///system destroy sleske2
virsh --connect qemu:///system dumpxml sleske2 > /tmp/domain.xml
```

In `/tmp/domain.xml`, replace the `<os firmware='efi'>...</os>` block with:

```xml
<os>
  <type arch='x86_64' machine='pc-q35-11.0'>hvm</type>
  <loader readonly='yes' secure='no' type='pflash' format='raw'>/usr/share/qemu/ovmf-x86_64-4m-code.bin</loader>
  <nvram template='/usr/share/qemu/ovmf-x86_64-4m-vars.bin' templateFormat='raw' format='raw'>/var/lib/libvirt/qemu/nvram/sleske2_VARS.fd</nvram>
</os>
```

(Confirm those OVMF file paths exist on your system first; they may live under a different directory depending on distribution. Don't add a separate `<boot dev=...>` element here — this domain already boots via each device's own `<boot order>`, and libvirt rejects having both.) Then:

```bash
virsh --connect qemu:///system undefine sleske2 --nvram
virsh --connect qemu:///system define /tmp/domain.xml
virsh --connect qemu:///system start sleske2
```

**Console shows `rke2-server.service failed to start`, and `journalctl -u rke2-server` shows `dial tcp ...:443: i/o timeout` while DNS lookups succeed quickly.**
The VM has no working outbound connectivity on its current network, most likely because the host runs Docker with firewalld (see the networking note in step 2) — switch to `--network passt,portForward=8443:443` and recreate the VM.

**Same symptom, but DNS lookups from inside the VM are slow or fail.**
This is the DNS prerequisite above, not the Docker/firewalld case: the host's own resolver is slow or unreachable, and the VM inherited it. Fix DNS on the host and recreate the VM.

**Rancher returns a 404, even though it's confirmed up.**
Browse (or `curl`) using the printed `https://<ip>.sslip.io/...` hostname, not the bare IP address (`https://<ip>/...` or `https://127.0.0.1:8443/...`). Traefik, the ingress controller, routes by the `Host` header in the request, and Rancher's ingress is only configured to match the sslip.io hostname — a request with any other Host value gets routed nowhere and comes back `404`. This applies with passt networking too: even though you connect to the host's own IP on port `8443`, still use the sslip.io name in the URL (just appending `:8443`), not the bare IP.

**Need to inspect the running system directly.**
SSH password login is disabled by design. Use the serial console instead, with the root password shown at boot:

```bash
virsh --connect qemu:///system console sleske2
```

Useful checks once logged in:

```bash
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
/var/lib/rancher/rke2/bin/kubectl get nodes
/var/lib/rancher/rke2/bin/kubectl get pods -A
```

The node should show `Ready`; every pod should be `Running` or `Completed`, with one known exception: a `helm-operation-*` pod in `cattle-system` can show `Error` if Rancher's first attempt to install `rancher-turtles` races ahead of its own webhook being ready. Rancher retries and succeeds on its own — this one pod is safe to ignore as long as everything else is healthy.

**Cleaning up a test VM.**
Use `--storage vda` rather than `--remove-all-storage`, which also deletes the attached ISO volume if you uploaded it into a libvirt pool:

```bash
virsh --connect qemu:///system destroy sleske2
virsh --connect qemu:///system undefine sleske2 --nvram --storage vda
```
