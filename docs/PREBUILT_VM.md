# Crewix Free — Prebuilt VM Image (qcow2)

**Version:** 1.0.0-rc319  
**Format:** qcow2 (QEMU/KVM, Proxmox, libvirt and compatible platforms)  
**Virtual disk:** 40 GB  
**Recommended VM:** 4 vCPU, 4 GB RAM  
**Last updated:** 2026-12-18

This is a ready-to-boot Crewix Free 1.0.0-rc319 VM image. It was verified booting to the fresh `phase=fresh` state and opens the same three-page first-run setup wizard as a fresh ISO install. No credentials, agents or customer data are preconfigured.

## Download

| File | Size | SHA256 |
|---|---|---|
| `crewix-free-1.0.0-rc319.qcow2` | 3,320,578,048 | `f6f458e1b3f2868dc797400c052284efad2ac5c8cea1d10c04645172ae7f308d` |

- URL: `https://downloads.crewix.dev/crewix-free-1.0.0-rc319.qcow2`
- Checksums: `https://downloads.crewix.dev/SHA256SUMS`

```bash
curl -LO https://downloads.crewix.dev/crewix-free-1.0.0-rc319.qcow2
curl -LO https://downloads.crewix.dev/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

## Import and boot

### Proxmox VE

1. Copy the qcow2 to your Proxmox host (or to a directory/NFS storage that supports VM images).
2. Create a VM (4 CPU, 4096 MB RAM) or import the disk into an existing empty VM.
3. Proxmox 8: `qm disk import <vmid> /path/to/crewix-free-1.0.0-rc319.qcow2 <storage>` (older: `qm importdisk`), attach it as `scsi0`, set boot order to `scsi0`.
4. Start the VM, find the IP printed on the console, and open `http://<host-ip>:8080/`.

### QEMU / KVM

```bash
qemu-img info crewix-free-1.0.0-rc319.qcow2
qemu-system-x86_64 \
  -enable-kvm -m 4096 -smp 4 \
  -drive file=crewix-free-1.0.0-rc319.qcow2,if=virtio \
  -nic user,model=virtio-net-pci,hostfwd=tcp:127.0.0.1:8080-:8080,hostfwd=tcp:127.0.0.1:24080-:24080
```

With user-mode networking, open `http://127.0.0.1:8080/` for the wizard and `http://127.0.0.1:24080/` for the Dashboard. For LAN access, use your normal bridged/tap network instead.

### libvirt / virt-manager

Import `crewix-free-1.0.0-rc319.qcow2` as a disk for a Linux VM with 4 vCPU and 4 GB RAM; use the default NAT or bridged network; boot from the disk.

## First boot

![Crewix Free first-run setup wizard](demo/12_wizard_fresh.png)

1. Find the VM address on the console (DHCP by default).
2. Open `http://<host-ip>:8080/`.
3. Complete the three-page wizard:
   - Page 1: OS settings (root password, SSH option)
   - Page 2: Crewix settings (your name, Dashboard password)
   - Page 3: Agent settings (first agent = supervisor, LLM provider/URL/key + test, messaging channel)
4. Press **Build Agent** and wait for `rc=0`.
5. Open the Dashboard at `http://<host-ip>:24080/`.

Detailed steps: [Illustrated installation guide](INSTALLATION_GUIDE.md).

## Verify after setup

```bash
crewix-doctor
```

Expected on a verified rc319 install: PASS 28 / 0 FAIL / 5 n/a.

## Notes

- The image is a fresh rc319 base: it contains no preconfigured root password, Dashboard password, API keys, bot tokens or agents.
- Requires x86_64 with KVM (or compatible virtualization); 4 vCPU / 4 GB RAM recommended; 40 GB virtual disk.
- After boot, all data stays in the VM; take snapshots or back up the disk before upgrades.
- Upgrades inside a running VM use the normal `.run` package and `install.sh`.
