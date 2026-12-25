# LAB-LNX-003 — Linux Users, Groups and Permissions

**Status:** In progress (4 of 7 sections completed)  
**Last updated:** 2026-12-24  
**Platform:** Ubuntu Linux  
**Module:** Linux administration

## Objective and scope

Practice Linux discretionary access control in an authorized Ubuntu home lab using a simulated employee-information file. Distinguish account identity, group membership, permission bits, ownership and temporary privilege elevation. This lab is in progress; observations are sanitized summaries of learner-supplied terminal output and guided knowledge checks, not independent remote inspection.

## User identity and file permissions

- Executed `whoami`, `id`, `groups` and `getent passwd` to identify the current account, UID, primary GID, supplemental groups, home directory and shell.
- Created `employee.txt` with simulated content and observed mode `664` using `ls -l`.
- Practiced translating symbolic and octal modes, verified changes using `stat -c '%a' employee.txt`, and reasoned through an execution-denied script scenario.

## Symbolic permission changes

Starting with mode `644`, the learner executed and verified these operations sequentially on the test file:

| Command | Observed mode | Result |
| --- | --- | --- |
| `chmod g+w employee.txt` | `664` | Group write added |
| `chmod o-r employee.txt` | `660` | Other read removed |
| `chmod g-w employee.txt` | `640` | Group write removed |
| `chmod u=r employee.txt` | `440` | Owner read-only |
| `chmod u+w employee.txt` | `640` | Owner write restored |

Explained the difference between adding a permission and replacing the selected permission set.

## Ownership and privilege boundaries

- Changed the owning group to `adm` using `chgrp` as the file owner and a member of that group; mode `640` was preserved.
- Attempted `chgrp root employee.txt` without elevation; the operation was denied because the account was not a member of the destination group.
- Executed `sudo chown root:root employee.txt`, preserving mode `640`. Ordinary read, append and `chmod` attempts were denied.
- Restored the original user and `adm` group ownership using authorized elevation and successfully reread the original simulated content. Final observed mode: `640`.
- Explained that ordinary commands retain the user's identity even when the user is authorized to use sudo; sudo authentication normally uses the invoking user's password on Ubuntu. Owner, group and other permission bits determine ordinary access, subject to directory traversal, ACLs and other controls.

## Troubleshooting and lessons learned

- Initially confused octal read (`4`) and write (`2`) bits; corrected both forward and reverse conversion through follow-up exercises.
- Corrected a mistaken `chmod` invocation for an ownership change by switching to `chown` after reading the error.
- Distinguished root ownership from access restrictions: a root-owned file can grant read access to ordinary users through group or other permission bits. Follow-up conceptual assessment correctly identified read access but not write or permission-change authority for a group member under mode `640`.
- Applied least privilege and verified effective permission changes rather than assuming commands succeeded.

## Progress, acceptance and limitations

- [x] User identity and account records
- [x] Basic file permission interpretation
- [x] Octal and symbolic `chmod` operations
- [x] File ownership, group changes and privilege boundaries
- [ ] Default permissions, directory access and `umask` practical verification (introduced; next session)
- [ ] User and group administration
- [ ] Final practical troubleshooting assessment

Four of seven lab sections have been demonstrated. The lab remains active and is not a completed competency or certification claim. The later root-owned public-file exercise and direct sudo UID comparison were discussed but their terminal output was not supplied. No real corporate data, credentials, private assessment scores, usernames, hostnames or raw machine output are published.
