# SOC Lab — Setup & Exercise Guide

[← Project overview](README.md)

Build a monitored Ubuntu VM, reproduce the five investigations, capture fresh evidence, and extend the lab with new tasks.

**Reference environment:** Windows host, VirtualBox, Ubuntu Desktop 24.04 LTS, and Elastic Cloud. This is a reproduction plan; it is not a record of the original screenshots' environment or a claim that these steps have been tested end to end on your machine.

## Contents

- [1. Install the tools](#1-install-the-tools)
- [2. Create the Ubuntu VM](#2-create-the-ubuntu-vm)
- [3. Prepare Ubuntu](#3-prepare-ubuntu)
- [4. Set up Elastic Cloud](#4-set-up-elastic-cloud)
- [5. Connect Elastic Agent](#5-connect-elastic-agent)
- [6. Verify ingestion](#6-verify-ingestion)
- [7. Prepare evidence and a test account](#7-prepare-evidence-and-a-test-account)
- [8. Incident 01 — Failures followed by success](#8-incident-01--failures-followed-by-success)
- [9. Incident 02 — Privileged session](#9-incident-02--privileged-session)
- [10. Incident 03 — Failures without success](#10-incident-03--failures-without-success)
- [11. Incident 04 — Account creation](#11-incident-04--account-creation)
- [12. Incident 05 — SSH failures](#12-incident-05--ssh-failures)
- [13. Create and test alert rules](#13-create-and-test-alert-rules)
- [14. Refresh screenshots and reports](#14-refresh-screenshots-and-reports)
- [15. Add more tasks](#15-add-more-tasks)
- [16. Publish to GitHub](#16-publish-to-github)
- [17. Cleanup and return later](#17-cleanup-and-return-later)
- [Troubleshooting](#troubleshooting)

## 1. Install the tools

| Tool | Where | Purpose |
| --- | --- | --- |
| [VirtualBox](https://www.virtualbox.org/) | Windows | Run Ubuntu in a VM |
| [Ubuntu Desktop 24.04 LTS ISO](https://releases.ubuntu.com/24.04/) | Download on Windows | Install the guest operating system |
| Browser | Windows | Open Kibana and GitHub |
| [VS Code](https://code.visualstudio.com/) | Windows | Edit Markdown and preview reports |
| [Git for Windows](https://git-scm.com/downloads/win) | Windows | Commit and push evidence |
| Snipping Tool | Included with Windows | Capture Kibana screenshots |
| Elastic Agent | Ubuntu, in step 5 | Collect logs |

```text
Windows browser → Elastic Cloud / Kibana
                         ↑
                Elastic Agent + System integration
                         ↑
                Ubuntu VM authentication logs
```

This route uses cloud-hosted Elasticsearch and Kibana. You do not need Kali Linux, Docker Desktop, or a separate Filebeat installation for these exercises.

## 2. Create the Ubuntu VM

Suggested allocations, not minimum requirements:

| Setting | Value |
| --- | --- |
| Name | `soc-lab-ubuntu` |
| RAM | 6 GB if Windows has at least 16 GB total |
| CPUs | 2 virtual CPUs |
| Disk | 50 GB, dynamically allocated |
| Network | NAT, without port forwarding |
| ISO | Ubuntu Desktop 24.04 LTS |

Leave enough memory for Windows. With only 8 GB total, this desktop lab may be slow. Hardware virtualization must be enabled if VirtualBox requires it.

1. In VirtualBox, select **New**, name the VM, and select the ISO.
2. Choose manual installation or **Skip Unattended Installation** if offered.
3. Assign memory, CPUs, and the virtual disk.
4. Start the VM and select **Install Ubuntu**.
5. Create a normal account such as `analyst` and finish installation.
6. Restart and remove the ISO from the virtual drive if the installer starts again.

An **Erase disk** choice inside the VM should refer to its virtual disk. Verify you are working in the VM before proceeding. See the [Ubuntu installation instructions](https://ubuntu.com/desktop/docs/en/24.04/tutorial/install-ubuntu-desktop/) for installer details.

**Checkpoint:** Ubuntu boots, your account works, and websites load. NAT allows outbound connections to Elastic Cloud without exposing SSH through port forwarding.

## 3. Prepare Ubuntu

> Run Linux commands in the **Ubuntu terminal**, not Windows PowerShell. Use a disposable lab VM and keep exercise accounts separate from everyday accounts.

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y rsyslog curl ca-certificates openssh-client
sudo systemctl enable --now rsyslog
sudo hostnamectl set-hostname soc-lab-ubuntu
sudo timedatectl set-ntp true
```

Check the environment and generate an event:

```bash
hostname
whoami
cat /etc/os-release
timedatectl
sudo -k
sudo whoami
sudo tail -n 20 /var/log/auth.log
```

`sudo whoami` should print `root`. Look for recent sudo messages in the log. If the file is absent:

```bash
sudo systemctl status rsyslog --no-pager
sudo journalctl -n 30 --no-pager
```

This guide uses file-based collection. If your system uses journal-only logging, configure a compatible journald input or fix file logging before continuing.

Shut down Ubuntu, take a VirtualBox snapshot named `01-clean-ubuntu`, and start it again.

## 4. Set up Elastic Cloud

Reuse a working deployment if you already have one. Otherwise, sign in to [Elastic Cloud](https://cloud.elastic.co/), create an Elastic Security project named `soc-lab`, select a region, and open its Security interface. Bookmark the project URL.

Review costs and trial terms before creating resources. See the [Elastic Security setup guide](https://www.elastic.co/docs/solutions/security/get-started) for managed and self-managed alternatives. This guide follows the managed route; it does not provision a local stack.

Record the deployment type, Elastic version if shown, Ubuntu version, hostname, and configuration date. Keep passwords and enrollment tokens out of GitHub.

## 5. Connect Elastic Agent

1. Find **Integrations** and add **System**.
2. Create an agent policy named `soc-lab-ubuntu-policy`.
3. Enable authentication and syslog collection. Check paths covering `/var/log/auth.log*` and `/var/log/syslog*`.
4. Use **Add agent** in Fleet or the integration setup flow.
5. Select Linux and the VM's architecture, then run the generated installation command **on Ubuntu**.

Use the generated command so the agent version, endpoint, and token match your environment. Menu names can vary. Consult the [System integration reference](https://www.elastic.co/docs/reference/integrations/system) and [agent installation guide](https://www.elastic.co/docs/reference/fleet/install-fleet-managed-elastic-agent).

```bash
sudo elastic-agent status
sudo systemctl status elastic-agent --no-pager
```

**Checkpoint:** Fleet shows a healthy agent with the correct policy. Avoid collecting the same files through both Filebeat and Elastic Agent. Older reports mention Filebeat; record Elastic Agent as the collection method for this reproduction.

For a self-managed alternative, configure Fleet Server and reachable output addresses first. A VM's `localhost` refers to that VM, not the Windows host.

## 6. Verify ingestion

Generate activity on Ubuntu:

```bash
sudo -k
sudo whoami
```

In Kibana **Discover**:

1. Select a data view covering `logs-*`, with time field `@timestamp`. Existing Filebeat deployments may use `filebeat-*` instead.
2. Select **KQL** and **Last 15 minutes**.
3. Search `event.dataset : "system.auth"`.
4. Inspect a recent event from your host, then narrow the query:

```kql
event.dataset : "system.auth" AND process.name : "sudo"
```

Useful columns: `@timestamp`, `host.name`, `process.name`, `user.name`, `event.outcome`, `source.ip`, and `message`. Fields vary by event; expand a document to inspect what is populated.

Set Kibana's display timezone to UTC if possible. Use `date -u` when recording exercise times.

**Checkpoint:** find your own recent Ubuntu events before continuing.

## 7. Prepare evidence and a test account

For every exercise:

1. Record start and end times with `date -u`.
2. Run the actions in a separate time window.
3. In Kibana, set an absolute range around those times and filter to your host.
4. Capture a list or timeline and an expanded event.
5. Keep the query and time range visible, with readable messages.
6. Record counts and outcomes actually observed.

Save evidence in `screenshots/YYYY-MM-DD/`, replacing the placeholder with the capture date. Keep secrets out of screenshots.

Check the test username:

```bash
getent passwd soclab-demo
```

If it exists, choose another unused name and substitute it throughout. Otherwise:

```bash
sudo useradd --create-home --shell /bin/bash soclab-demo
sudo passwd soclab-demo
```

Choose a temporary lab password. The account does not need sudo privileges. Its creation is preparation, separate from Incident 04.

## 8. Incident 01 — Failures followed by success

[Existing report](incidents/incident-01-bruteforce-detection/README.md)

From your normal, non-root account:

```bash
date -u
su - soclab-demo
```

Enter a wrong password. Repeat the command manually several times, respecting any configured lockout policy. Run it again with the correct password. Inside the successful session:

```bash
whoami
date -u
exit
```

Search:

```kql
event.dataset : "system.auth" AND process.name : "su"
```

Capture `incident-01-su-activity-timeline.png` and `incident-01-su-success.png`. Inspect failure and session-open messages.

Update the report with your actual account, timestamps, failure count, and sequence. Do not retain the old claim of more than ten failures in approximately thirty seconds unless your new evidence supports it. A later successful session alone does not prove credential theft; this is a controlled simulation.

## 9. Incident 02 — Privileged session

[Existing report](incidents/incident-02-privilege-escalation/README.md)

```bash
date -u
sudo -k
sudo -i
```

Inside the root shell:

```bash
whoami
id
exit
```

Search:

```kql
event.dataset : "system.auth" AND process.name : "sudo"
```

Find root session-open and session-close messages. Capture:

- `incident-02-sudo-activity.png`
- `incident-02-root-session-open.png`
- `incident-02-root-session-closed.png`

Document the initiating account and authorization context. This demonstrates monitoring of planned administrative activity, not exploitation of a vulnerability.

## 10. Incident 03 — Failures without success

[Existing report](incidents/incident-03-su-bruteforce/README.md)

In a new time window:

```bash
date -u
su - soclab-demo
```

Enter a wrong password and repeat manually a few times. Stop without logging in successfully during this exercise.

```kql
event.dataset : "system.auth"
AND process.name : "su"
AND message : ("FAILED" OR "authentication failure")
```

Capture `incident-03-bruteforce-timeline.png` and `incident-03-bruteforce-event.png`.

Also inspect all `su` events in the window before reporting that no success was observed. A failures-only filter cannot establish that.

## 11. Incident 04 — Account creation

[Existing report](incidents/incident-04-unauthorized-user-creation/README.md)

Check `getent passwd soclab-persist`. If unused:

```bash
date -u
sudo useradd --create-home --shell /bin/bash soclab-persist
getent passwd soclab-persist
```

No password is needed for this exercise.

```kql
event.dataset : "system.auth" AND process.name : "useradd"
```

Inspect the created account in the message and available target-user fields. Capture `incident-04-user-created-event.png` and `incident-04-user-created-log.png`.

Record the account and time. The event shows account creation; authorization requires context. After capturing evidence, remove only the account created for this exercise:

```bash
sudo userdel --remove soclab-persist
```

## 12. Incident 05 — SSH failures

[Existing report](incidents/incident-05-ssh-bruteforce/README.md)

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
date -u
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no soclab-demo@127.0.0.1
```

Before accepting a first-connection host key, compare its fingerprint with the matching server key. For ED25519:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Enter a wrong password and stop with `Ctrl+C`. Repeat manually if needed. This requires password authentication to be permitted. If disabled, skip the exercise or use a separate VM configured for password-login testing; no password prompt is not a failed password attempt. Keep the VM on NAT without port forwarding.

```kql
event.dataset : "system.auth"
AND process.name : "sshd"
AND message : ("authentication failure" OR "Failed password" OR "Invalid user")
```

Capture `incident-05-ssh-bruteforce-event.png` and `incident-05-ssh-bruteforce-timeline.png`. Inspect all `sshd` events in the window when checking for success. The source `127.0.0.1` means the attempts originated on the same VM.

## 13. Create and test alert rules

KQL filters events; it does not count failures or create alerts by itself. The files in `detections/` are notes, not importable rule exports.

| Rule | Type | Initial approach |
| --- | --- | --- |
| Repeated su failures | Threshold | Group by host and verified target-account field |
| Root session opened | Custom query | Match sudo root session-open events |
| Account creation | Custom query | Match useradd events |
| Repeated SSH failures | Threshold | Group by host, source address, and target account where populated |

Follow the [rule creation instructions](https://www.elastic.co/docs/solutions/security/detect-and-alert/using-the-rule-ui). Configure index patterns, schedule, additional look-back, threshold, grouping, and severity explicitly.

Start with a small test count, such as three matching events over a few minutes. The original local brute-force proposal is more than five failures in one minute: six matching events in a one-minute window. Verify field meanings first; `user.name` may be an initiating user rather than the target. Missing grouping fields can prevent expected matches.

For each rule, enable it, generate fresh activity, confirm an alert, inspect execution history, and capture evidence. Record final settings in `detections/` and export the tested rule if available. Scheduling, ingestion delay, and overlapping windows affect results.

## 14. Refresh screenshots and reports

Use dated folders so new evidence remains distinguishable from historical captures:

```text
screenshots/
└── YYYY-MM-DD/
    ├── incident-01-su-activity-timeline.png
    ├── incident-01-su-success.png
    └── ...
```

In an incident README, replace its image path with the actual dated path:

```markdown
![Authentication timeline](../../screenshots/YYYY-MM-DD/incident-01-su-activity-timeline.png)
```

Update the root README's example image too. Review all image links in VS Code's Markdown preview.

Update each report's date, timezone, host, accounts, query, counts, outcome, collection method, analysis, and severity. Distinguish actions performed from recommended responses. Include an environment note:

```text
Environment: Ubuntu 24.04 LTS VM
Collection: Elastic Agent, System integration
Scenario: Controlled simulation
Evidence captured: YYYY-MM-DD
Timezone: UTC
```

Suggested report structure: summary, data source, query and rule settings, evidence, timeline, analysis, severity, response, and lessons learned. Keep conclusions tied to the new evidence.

## 15. Add more tasks

| Task | Action | Learning goal |
| --- | --- | --- |
| Incident 06: successful SSH | Log in successfully to the test account over localhost, then exit | Compare success and failure events |
| Incident 07: account deletion | Remove a dedicated disposable account and inspect userdel logs | Monitor account lifecycle |
| Incident 08: authentication baseline | Record normal activity across several sessions | Recognize expected behavior |
| Incident 09: alert tuning | Adjust a tested threshold and repeat the same small exercise | Explain false positives and tradeoffs |
| Dashboard | Visualize failures, sudo sessions, SSH activity, and new accounts | Summarize endpoint activity |
| Alert investigation | Start a report from an actual generated alert | Complete the SOC workflow |

For each new task, add a report under `incidents/`, a detection note under `detections/`, and dated screenshots. Include a positive test and a normal activity example.

Add richer process or network telemetry before attempting command-execution, cron persistence, or network-scan investigations. Authentication logs cannot show every shell command or reliably detect every scan.

## 16. Publish to GitHub

Run these commands in **Windows PowerShell**, from your existing checkout:

```powershell
cd C:\Users\ToniGift\Desktop\soc-lab-elastic-siem
git status
git diff --check
git diff
```

Your local folder name can differ from the GitHub project name, `soc-lab`. After reviewing the intended changes:

```powershell
git add README.md LAB-GUIDE.md incidents detections screenshots
git commit -m "docs: refresh lab investigations and evidence"
git push origin main
```

## 17. Cleanup and return later

Exit root and test-account sessions. If `soclab-demo` was created for these exercises and its home directory is no longer needed:

```bash
sudo userdel --remove soclab-demo
```

If SSH was enabled only for testing:

```bash
sudo systemctl disable --now ssh
```

Shut down Ubuntu cleanly. Shutting down the VM does not stop cloud billing; separately remove cloud resources you no longer need according to the provider's rules.

Next time, start Ubuntu, open your bookmarked Kibana URL, check agent health, and select the correct time range. No application starts from this repository.

| Session | Goal |
| --- | --- |
| 1 | Install Ubuntu and verify local logs |
| 2 | Connect Elastic and verify ingestion |
| 3 | Reproduce Incidents 01–03 |
| 4 | Reproduce Incidents 04–05 |
| 5 | Test alert rules |
| 6 | Refresh reports and screenshots, then push |
| 7 onward | Add one task at a time |

## Troubleshooting

| Symptom | Check |
| --- | --- |
| VM will not start | Virtualization availability, VirtualBox error details, and allocated resources |
| No Kibana page | Deployment URL and service health; cloning the repository does not start Kibana |
| No events | Agent health, assigned policy, log files, data view, and time range |
| Local logs never arrive | Agent logs, connectivity, enrollment, and TLS trust |
| No auth.log | rsyslog and journal; match the integration input to the actual log source |
| Query returns nothing | Start with `event.dataset : "system.auth"`, expand an event, then add conditions |
| SSH connection refused | `sudo systemctl status ssh --no-pager` |
| No SSH password prompt | SSH authentication policy |
| Alert never fires | Enablement, indices, grouping fields, count, window, permissions, and execution errors |
| Duplicate events | Filebeat and Elastic Agent collecting the same files |

```bash
sudo elastic-agent status
sudo journalctl -u elastic-agent -n 50 --no-pager
sudo tail -n 50 /var/log/auth.log
```
