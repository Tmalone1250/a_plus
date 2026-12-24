# LAB-LNX-002 — Linux Filesystem Navigation and File Management

**Status:** Completed — guided study and cumulative practical assessment passed  
**Date:** December 23, 2026  
**Platform:** Ubuntu personal workstation  
**Module:** Linux administration

## Objective

Navigate the filesystem, create and manage files and directories, inspect metadata, search simulated application logs, and document a support incident with safe file management and verification.

## Environment and scope

All work was performed as a standard user in a dedicated practice directory. The application log and incident INC-0001 were simulated; no real production outage, database repair, or corporate incident was investigated. Observations are sanitized summaries of learner-provided terminal output and answers, not independent remote inspection.

## Implementation and validation

| Competency | Commands and concepts | Verification |
| --- | --- | --- |
| Filesystem navigation | `pwd`, `cd`, absolute/relative paths, parent and prior directories | Explained hierarchy and successfully corrected relative path and directory history misconceptions through retesting; created and navigated incident directories in supplied output |
| File creation and inspection | `mkdir -p`, `touch`, `ls -la`, `stat`, `file`, hidden files | Created directories and report; inspected simulated log metadata; recognized timestamp changes and distinction between inode change and birth time |
| File copying and moving | `cp`, `mv`, `cp -p` (discussed), relative destination paths | Initially moved the simulated source log instead of copying; restored source pathname from the preserved file; later copied report successfully |
| Discovery and analysis | `find`, `grep -n`, `grep -c`, `head -n`, `tail -n`, `tail -f`, `wc -l`, pipes | Log search and inspection were demonstrated in output; other concepts assessed through guided study and answers |
| Incident documentation | `echo`, `>`, `>>`, `cat`, `wc -l` | Five-line report created and verified |
| Safe deletion and verification | `diff`, `rm -i`, `ls -la` | Compared report and backup without differences; confirmed interactive deletion of backup; original report remained present |

## Simulated incident

The learner created the following directory structure under the practice directory:

```text
incident-0001/
├── evidence/
│   └── application-backup.log
└── reports/
    └── incident-report.txt
```

The supplied output identified two simulated error lines: database connection failure on line 4 and connection timeout on line 6. The last line reported connection restoration. This is evidence of the simulated application's reported state, not independent connectivity validation.

### Sanitized report

```text
Incident ID: INC-0001
Total errors: 2
Observed issue: Database connection failure and timeout
Connection status: Restored according to the log
Root Cause: Undetermined
```

### Final report verification

From the reports directory, the learner copied the report, compared both files, counted its lines, removed only the backup with confirmation, and verified that the original remained:

```bash
cp incident-report.txt incident-report.bak
ls -la
diff --normal incident-report.txt incident-report.bak
wc -l incident-report.txt
rm -i incident-report.bak
ls -la
```

Observed: no differences printed by `diff`, five lines reported by `wc -l`, interactive deletion confirmed, and the original report remained listed. The report was not reopened after deletion.

## Troubleshooting and lessons learned

- Corrected absolute destination paths that accidentally referenced the filesystem root, inconsistent filenames and misspelled paths. Use `pwd`, `ls`, and shell tab completion to confirm the target.
- Retained the original simulated log file at the evidence path after mistakenly moving it; restored the source pathname by copying the evidence back and renaming the copy. The recreated source modification timestamp differed. The original-in-place preservation requirement was **not** met.
- For future incident work, copy rather than move the source, use `cp -p` where appropriate, and verify content and metadata before further action. A repeat preservation drill is recommended; forensic chain of custody was not established.
- Learned that `touch` updates timestamps rather than overwriting existing content, and that `cd -` toggles the previous working directory.
- Distinguished observed symptoms, reported recovery, and an unknown root cause. Avoid claiming a fix or cause without evidence.
- Used documentation (`man`, `--help`) and independent experiments to select commands.

## Acceptance and limitations

- [x] Demonstrated filesystem navigation and corrected misconceptions on retest.
- [x] Created the incident workspace and report.
- [x] Identified simulated error entries and reported recovery.
- [x] Verified report backup contents, line count and selective deletion.
- [x] Passed cumulative practical assessment under the training threshold.
- [ ] Repeat source-preservation drill without moving or recreating the original log (follow-up reinforcement).

The lab is complete with a documented evidence-preservation limitation, not a claim of forensic competence or production support experience. Detailed assessment scores, usernames, hostnames, raw machine metadata and private logs remain outside the public repository.
