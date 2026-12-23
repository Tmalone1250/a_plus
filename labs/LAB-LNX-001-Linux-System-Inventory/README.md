# LAB-LNX-001 — Linux System Inventory

**Status:** Completed — read-only inventory and comprehension validation  
**Date:** December 23, 2026  
**Platform:** Ubuntu personal workstation  
**Module:** Linux administration

## Objective

Inventory a Linux workstation, distinguish the distribution from the running kernel, interpret CPU, RAM and storage resources, and develop an initial Windows VM resource plan without making changes to the host.

## Procedure and verification

All six read-only inventory steps were executed by the learner. Observations below are sanitized summaries of the supplied terminal output, not raw logs or an independent remote inspection.

| Command | Expected information | Observed result | Status |
| --- | --- | --- | --- |
| `cat /etc/os-release` | Distribution and release | Ubuntu LTS, Debian-related distribution | Verified |
| `uname -r` | Running kernel release | Running kernel release identified separately from distribution version | Verified |
| `lscpu` | CPU architecture, topology, virtualization support | x86-64; hybrid processor with 10 physical cores and 12 logical CPUs; VT-x, EPT and VPID reported | Verified |
| `free -h` | RAM, available memory, swap | Approximately 12 GiB RAM recognized; 7 GiB available at observation; 4 GiB swap configured | Verified |
| `df -h` | Mounted filesystem capacity | Internal root volume had approximately 78 GiB available; external filesystem approximately 723 GiB available | Verified |
| `lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,TRAN` | Physical disks, partitions, filesystems, transport and mount points | Two physical disks: internal NVMe with EFI, boot, LUKS and LVM-backed EXT4 root; USB storage with NTFS partition; Snap loop devices identified as nonphysical | Verified |

## Observed storage architecture

```text
Internal NVMe disk
├── EFI partition (VFAT)
├── Boot partition (EXT4)
└── LUKS encrypted partition
    └── Unlocked device (LVM physical volume)
        └── LVM logical volume (EXT4 root filesystem)

External USB disk
└── NTFS partition (mounted)
```

The root storage is encrypted; the separate boot and EFI partitions are not. Loop devices in the output are file-backed Snap images, not extra physical disks.

## Preliminary VM resource planning

| Resource | Proposed initial allocation | Rationale |
| --- | --- | --- |
| vCPU | 4 | Modest allocation relative to observed host CPU topology |
| RAM | 4 GiB | Retains approximately 3 GiB of estimated available host memory before overhead at the observed workload |
| Virtual disk | 80 GiB, dynamically provisioned | External capacity has significantly more headroom than the root filesystem |
| Network | NAT | Proposed starting configuration; not implemented |
| Platform | KVM/QEMU and Virt-Manager candidate | Hardware virtualization support observed; hypervisor access and compatibility not yet checked |

This is a resource plan, not proof that a VM is installed or operational. External NTFS write access, mount behavior, disk performance, hypervisor compatibility and applicable Windows guest requirements must be checked before deployment. Do not reformat the external disk or disconnect it while a VM is running. No hypervisor installation, partitioning, filesystem changes or VM creation occurred in this lab.

## Troubleshooting and remediation

- Distinguished RAM and swap monitoring (`free -h`) from filesystem capacity (`df -h`).
- Identified that the internal filesystem's available capacity was insufficient for an 80 GiB fully allocated VM disk while preserving host headroom.
- Corrected confusion between physical disk names, individual partition paths and file-backed loop devices using a new interpretation exercise.
- Recalled OS and kernel identification commands and explained the kernel's responsibility for hardware and resource management.

No production faults were introduced or repaired; these are observations and learning corrections.

## Acceptance criteria

- [x] Explain distribution versus kernel.
- [x] Distinguish memory utilization from filesystem capacity.
- [x] Identify virtualization support, CPU topology, RAM and storage.
- [x] Propose a VM allocation based on the inventory without changing the host.
- [x] Complete a five-question retention assessment with corrected device identification on retest.
- [x] Sanitize evidence for publication.

## Limitations and evidence

Terminal output was supplied by the learner and reviewed in the training conversation. An independent retention exercise was completed with follow-up and retesting where needed. Detailed scores, usernames, hostnames, exact kernel revision, installed application list and raw logs are not published. VM installation and functional validation remain future work.
