# DevOps Progress Tracker

**Start date:** 2026-12-03 (Day 1) | **Planned finish:** 2027-03-02 (Day 90)
**Overall completion:** 2% (Day 2 of 90 done) | **Current day:** 2 complete, Day 3 next | **Status:** Day 2 closed

## Day log
| Day | Topics completed | Practical done | Understanding check | Struggled with | Interview prep | Revision |
|---|---|---|---|---|---|---|
| 1 | Concept 1 Linux/kernel ✅, Concept 2 Distros ✅, Concept 3 Shell ✅ | WSL2 Ubuntu 26.04.1 LTS verified, `uname`, `strace`, `os-release`, `$?`, `$PATH` | C1, C2, C3 passed (C3 after one correction round) | Chaining commands on one line (missed `;`), exit codes not always 1, case sensitivity (`$path` vs `$PATH`), what `$PATH` contains (WSL adds Windows dirs), LTS definition | Notes written; interview round done (about 7/10): OS definition wrongly said "runs at user side", missed case-sensitivity trap (`Docker` vs `docker`), exit-code/`set -e` cause not named | Revise D1 on Day 2 (OS vs kernel, case sensitivity, `$?`) |
| 2 | C1 One tree from `/` ✅, C2 `/etc` and `/var` ✅, C3 everything is a file, `/proc`, `/dev` ✅ | `ls -l /`, `cat`/`head`/`tail` on config and logs, `/proc/cpuinfo`, `/proc/meminfo`, `/dev/null` | All 3 passed after corrections | Absolute paths need leading `/` (wrote `etc/host`), `<name>` placeholders typed literally, `head` on a directory, `/var/logs`, `/proc/meminfo` is RAM not disk, still says "OS runs at user side"; asked for nginx to be explained before use | Notes written; interview round about 6.5/10: typo `tai` for `tail`, wrote `/var/logs` again, called `/proc` a "command", skipped `/dev/null`, unsure of config-vs-logs troubleshooting flow | D1 revisited, OS wording still weak |

## Phase completion
| Phase | Status | % |
|---|---|---|
| P1 Linux | In progress (Day 1) | 3 |
| P2 Bash | Not started | 0 |
| P3 Networking | Not started | 0 |
| P4 Git/GitHub | Not started | 0 |
| P5 AWS | Not started | 0 |
| P6 Docker | Not started | 0 |
| P7 Kubernetes | Not started | 0 |
| P8 Terraform | Not started | 0 |
| P9 CI/CD | Not started | 0 |
| P10 Monitoring | Not started | 0 |
| P11 DevSecOps/Governance | Not started | 0 |
| P12 Advanced/SRE | Not started | 0 |

## Projects
| # | Project | Status |
|---|---|---|
| 1–10 | See DEVOPS_90_DAY_ROADMAP.md section E | Not started |

## Weak areas (from weekly assessments)
- Not an assessment yet. Early flags: shell command syntax (separators), exit codes, `$PATH`.

## Pending tasks
- Day 3: Files & directories. Re-test: OS vs kernel sentence, absolute vs relative paths. Do not use unexplained tools (e.g. nginx) in questions before they are taught.

## Notes files
- DevOps_Interview_Notes/Linux/Linux_Notes.md (updated through Day 1)
