# 90-Day DevOps Roadmap (Windows 11 + WSL2 Ubuntu, 2 hrs/day, AWS budget ₹1,000/month)

**Time code "S"** = 45 min concept / 55 min hands-on / 10 min interview prep / 10 min revision. Other splits are written as `concept/hands-on/interview/revision`.
**Rhythm:** Days 1–6 of each week = new learning. Day 7 = weekly practical assessment + mock interview + weak-area revision. Week 13 has 6 days.

---

## A. Your background, and what it means for the plan

| Your strength | How I will use it |
|---|---|
| 2 yrs dev, C#/.NET, Node, Flutter | Sample apps for Docker, CI/CD, K8s are your own .NET/Node apps. You already understand builds, tests, APIs, config. |
| Git basics (assumed) | Week 5 is shorter than for a pure beginner, but rebase/cherry-pick/conflicts are still taught from scratch. |
| Windows + WSL2 | All Linux, Docker, kind, Terraform, kubectl run in WSL2. No paid VM needed. |

| Your gap | Consequence |
|---|---|
| Linux admin, networking, cloud, CI/CD | Taught from zero, in the order every later phase depends on. |
| Developer mindset ("it works on my machine") | I will train the ops mindset: logs, failure modes, least privilege, repeatability, cost awareness. |

**Realism check:** ₹7 LPA DevOps roles want Linux, Git, AWS (EC2/VPC/IAM/S3), Docker, Kubernetes basics, Terraform, CI/CD, monitoring, scripting. All 12 phases fit, but **Kubernetes and Terraform are taught at "job-ready junior" depth, not expert depth**. Days 91+ (optional) deepen them.

---

## B. Missing essentials I am adding

| Topic | Why | Where |
|---|---|---|
| **Ansible** (config management) | Appears in many JDs | D83 |
| **Nginx / web servers** | Every real deployment uses a reverse proxy | D13, D27, D47 |
| **YAML, JSON, `jq`, `curl`** | K8s, Actions, Compose, Terraform, APIs all use them | D4, D33, D54 |
| **Python (light)** | Scripting beyond Bash | Optional post-D90 |
| **Trivy / SonarQube concepts** | DevSecOps scanning | D55, D81 |
| **GitOps / ArgoCD (awareness)** | Modern K8s delivery | D76 |
| **ECR, ECS, EKS, RDS, Lambda (awareness only)** | Interviews ask; EKS and NAT cost too much to practise | D48 |
| **SSL/TLS & certificates** | Always asked | D26 |
| **Docs, README, architecture diagrams** | Portfolio quality | D89 |
| **Resume, LinkedIn, GitHub portfolio, mock interviews** | Gets you hired | D89–90 |

---

## C. AWS cost plan (₹1,000/month)

| Resource | Rule |
|---|---|
| EC2 | `t2.micro`/`t3.micro` only (Free Tier eligible for the first 12 months of a new account). **Terminate** after every lab. |
| EBS | Delete volumes and snapshots after labs. They charge even when EC2 is stopped. |
| Elastic IP | Release it immediately. Unattached or extra IPv4 addresses are billed. |
| S3 | Tiny files only. Empty and delete buckets. |
| **NAT Gateway** | **Theory only** (about ₹3,000+/month if left on). If ever created: build, observe, delete within 30 min. |
| **ALB** | One short lab (under 1 hr), deleted straight after. |
| EKS / RDS / big instances | **Not used.** Local K8s with kind/minikube instead. |
| Day 1 of AWS | Billing alarm at ₹200, AWS Budget at ₹800, MFA on root, never use root. |

Every AWS day contains: charged resources, safe config, cleanup commands, verification commands.

---

## D. Day-by-day plan

Columns: Day | Phase & tech | Topic | Concepts | Hands-on | Deliverable | Interview prep | Revise | Time

### Week 1: Linux Fundamentals I

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 1 | P1 Linux | What is Linux; WSL2 setup | Kernel vs shell vs userspace, distros, why servers run Linux | Verify WSL2 Ubuntu; `uname -a`, `whoami`, `pwd`, `man` | Working terminal + first notes file | What is the kernel? Ubuntu vs RHEL? Why Linux for servers? | – | S |
| 2 | P1 Linux | Filesystem hierarchy | `/`, `/etc`, `/var`, `/home`, `/proc`, `/opt`, everything-is-a-file | Walk each directory, read `/proc/cpuinfo` | Annotated FHS map | What is in `/etc`? `/var/log`? `/proc`? | D1 | S |
| 3 | P1 Linux | Files & directories | `ls cp mv rm mkdir touch find`, wildcards, hard vs soft links | Build a project tree, create links, `find` by size/time | Command cheatsheet | Hard vs symlink? Dangers of `rm -rf`? | D2 | S |
| 4 | P1 Linux | Text tools & pipes | `cat less head tail grep sort uniq cut wc awk sed`, `jq` intro, vim/nano | Analyse a sample access log: top IPs, errors | 5 log one-liners | Count unique IPs in a log? `grep` vs `awk`? | D3 | S |
| 5 | P1 Linux | Users, groups, permissions | `useradd`, `usermod`, `chmod`, `chown`, `umask`, `sudo`, setuid | Create team users, shared group directory | Permissions lab write-up | What does 755 mean? `su` vs `sudo`? | D4 | S |
| 6 | P1 Linux | Processes & signals | `ps top htop kill`, signals, `nice`, jobs, zombies, load average | Start, background, kill processes, trace signals | Process cheatsheet | Zombie vs orphan? `kill` vs `kill -9`? | D5 | S |
| 7 | **Assess** | **W1 assessment** | Linux basics | Timed practical (15 tasks) + mock interview | Score + weak list | Mixed | D1–6 | 20/70/20/10 |

### Week 2: Linux Fundamentals II + Server Admin

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 8 | P1 Linux | systemd & services | Units, targets, `systemctl`, enable vs start | Create a custom service unit | Working `.service` file | What is systemd? enable vs start? Service won't start: steps? | D6 | S |
| 9 | P1 Linux | Package management | `apt`, `dpkg`, repos, GPG keys, apt vs yum/dnf | Install, pin, remove, add a repo | Package cheatsheet | apt vs dpkg? What is a repo? | D8 | S |
| 10 | P1 Linux | Disk, memory, CPU | `df du free vmstat iostat lsblk mount fstab`, inodes, swap | Fill a disk, find culprit, inspect inodes | Resource-troubleshooting sheet | Disk full but `df` ok? What are inodes? High load, low CPU? | D9 | S |
| 11 | P1 Linux | SSH & remote access | Keys, `ssh-keygen`, `~/.ssh/config`, `scp`, `rsync`, hardening | SSH between WSL and a local container; key auth only | SSH config + hardening notes | How does key auth work? Disable password login? | D10 | S |
| 12 | P1 Linux | Logs & troubleshooting | `journalctl`, `/var/log`, `dmesg`, `logrotate`, `lsof`, `ss`, `strace` intro | Break and diagnose 3 failures | Troubleshooting playbook | Service down: how do you investigate? | D11 | S |
| 13 | P1 Linux | Server administration mini-lab | Nginx install, `ufw`, systemd-managed app | Run a .NET/Node app as a service behind Nginx | Documented server build | Walk me through setting up a server | D8–12 | 30/80/5/5 |
| 14 | **Assess** | **W2 assessment** | Linux admin | Broken-server challenge + mock interview | Score + weak list | Mixed | D7–13 | 20/70/20/10 |

### Week 3: Bash Scripting

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 15 | P2 Bash | Shell fundamentals & variables | Shebang, `$PATH`, env vars, quoting, `$()`, data types | First scripts, env var experiments | 3 small scripts | Shell vs bash? Single vs double quotes? | D14 | S |
| 16 | P2 Bash | Conditions & loops | `if`, `[[ ]]`, `case`, `for`, `while`, arrays | Backup-check and log-scan scripts | 2 scripts | `[ ]` vs `[[ ]]`? Loop over files safely? | D15 | S |
| 17 | P2 Bash | Functions, arguments, exit codes | `$1 $@ $#`, `getopts`, `$?`, return codes | Parameterised utility script | Reusable script | What is `$?`? Exit code 0 meaning? | D16 | S |
| 18 | P2 Bash | Files, pipes, redirection | `>`, `>>`, `2>&1`, `tee`, here-docs, `xargs`, process substitution | Log-processing pipeline | Pipeline script | `2>&1` meaning? `xargs` use? | D17 | S |
| 19 | P2 Bash | Cron & error handling | `crontab`, `set -euo pipefail`, `trap`, logging | Scheduled backup with error handling | Cron job running | Cron syntax? What does `set -e` do? | D18 | S |
| 20 | P2 Bash | **PROJECT 1: Server health-check** | CPU/mem/disk/service/port checks, alerts | Build `healthcheck.sh` + cron + log | Project 1 in GitHub-ready folder | Walk me through your script | D15–19 | 15/95/5/5 |
| 21 | **Assess** | **W3 assessment** | Bash | Write 3 scripts timed + mock interview | Score | Mixed | D15–20 | 20/70/20/10 |

### Week 4: Networking

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 22 | P3 Net | OSI & TCP/IP | 7 layers, encapsulation, what happens when you type a URL | Trace a request with `curl -v`, `traceroute` | Layer map | OSI vs TCP/IP? What happens on browser URL? | D21 | S |
| 23 | P3 Net | IP addressing & CIDR | IPv4, public/private, masks, CIDR | Calculate subnets by hand, `ip a`, `ip route` | 15 subnetting problems | /24 hosts? Private ranges? | D22 | S |
| 24 | P3 Net | Routing, NAT, subnetting practice | Default gateway, route table, SNAT/DNAT | Inspect routes; subnet a VPC plan | VPC IP plan (reused on AWS) | How does NAT work? What is a gateway? | D23 | S |
| 25 | P3 Net | DNS & DHCP | Record types, resolution chain, TTL, DHCP lease | `dig`, `nslookup`, `/etc/resolv.conf`, `/etc/hosts` | DNS lookup walkthrough | A vs CNAME? DNS resolution steps? Site unreachable: DNS or network? | D24 | S |
| 26 | P3 Net | TCP/UDP, ports, HTTP/HTTPS, TLS | 3-way handshake, status codes, certificates | `ss`, `nc`, `curl`, `openssl s_client` | Port & protocol sheet | TCP vs UDP? 502 vs 504? How does TLS work? | D25 | S |
| 27 | P3 Net | Firewalls, proxy, load balancing | iptables/ufw, forward vs reverse proxy, LB algorithms | Nginx reverse proxy + 2 backends, round-robin | Working LB lab | Reverse proxy vs LB? Firewall vs SG? | D26 | 40/65/5/10 |
| 28 | **Assess** | **W4 assessment + network troubleshooting** | Networking | "Site is down" scenarios, mock interview | Score | Mixed | D22–27 | 20/70/20/10 |

### Week 5: Git, GitHub, GitHub Actions

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 29 | P4 Git | Git architecture | Working dir, staging, repo, objects, commits | `init add commit log diff`, inspect `.git` | Notes | Git vs GitHub? What is staging? | D28 | S |
| 30 | P4 Git | Branching, merging, conflicts | Branch, fast-forward vs 3-way, conflict resolution | Create and resolve 3 conflicts | Conflict log | Merge conflict: how to fix? | D29 | S |
| 31 | P4 Git | Rebase, cherry-pick, stash, undo | `rebase`, `cherry-pick`, `reset`, `revert`, `reflog` | Rewrite history safely on a practice repo | Undo cheatsheet | merge vs rebase? reset vs revert? Recover deleted commit? | D30 | S |
| 32 | P4 Git | GitHub, PRs, strategies | Remotes, PRs, branch protection, GitFlow vs trunk-based | PR flow, protected `main`, review | Repo with protection | GitFlow vs trunk? | D31 | S |
| 33 | P4 Git | GitHub Actions basics | Workflow YAML, events, jobs, runners, secrets | First workflow: build and test your .NET/Node app | Green workflow | What is a runner? Where do secrets live? | D32 | S |
| 34 | P4 Git | **PROJECT 2: Actions pipeline** | Matrix, caching, artifacts, reusable steps | Pipeline: lint, test, build, upload artifact | Project 2 repo | Explain your pipeline stages | D33 | 15/95/5/5 |
| 35 | **Assess** | **W5 assessment** | Git + Actions | Fix broken repo and broken workflow + mock interview | Score | Mixed | D29–34 | 20/70/20/10 |

### Weeks 6–7: AWS

| D | Phase | Topic | Concepts | Hands-on (cost note) | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 36 | P5 AWS | Cloud fundamentals + safe account | IaaS/PaaS/SaaS, regions/AZs, shared responsibility | Account, MFA, billing alarm ₹200, Budget ₹800 (free) | Safe account | Region vs AZ? Shared responsibility? | D35 | S |
| 37 | P5 AWS | IAM | Users, groups, roles, policies, least privilege | Create admin-lite user, custom policy (free) | IAM design notes | User vs role? How does policy evaluation work? | D36 | S |
| 38 | P5 AWS | AWS CLI | Profiles, config, `--query`, `--output` | CLI with IAM user, assume a role (free) | CLI cheatsheet | Access keys vs roles? | D37 | S |
| 39 | P5 AWS | EC2, EBS & snapshots | Instance types, AMI, key pairs, SGs, EBS, snapshots | Launch `t3.micro`, attach/snapshot volume. **Charges: EC2, EBS, snapshot, IPv4** | Cleanup log | Stop vs terminate? Does stop stop charges? EBS vs instance store? | D38 | S |
| 40 | P5 AWS | EC2 hands-on | User data, SSH, Nginx, SG rules | Deploy Nginx via user data; then terminate, delete volumes, release IPs | Verified-clean account | SG stateful meaning? Can't SSH: why? | D39 | S |
| 41 | P5 AWS | S3 | Buckets, policies, versioning, lifecycle, static hosting | Host a static site; lock down public access. Delete bucket after | Bucket policy file | S3 consistency/storage classes? Make a bucket private? | D40 | S |
| 42 | **Assess** | **W6 assessment + cost review** | IAM, EC2, S3 | Build-from-scratch task + Cost Explorer check | Score + bill check | Mixed | D36–41 | 20/70/20/10 |
| 43 | P5 AWS | VPC, subnets, route tables, IGW | Public vs private subnets, CIDR plan | Custom VPC from your D24 plan (VPC is free) | VPC diagram | What makes a subnet public? | D42 | S |
| 44 | P5 AWS | VPC lab, SG vs NACL, NAT | Stateful vs stateless, NAT GW role | Public + private subnets, SG/NACL tests. **NAT = theory only** | Lab report | SG vs NACL? Why NAT GW? | D43 | 35/65/10/10 |
| 45 | P5 AWS | Load balancers & Auto Scaling | ALB/NLB, target groups, launch templates, ASG | Short ALB + ASG lab (under 1 hr; **ALB charges**), delete immediately | Cleanup proof | ALB vs NLB? Scale-out triggers? | D44 | S |
| 46 | P5 AWS | Route 53, CloudWatch, CloudTrail | Hosted zones, metrics, alarms, audit trail | CloudWatch alarm on EC2 CPU; CloudTrail event search | Alarm + trail notes | CloudWatch vs CloudTrail? | D45 | S |
| 47 | P5 AWS | **PROJECT 4: Deploy app on AWS** | EC2 + Nginx + app + SG + CloudWatch | Deploy your .NET/Node app end-to-end, then tear down | Project 4 write-up + diagram | Walk through the architecture | D40–46 | 15/95/5/5 |
| 48 | P5 AWS | Cost governance + service awareness | Budgets, tags, Cost Explorer; ECR, ECS, EKS, RDS, Lambda overview | Tag policy, budget actions review | Cost checklist | How do you cut AWS cost? | D47 | S |
| 49 | **Assess** | **W7 assessment** | AWS | Architecture design + CLI tasks + mock interview | Score | Mixed | D43–48 | 20/70/20/10 |

### Week 8: Docker

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 50 | P6 Docker | Containers vs VMs; architecture | Namespaces, cgroups, daemon, runtime, images/layers | Install Docker (Desktop/WSL2), `hello-world` | Working Docker | Container vs VM? How does isolation work? | D49 | S |
| 51 | P6 Docker | Images & containers | `run ps exec logs stop rm`, `pull`, tags | Run Nginx, Redis, inspect, exec in | Command cheatsheet | Image vs container? `CMD` vs `ENTRYPOINT` (preview) | D50 | S |
| 52 | P6 Docker | Dockerfile | `FROM RUN COPY CMD`, layer caching, `.dockerignore` | Dockerize a Node/.NET API | Working Dockerfile | Why layer order matters? COPY vs ADD? | D51 | S |
| 53 | P6 Docker | Volumes & networking | Bind vs named volumes, bridge network, DNS between containers | App + DB with persistent volume | Data-survives-restart proof | Volume vs bind mount? How do containers talk? | D52 | S |
| 54 | P6 Docker | Docker Compose | Services, networks, env files, healthchecks | App + DB + cache via Compose | `compose.yaml` | Compose vs K8s? depends_on gotcha? | D53 | S |
| 55 | P6 Docker | Multi-stage, registries, security, troubleshooting | Image size, non-root user, Docker Hub, ECR, Trivy scan | Multi-stage .NET build, scan, push to Docker Hub | Slim secure image | How reduce image size? Container keeps exiting: why? | D54 | S |
| 56 | **Assess** | **PROJECT 3: Dockerize app + W8 assessment** | Docker | Full Dockerize with Compose, scan, push; mock interview | Project 3 + score | Mixed | D50–55 | 10/90/10/10 |

### Weeks 9–10: Kubernetes (local only)

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 57 | P7 K8s | Orchestration & architecture | API server, etcd, scheduler, kubelet, kube-proxy | Create `kind` cluster, `kubectl` basics | Running cluster | Control plane components? What does the scheduler do? | D56 | S |
| 58 | P7 K8s | Pods | Pod spec, lifecycle, multi-container, `describe`, `logs` | Create pods via YAML, break and read events | Pod YAML set | Pod vs container? Pod stuck Pending: why? | D57 | S |
| 59 | P7 K8s | Deployments & ReplicaSets | Rolling update, rollback, scaling | Deploy, scale, update image, rollback | Deployment YAML | Deployment vs ReplicaSet? Rollback steps? | D58 | S |
| 60 | P7 K8s | Services | ClusterIP, NodePort, LoadBalancer, DNS, endpoints | Expose app 3 ways | Service YAMLs | ClusterIP vs NodePort? Service has no endpoints: why? | D59 | S |
| 61 | P7 K8s | ConfigMaps, Secrets, namespaces | Env injection, base64 ≠ encryption, quotas | Externalise app config | Config YAMLs | Secret safety? ConfigMap update behaviour? | D60 | S |
| 62 | P7 K8s | PV/PVC, Ingress | StorageClass, access modes, ingress controller | Persistent DB + Nginx ingress with host rules | Working ingress | PV vs PVC? Ingress vs LB service? | D61 | S |
| 63 | **Assess** | **W9 assessment** | K8s core | Deploy-and-fix challenge + mock interview | Score | Mixed | D57–62 | 20/70/20/10 |
| 64 | P7 K8s | Helm, probes, resources, HPA | Charts, values, liveness/readiness, requests/limits | Helm install, probes, HPA via metrics-server | Chart + probes | Liveness vs readiness? Request vs limit? | D63 | S |
| 65 | P7 K8s | Troubleshooting & security | CrashLoopBackOff, ImagePullBackOff, OOMKilled, RBAC, SecurityContext | 5 broken manifests to fix | Troubleshooting flowchart | Pod CrashLoopBackOff: steps? RBAC basics? | D64 | 30/75/5/10 |
| 66 | P7 K8s | **PROJECT 6: App on Kubernetes** | Deployment + Service + Ingress + config + probes | Deploy your Dockerized app via Helm on kind | Project 6 repo | Explain your manifests | D57–65 | 10/100/5/5 |

### Weeks 10–11: Terraform + CI/CD

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 67 | P8 IaC | IaC & Terraform architecture | Declarative IaC, providers, plan/apply, HCL | Install, first resource with `local` provider | Init/plan/apply log | IaC benefits? Terraform vs CloudFormation? | D66 | S |
| 68 | P8 IaC | Resources, variables, outputs, data | `variable`, `output`, `data`, `locals`, `tfvars` | Parameterise an AWS S3 + SG config | Clean module-ready code | variable vs local? data vs resource? | D67 | S |
| 69 | P8 IaC | State & remote backend | State file, locking, S3 backend (+ locking), drift | Move state to S3 backend, import a resource | State notes | What is state? Lost state: recovery? | D68 | S |
| 70 | **Assess** | **W10 assessment** | K8s advanced + Terraform | Mixed practical + mock interview | Score | Mixed | D64–69 | 20/70/20/10 |
| 71 | P8 IaC | Modules & workspaces | Module inputs/outputs, reuse, workspaces, best practices | Build a VPC module, use two workspaces | Reusable module | Module vs workspace? Workspace vs separate state? | D69 | S |
| 72 | P8 IaC | Terraform with AWS | VPC, SG, EC2 provisioning, `destroy` | Provision VPC + EC2 (**small EC2 cost**), destroy | Infra code | Plan shows destroy: what do you do? | D71 | S |
| 73 | P8 IaC | **PROJECT 5: Terraform AWS infra** | VPC, subnets, SG, EC2, S3 backend | Full stack with variables/outputs; destroy and verify | Project 5 repo | Walk through your Terraform layout | D67–72 | 10/100/5/5 |
| 74 | P9 CI/CD | CI/CD concepts & Jenkins | Pipeline stages, agents, Jenkinsfile | Run Jenkins in Docker, first job | Running Jenkins | CI vs CD vs Continuous Deployment? | D73 | S |
| 75 | P9 CI/CD | Declarative pipelines | Stages, credentials, post, parallel | Pipeline: build, test, Docker build | Jenkinsfile | Declarative vs scripted? Secrets in Jenkins? | D74 | S |
| 76 | P9 CI/CD | Deploy automation + GitOps awareness | Docker push, SSH deploy, kubectl deploy, ArgoCD concept | Actions → push image → deploy to kind / EC2 | Deployment workflow | Push vs pull deployment? Rollback strategy? | D75 | S |
| 77 | **Assess** | **PROJECT 7: Full CI/CD + W11 assessment** | CI/CD | Complete pipeline code to running app; mock interview | Project 7 + score | Mixed | D74–76 | 10/90/10/10 |

### Weeks 12–13: Monitoring, Security, Advanced, Final

| D | Phase | Topic | Concepts | Hands-on | Deliverable | Interview Qs | Rev | Time |
|---|---|---|---|---|---|---|---|---|
| 78 | P10 Mon | Monitoring vs observability; Prometheus | Metrics/logs/traces, scrape model, PromQL | Run Prometheus; scrape node_exporter | Working targets | Monitoring vs observability? Pull vs push? | D77 | S |
| 79 | P10 Mon | Grafana & Alertmanager | Dashboards, alert rules, routing | Dashboard + alert for CPU/disk | Dashboard JSON | Four golden signals? Alert fatigue? | D78 | S |
| 80 | P10 Mon | **PROJECT 8: Monitoring stack** | Compose/Helm stack, CloudWatch, centralised logs (Loki or ELK-lite) | Monitor your app + host with alerts | Project 8 repo | How would you debug latency spike? | D78–79 | 10/100/5/5 |
| 81 | P11 Sec | DevSecOps | Least privilege, secrets (Vault/SSM/GitHub secrets), Trivy, SAST, pipeline security | Add Trivy + secret scan to your pipeline | Secured pipeline | Where do secrets live? Shift-left? | D80 | S |
| 82 | P11 Gov | **PROJECT 9: Security & cost governance** | Backups/DR, IAM review, tagging, Budgets, AWS Config, audit logs | Audit your account; write policy + checklist | Project 9 report | RTO vs RPO? How enforce tags? | D81 | 20/85/5/10 |
| 83 | P11 Ansible | Ansible basics | Inventory, playbooks, idempotency | Configure local containers/WSL with a playbook | Playbook | Ansible vs Terraform? Idempotent meaning? | D82 | S |
| 84 | **Assess** | **W12 assessment** | Monitoring + Security + Ansible | Practical + mock interview | Score | Mixed | D78–83 | 20/70/20/10 |
| 85 | P12 Adv | HA, scalability, deployments | Fault tolerance, blue-green, canary, DR patterns | Blue-green on K8s with two Deployments | Strategy diagram | Blue-green vs canary? Design a highly available web app | D84 | S |
| 86 | P12 SRE | SRE, incidents, production troubleshooting | SLI/SLO/SLA, error budget, postmortems, runbooks | Simulated outage + blameless postmortem | Postmortem doc | Production is down: first 10 minutes? | D85 | S |
| 87 | **FINAL** | **PROJECT 10 (1/3): Infra + CI** | Terraform VPC/EC2, Docker image, Actions | Build and push image, provision infra | Infra + CI done | Explain trade-offs | D73,D77 | 10/100/5/5 |
| 88 | **FINAL** | **PROJECT 10 (2/3): Deploy + monitor** | K8s deploy (kind), Prometheus/Grafana | Deploy, add dashboards/alerts | Running system | Defend your decisions | D66,D80 | 10/100/5/5 |
| 89 | **FINAL** | **PROJECT 10 (3/3): Docs + portfolio** | README, architecture diagram, resume, LinkedIn | Polish repo, tear down AWS, update resume | Portfolio ready | "Tell me about your project" | all | 10/80/20/10 |
| 90 | **FINAL** | **Final mock interview + gap review** | Full-stack interview, system design | 90-min mock, scorecard, next-30-day plan | Final report | Mixed | all | 0/60/50/10 |

---

## E. Milestone projects

| # | Project | Day | Skills proven |
|---|---|---|---|
| 1 | Server health-check (Bash + cron) | D20 | Linux, Bash |
| 2 | GitHub Actions pipeline | D34 | Git, CI |
| 3 | Dockerize app | D56 | Docker, Compose |
| 4 | Deploy app on AWS | D47 | EC2, VPC, SG, CloudWatch |
| 5 | AWS infra with Terraform | D73 | IaC, state, modules |
| 6 | Kubernetes deployment | D66 | K8s, Helm, probes |
| 7 | Full CI/CD pipeline | D77 | Actions/Jenkins, deploy |
| 8 | Prometheus + Grafana | D80 | Monitoring |
| 9 | Security + cost governance | D82 | DevSecOps, FinOps |
| 10 | End-to-end final project | D87–89 | Everything |

---

## F. Notes & progress system

**Notes:** `DevOps_Interview_Notes/` with one subfolder per technology. After every completed topic (practical done + understanding check passed) I update that topic's file with: 1–2 line definitions, key commands + syntax, config concepts, comparisons, common mistakes, short-answer interview Qs, troubleshooting commands. Target: whole technology revisable in 15–30 minutes. Files are kept concise, never tutorial-length.

**Progress tracker:** `PROGRESS_TRACKER.md`, updated at the end of every day: day done, topics, practicals, struggles, interview status, revision status, pending tasks, overall %. A topic is marked **Complete** only after practical + understanding check. Weekly assessments feed a weak-area list, which I schedule into the "Revise" slots.

**Daily loop:** I teach one concept → you do the exercise → you answer check questions → I correct → notes update → tracker update → next concept.

**Adjustments:** If you fall behind, I'll compress revision days, never skip fundamentals. If a topic needs more time, I'll extend it and push the schedule rather than rush.
