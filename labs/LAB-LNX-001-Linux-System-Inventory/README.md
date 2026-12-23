# LAB-LNX-001 — Linux System Inventory

**Status:** Planned — execution and validation pending  
**Platform:** Ubuntu personal workstation  
**Module:** Linux administration

## Objective

Inventory an unfamiliar Linux workstation and determine whether its resources can support a Windows client VM and future enterprise home lab. Distinguish kernel, distribution, memory and disk storage.

## Procedure and verification

Run the following read-only commands and record sanitized observations.

| Command | Expected information | Observed / validation |
| --- | --- | --- |
| `cat /etc/os-release` | Distribution and release | Pending |
| `uname -r` | Running kernel version | Pending |
| `lscpu` | CPU model, architecture, logical CPUs, virtualization capabilities | Pending |
| `free -h` | RAM, available memory and swap | Pending |
| `df -h` | Mounted filesystem space | Pending |
| `lsblk` | Block devices, partitions and mount points | Pending |

## Acceptance criteria

- Explain the difference between distribution and kernel.
- Distinguish RAM usage from filesystem usage.
- Identify virtualization support and available CPU, RAM and storage.
- Recommend VM resource allocation based on observed host capacity, without installing or changing anything.
- Review and sanitize evidence before publishing.

## Findings, troubleshooting and lessons learned

Pending execution. No results or VM capability claims have been verified.

## Artifacts

Pending. Do not include serial numbers, personal hostnames, private identifiers, credentials or unreviewed raw outputs.
