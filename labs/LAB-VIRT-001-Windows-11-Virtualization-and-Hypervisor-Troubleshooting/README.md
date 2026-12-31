# LAB-VIRT-001 — Windows 11 Virtualization and Hypervisor Troubleshooting

**Status:** Functionally validated; final housekeeping and independent knowledge check pending  
**Date:** 2026-12-30 (CST)  
**Platform:** Ubuntu host, VMware Workstation, Windows 11 guest  
**Module:** Virtualization, hardware, operating systems and troubleshooting

## Objective and prerequisites

Recover an existing nonfunctional Windows virtual machine, determine why the hypervisor cannot start, preserve the host's Secure Boot policy, restore guest bootability, install Windows and guest integration tools, and validate a usable Windows administration lab. All actions took place on an authorized personal workstation; the learner executed commands locally with guided troubleshooting.

## Environment and architecture

| Component | Observed configuration |
| --- | --- |
| Host | Ubuntu 26.04-series; Linux 7.0.0-56-generic |
| CPU / memory | Intel Core i7-1355U; 12 logical CPUs; approximately 12 GiB usable RAM |
| Hypervisor | VMware Workstation 26.0.0 (build 25388281) |
| Host storage | Internal 512 GB NVMe SSD; external 1 TB USB mechanical HDD |
| Guest | Windows 11, reported OS build 26300; exact edition/release pending independent confirmation |
| Guest resources | 2 vCPUs, 4096 MiB allocated RAM |
| Disk | 64 GiB virtual NVMe disk, GPT, NTFS OS volume |
| Firmware / security | Guest UEFI, virtual TPM present and ready, guest and host Secure Boot enabled at final check |
| Network | NAT virtual network, DHCP addressing and DNS/gateway assigned |

The hypervisor uses the host's kernel modules for virtualization and networking. The guest has independent virtual firmware, security settings, device drivers and network configuration. Host Secure Boot and guest Secure Boot are separate controls.

## Implementation and troubleshooting

### 1. Establish the baseline

Identified VMware Workstation as the existing virtualization platform; libvirt and QEMU were present but no registered libvirt virtual machines were listed. Located the existing VM configuration, split VMDK disk files and Windows installation ISO. No VM deletion, disk conversion, kernel downgrade or hypervisor replacement was performed. The original crash from months earlier was not independently reproduced.

Representative inventory commands:

```bash
uname -r
free -h
df -h /
lsblk -d -o NAME,MODEL,SIZE,ROTA,TRAN
vmware --version
modinfo vmmon
modinfo vmnet
mokutil --sb-state
systemctl status vmware.service --no-pager -l
```

### 2. Diagnose the host kernel-module failure

The VMware module updater returned exit code 1 and the monitor and virtual Ethernet services failed. Initially both modules were absent from the running kernel's module directory. Checked matching headers, GCC 15 and build tools; the updater validated the kernel header path and matching compiler.

After the updater ran, both modules existed and reported a matching kernel version, but no signer. Re-running the installer did not restore services.

```bash
sudo vmware-modconfig --console --install-all
modinfo -F vermagic vmmon
modinfo -F signer vmmon
modinfo -F signer vmnet
sudo modprobe vmmon
sudo modprobe vmnet
```

Sanitized observed evidence:

```text
modprobe: ERROR: could not insert 'vmmon': Key was rejected by service
modprobe: ERROR: could not insert 'vmnet': Key was rejected by service
kernel: Loading of unsigned module is rejected
```

**Confirmed cause:** the host kernel rejected unsigned VMware modules under Secure Boot. The module compilation and installation had succeeded for the current kernel; a persistent kernel API or compilation failure was not demonstrated. Vendor support for that exact kernel revision was not established.

### 3. Implement security-preserving remediation

Generated a local Machine Owner Key (MOK) using Ubuntu's key management utility, signed the installed modules with the current kernel's signing tool, and arranged enrollment of the public certificate through the Secure Boot trust mechanism.

Representative command sequence for this environment (paths are distribution-specific; do not regenerate an existing key unnecessarily):

```bash
sudo update-secureboot-policy --new-key
sudo "/usr/src/linux-headers-$(uname -r)/scripts/sign-file" \
  sha256 /var/lib/shim-signed/mok/MOK.priv \
  /var/lib/shim-signed/mok/MOK.der "$(modinfo -n vmmon)"
sudo "/usr/src/linux-headers-$(uname -r)/scripts/sign-file" \
  sha256 /var/lib/shim-signed/mok/MOK.priv \
  /var/lib/shim-signed/mok/MOK.der "$(modinfo -n vmnet)"
sudo mokutil --import /var/lib/shim-signed/mok/MOK.der
```

Following reboot, the certificate was reported as already enrolled. The precise interaction with the pre-boot enrollment screen was not confirmed; the resulting trust state was verified directly.

```bash
sudo mokutil --test-key /var/lib/shim-signed/mok/MOK.der
sudo modprobe vmmon
sudo modprobe vmnet
lsmod | grep -E '^vmmon|^vmnet'
sudo systemctl restart vmware.service
systemctl status vmware.service --no-pager -l
```

Both modules loaded without error and VMware services returned active (running). Virtual networking services also started. Host Secure Boot remained enabled. No private signing key, enrollment password or certificate fingerprint is published.

### 4. Resolve the separate guest boot failure

The VM subsequently powered on but reached an EFI network boot timeout, indicating the firmware attempted network boot rather than successfully booting local media. Booted through the VMware UEFI boot manager using the Windows installation media. Windows Setup progressed to completion and reached the desktop. The exact reason the original automatic boot order failed was not isolated.

Installed VMware Tools and restarted the guest. Verified its service was running. Initial display limitations during setup were addressed in the running environment; guest display resolution was not formally measured.

### 5. Validate guest security and connectivity

Initially guest Secure Boot returned False although host Secure Boot was enabled. Checked the virtual TPM, verified GPT/NVMe storage and tested outbound HTTPS connectivity. Checked BitLocker before changing virtual firmware settings; the OS volume was fully decrypted, protection off, with no key protectors. Enabled guest Secure Boot in VMware, restarted and confirmed True. Microsoft Defender antivirus and real-time protection were both enabled, with a signature timestamp on the lab date.

```powershell
Get-ComputerInfo | Select-Object WindowsProductName,WindowsVersion,OsBuildNumber,BiosFirmwareType,CsProcessors,CsTotalPhysicalMemory
Get-PhysicalDisk
Get-Volume
Get-Disk | Select-Object Number,FriendlyName,PartitionStyle,Size,HealthStatus
Get-Service VMTools
Get-NetIPConfiguration
Test-NetConnection microsoft.com -Port 443
manage-bde -status C:
Confirm-SecureBootUEFI
Get-Tpm | Select-Object TpmPresent,TpmReady
Get-MpComputerStatus | Select-Object AntivirusEnabled,RealTimeProtectionEnabled,AntivirusSignatureLastUpdated
```

The legacy product-name property reported Windows 10 Pro despite the observed Windows 11 installation and build. Explicit release/edition confirmation through winver remains pending. The learner confirmed a baseline snapshot was taken after the checks; the proposed name was WIN11-BASELINE-001, but the snapshot listing/name and restore operation were not independently verified.

### 6. Assess host capacity

```bash
free -h
df -h /
ps -C vmware-vmx -o pid,%cpu,%mem,rss,etime
du -sh "$HOME/vmware/<vm-directory>"
vmstat 1 10
```

| Measure | Before installation | After installation / initial operation |
| --- | --- | --- |
| Host available RAM | 7.3 GiB | 3.1 GiB |
| Swap used | Less than 1 MiB | 1.4 GiB at initial measurement |
| Internal root free space | 75 GiB | 55 GiB at final check (88% used) |
| VM directory allocation | 8.1 GiB | 27 GiB before snapshot |

During nine one-second interval samples (excluding the first historical-average row), swap-in and swap-out rates were zero, I/O wait was zero, and CPU idle ranged from 86% to 95% (mean approximately 93.4%). This is a short idle/light-load observation, not a sustained load test. Retained 4 GiB RAM and 2 vCPUs pending workload-specific testing. The virtual disk's logical capacity exceeds current on-host VM directory allocation, consistent with growable storage. Kept the VM on the internal SSD; external HDD is a candidate for offline backup, not yet benchmarked.

## Verification

| Test | Expected | Observed | Result |
| --- | --- | --- | --- |
| Host MOK trust | Enrolled | mokutil confirmed enrolled | Pass |
| VMware modules | Load without errors | vmmon and vmnet loaded | Pass |
| VMware service | Running | Active (running) | Pass |
| Host Secure Boot | Remains enabled | Enabled at final check | Pass |
| Guest boot | Desktop reachable | Windows desktop and PowerShell reached | Pass |
| Guest tools | Service running | VMTools Running | Pass |
| Guest Secure Boot | Enabled | Confirm-SecureBootUEFI True | Pass |
| Guest TPM | Present and ready | True / True | Pass |
| Disk | GPT, healthy virtual NVMe | 64 GiB, Healthy | Pass |
| Network | DNS and outbound TCP 443 | TcpTestSucceeded True | Pass |
| Defender | Antivirus and real-time protection enabled | True / True | Pass |
| Snapshot | Baseline created | Learner confirmed creation | Reported pass; restore untested |
| ISO-free boot | Boot without installer media | Not explicitly confirmed | Pending |
| Windows update completion / exact edition | Verified | Not explicitly confirmed | Pending |

## Limitations and lessons learned

- Distinguish missing modules, build errors and module signature rejection. A module present on disk is not necessarily loaded.
- Establish root cause from logs and targeted tests; avoid disabling security protections or rebuilding signed modules unnecessarily. Future kernel or VMware updates may require rebuilding and signing the modules again.
- Protect the local signing private key; enrollment changes the system trust boundary.
- Distinguish host versus guest UEFI and Secure Boot, and check disk encryption before firmware changes.
- EFI network/PXE timeout does not prove a network fault or a corrupt virtual disk.
- Understand virtual storage versus physical allocation, CPU process utilization versus whole-host utilization, and swap occupancy versus current swap activity.
- Monitor internal storage capacity; snapshots can grow and are not substitutes for a separate backup. No snapshot restore or prolonged stress test has been performed.
- BitLocker was off when inspected; no disk-encryption protection claim is made.
- This is a personal learning lab, not a claim of CompTIA certification or production administration experience.

## Artifacts

This report contains reviewed, sanitized command excerpts and summaries of learner-supplied terminal output and screenshots. Raw logs, private usernames, hostnames, IP addresses, MAC addresses, serial numbers, recovery material and screenshots containing identifying details are intentionally omitted.

## Acceptance criteria

- [x] Procedure executed and core hypervisor recovery verified
- [x] Windows guest installed and initial functionality verified
- [x] Host and guest Secure Boot verified; TPM, tools, disk, network and Defender checked
- [x] Snapshot creation reported by learner
- [x] Sensitive data excluded from public documentation
- [ ] Confirm installer ISO disconnected and independent guest boot
- [ ] Confirm Windows update completion and exact edition/release
- [ ] Independent explanation / knowledge check and documentation review by learner

**Next:** Windows administration fundamentals and targeted A+ hardware review (CPU, memory, GPU, storage, RAID and recovery).
