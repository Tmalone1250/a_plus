# CompTIA A+ & Systems Administration Labs

Evidence-driven IT support and systems administration study while preparing for CompTIA A+ (Core 1: 220-1201; Core 2: 220-1202). This is a learning repository, not a claim of an earned certification or production systems administration experience.

## Current focus

- Initial 50-question diagnostic completed on December 23, 2026; results used to plan targeted foundational remediation.
- Linux administration is the first training module; LAB-LNX-001 inventory and LAB-LNX-002 filesystem navigation completed; evidence-preservation follow-up remains. LAB-LNX-003 users, groups and permissions is in progress, with four of seven sections completed. Next: default permissions and umask.
- A+ is the immediate certification priority; Network+ preparation and Packet Tracer practice continue alongside it.
- A Windows 11 VM is now operational following VMware host kernel-module remediation, UEFI boot troubleshooting and guest validation (LAB-VIRT-001). Final update/ISO-free-boot checks and independent review remain pending.
- Windows administration and targeted hardware review are the next focus; the broader Active Directory enterprise lab remains planned.

## Lab index

| Lab | Focus | Platform | Status |
| --- | --- | --- | --- |
| [LAB-LNX-001 — Linux System Inventory](labs/LAB-LNX-001-Linux-System-Inventory/README.md) | OS, kernel, CPU, RAM, filesystems and storage inventory | Ubuntu | Completed; read-only inventory and retention validation |

| [LAB-LNX-002 — Linux Filesystem Navigation and File Management](labs/LAB-LNX-002-Linux-Filesystem-Navigation-and-File-Management/README.md) | Navigation, file operations, simulated log investigation and reporting | Ubuntu | Completed; practical assessment passed, preservation follow-up noted |

| [LAB-LNX-003 — Linux Users, Groups and Permissions](labs/LAB-LNX-003-Linux-Users-Groups-and-Permissions/README.md) | Account identity, permission bits, ownership and privilege boundaries | Ubuntu | In progress; four of seven sections complete; umask next |

| [LAB-VIRT-001 — Windows 11 Virtualization and Hypervisor Troubleshooting](labs/LAB-VIRT-001-Windows-11-Virtualization-and-Hypervisor-Troubleshooting/README.md) | VMware kernel-module signing, Secure Boot, guest installation, storage, networking and resource validation | Ubuntu / VMware / Windows 11 | Functionally validated; final checks pending |

## Learning roadmap

| Module | Status |
| --- | --- |
| Linux administration | In study |
| Virtualization and cloud | In study; Windows VM functionally validated |
| Windows administration | In study; guest environment operational |
| Active Directory and enterprise support | Planned |
| Hardware and peripherals | Planned |
| Backup and disaster recovery | Planned |
| Networking and wireless review | Planned |
| Enterprise security and IT operations | Planned |
| A+ examination preparation | Planned |

## Evidence-driven lab format

Each lab records objectives and environment, implementation, expected vs. observed verification, actual troubleshooting, limitations, lessons learned and sanitized artifacts. A lab is not marked complete until the learner has executed and validated it. The [lab template](templates/LAB_TEMPLATE.md) defines the evidence format.

Advancement requires at least 85% on the module theory assessment, completion of practical labs, independent troubleshooting and an explanation of the underlying concepts.

Only authorized personal lab environments are used. Do not publish credentials, tokens, serial numbers, personal hostnames, real corporate data, unsanitized logs or screenshots. Private assessment details stay outside this public repository.

## Related work

- [Network+ Engineering Labs](https://github.com/Tmalone1250/network_plus)
- [Professional portfolio](https://trevormalone.dev)
