# RESUME HERE: handoff for a new Claude chat

> If you are a new Claude session reading this: you are continuing an in-progress 90-day DevOps mentoring course. Read this file first, then `MASTER_PROMPT.md` (the learner's full instructions, which still apply), then `PROGRESS_TRACKER.md`, then the Day row you are on in `DEVOPS_90_DAY_ROADMAP.md`. Do **not** regenerate the roadmap. It already exists and was approved.

## 1. How to resume in a new chat (copy-paste this as the first message)

```
I am continuing a DevOps mentoring course. My repo (or folder) has these files:
RESUME_HERE.md, MASTER_PROMPT.md, PROGRESS_TRACKER.md, DEVOPS_90_DAY_ROADMAP.md,
DevOps_Interview_Notes/. Read them in that order. The roadmap is already approved.
Continue from "Next step" in RESUME_HERE.md and follow all teaching rules in
MASTER_PROMPT.md. Save notes and tracker updates into this repo's files.
```

If files are not available locally: `git clone <your repo URL>`, open that folder in Claude Code, then paste the message above.

## 2. Current state (update at the end of every day)

| Item | Value |
|---|---|
| Start date | 2026-12-03 (this is Day 1). Day 90 = 2027-03-02 |
| Days completed | **Day 1, Day 2, Day 3** |
| Next step | **Day 4: Text tools and pipes** (`cat less head tail grep sort uniq cut wc awk sed`, pipes intro, vim/nano; hands-on: analyse a sample access log). First 10 minutes: revise weak spots (below) |
| Roadmap status | Approved by learner ("Start Day 1") |
| Notes written | `DevOps_Interview_Notes/Linux/Linux_Notes.md` (through Day 1) |

**Day 1 covered:** (1) Linux = kernel, system calls; (2) distros, Debian vs Red Hat family, `apt` vs `dnf`, LTS; (3) the shell, command/option/argument, `$PATH`, exit codes `$?`, case sensitivity.
**Day 1 result:** all 3 concepts passed; interview round about 7/10.
**Day 2 covered:** (1) one tree from `/`, absolute vs relative paths, top-level directories; (2) `/etc` (config) vs `/var` (logs, data); (3) everything is a file, `/proc`, `/dev/null`. **Result:** all 3 passed after corrections; interview round about 6.5/10.
**Day 3 covered:** (1) navigate and create (`cd`, `ls -lahR`, `mkdir -p`, `touch`); (2) `cp`/`mv`/`rm` and safe deleting; (3) wildcards (shell expands them) and `find`; (4) hard vs soft links, inodes. **Result:** all 4 passed after corrections; interview round about 9/10.
**Weak spots to revise (Days 1-3):**
- OS vs kernel wording (said "OS runs at user side"; correct = OS is kernel + tools + shell).
- Case sensitivity (missed the `Docker` vs `docker` trap; typed `$path` instead of `$PATH`).
- Run commands on separate lines or with `;` (typed `ls /x echo $?` on one line).
- `$PATH` directories: Linux dirs are `/usr/bin` etc. `/mnt/c/...` entries are Windows folders added by WSL.
- Exit codes: `0` success, non-zero failure, and the number differs by program (`ls` gives 2).
- Day 2: absolute path must start with `/` (wrote `etc/host`); `/var/log` not `/var/logs` (wrote it 3 times); typed `<name>` placeholders literally; `head`/`tail` need a file, not a directory; `/proc` is a virtual directory, not a command; `/proc/meminfo` is RAM, not disk; exact command typing (`tai` vs `tail`). Troubleshooting flow (config in `/etc`, logs in `/var/log`, newest at the end) needs one more practice round.
- Day 3: starts in `/mnt/c` instead of `~` (Permission denied); `ls -r` vs `ls -R`; `mkdir -p` parent order; `mv source destination` order; check the prompt/directory before creating files. Often skips parts of checks, so ask for outputs and re-ask missing items.

## 3. Learner profile

- Software developer, about 2 years of experience (Flutter, C#/.NET backend, basic Node.js). Beginner in DevOps.
- Windows 11 + WSL2 Ubuntu (26.04.1 LTS, kernel 6.18.x). 2 hours/day. Target 90 days. Goal: DevOps Engineer job, at least ₹7 LPA in India.
- AWS budget: strictly ₹1,000/month. Prefer free/local tools (kind/minikube, Docker, Terraform). Never create expensive resources. Every AWS lab needs: charged resources listed, cleanup commands, verification of deletion.
- Asked (Day 2) that tools not yet taught (e.g. nginx) must not appear in questions before they are explained. Do not repeat this. Prefers fewer, simpler questions per concept.
- Writes in informal English with typos; understands concepts reasonably but needs prompting to complete every check question. Pasting real terminal output works well.

## 4. Teaching rules (condensed from MASTER_PROMPT.md)

1. Teach **one concept at a time**, simple English, analogy, why companies use it, how it works internally, commands with purpose and expected output.
2. Give exercises, **let the learner try first**, then evaluate and correct. Do not give answers to exercises up front.
3. Ask 3–4 understanding questions after each concept. **Do not move on until they are answered.** If the learner asks to skip, politely hold the line.
4. Never mark a topic complete without practical work + a passed understanding check.
5. Each day ends with an interview round (beginner, intermediate, scenario, production, command-based) and a short notes update.
6. Notes in `DevOps_Interview_Notes/<Tech>/` must be **very concise** (definitions, commands, comparisons, mistakes, short Q&A, troubleshooting). Revisable in 15–30 minutes per technology.
7. Update `PROGRESS_TRACKER.md` after every day. Weekly assessment on every 7th day.
8. Be practical and honest. Point out mistakes directly. Connect topics to production scenarios.

## 5. Rhythm that worked on Day 1

Concept → exercise on own machine → learner pastes output → evaluate (table with ✅/⚠️/❌) → correct → next concept → notes + tracker → interview round.

## 6. Repo map

| File | Purpose |
|---|---|
| `RESUME_HERE.md` | This handoff. Update "Current state" daily |
| `MASTER_PROMPT.md` | Learner's original, full instructions |
| `DEVOPS_90_DAY_ROADMAP.md` | Approved 90-day plan, day-by-day tables, projects, AWS cost plan |
| `PROGRESS_TRACKER.md` | Day log, phase %, weak areas, pending tasks |
| `DevOps_Interview_Notes/` | Short revision notes per technology |

## 7. Daily end-of-day routine (for the mentor and learner)

1. Update notes file(s) for the topics completed.
2. Update `PROGRESS_TRACKER.md` and the **Current state** section above.
3. Commit and push:
   ```bash
   git add -A
   git commit -m "Day N complete: <topic>"
   git push
   ```
4. If the schedule slips, continue from the **next incomplete day**, not the calendar date. Adjust the finish date in the tracker.

## 8. If the GitHub account is lost or changed

Everything needed is in this repo. Clone or copy it into any new account's repo (or just keep the folder), then use the prompt in section 1. Keep a second copy (zip on another drive or cloud storage) every week, since a lost account loses the repo too.
