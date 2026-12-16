# SOC Lab — Elastic SIEM Detection & Incident Response

A Linux security monitoring lab covering authentication failures, privileged sessions, account creation, and incident investigation using Elastic Security, Kibana, and KQL.

**This repository contains documentation, detection queries, and screenshots. It does not contain a standalone app, deployment scripts, exported Elastic rules, or raw event data.** There is no `npm start` or repository startup command. The interface used to run the lab is Kibana, connected to an Elastic deployment and a monitored Ubuntu machine.

You can read the existing investigations immediately. To reproduce them with live events, set up the environment below.

## Contents

- [How the lab works](#how-the-lab-works)
- [Repository guide](#repository-guide)
- [Set up and run the lab](#set-up-and-run-the-lab)
- [Practice exercises](#practice-exercises)
- [Detection queries and alerts](#detection-queries-and-alerts)
- [Investigation walkthrough](#investigation-walkthrough)
- [Existing investigations](#existing-investigations)
- [Troubleshooting](#troubleshooting)
- [Limitations and next steps](#limitations-and-next-steps)

## How the lab works

```text
Ubuntu endpoint: su / sudo / useradd / sshd activity
    |
    v
Authentication and system logs
/var/log/auth.log and /var/log/syslog
    |
    v
Elastic Agent + System integration
    |
    v
Elasticsearch: store and search events
    |
    v
Kibana / Elastic Security
Discover -> KQL searches -> detection rules -> investigation
```

| Component | Purpose |
| --- | --- |
| Ubuntu endpoint | Generates the Linux activity being monitored. |
| Elastic Agent | Collects telemetry according to its assigned policy. |
| System integration | Collects and parses authentication and system logs. |
| Elasticsearch | Stores events and answers searches. |
| Kibana | Provides Discover, timelines, dashboards, and the Security interface. |
| KQL | Filters events by fields and message content. |

The existing reports mention both Elastic Agent and Filebeat. The reproduction path here uses Elastic Agent with the System integration. An existing Filebeat setup can also supply events; avoid collecting the same files twice unless you intentionally want duplicate data.

## Repository guide

```text
soc-lab-elastic-siem/
├── README.md          # Setup, exercises, and project overview
├── detections/        # KQL examples and proposed detection logic
├── incidents/         # Five written investigation reports
└── screenshots/       # Kibana evidence referenced by the reports
```

Start with [Incident 01](incidents/incident-01-bruteforce-detection/README.md) to follow failed authentication attempts through to a successful session. Use [detections](detections/) when searching your own events, and [screenshots](screenshots/) to inspect the recorded evidence without deploying Elastic.

## Set up and run the lab

These instructions describe a new reproduction environment. The exact versions and deployment configuration used for the original screenshots were not committed to this repository.

### 1. Prepare Ubuntu

You need an Ubuntu VM or dedicated lab machine with a normal user account and `sudo` access, a browser, and an Elastic deployment. Your Elastic account needs permission to manage integrations, enroll agents, search data, and create rules. Ubuntu must be able to reach the deployment and download the agent.

On Windows, keep this repository on the host and run the Linux commands below **inside Ubuntu, not in PowerShell**. A full Ubuntu VM is the reference endpoint for this guide; WSL can differ in service and logging behavior.

Use a disposable lab endpoint and take a VM snapshot before changing accounts. Check its hostname and logs:

```bash
hostname
whoami
sudo ls -l /var/log/auth.log /var/log/syslog
```

If the files are missing, inspect the journal:

```bash
sudo journalctl -n 50 --no-pager
```

For the file-based path in this guide, install and start `rsyslog` if absent:

```bash
sudo apt update
sudo apt install rsyslog
sudo systemctl enable --now rsyslog
```

Generate new activity and check the files again. Alternatively, configure a compatible journald input; file collection does not automatically read journal-only events.

### 2. Open Elastic

Use an existing deployment or follow the official [Elastic Security getting started guide](https://www.elastic.co/docs/solutions/security/get-started), which covers managed and self-managed options. Check costs and trial terms before creating cloud resources.

Open your deployment's Kibana or Security URL, sign in, and save the URL. A cloud deployment supplies its own URL; a local installation's address depends on its configuration.

This repository does not provision Elasticsearch, Kibana, or Fleet Server. Cloning it does not start those services.

### 3. Connect Ubuntu

In Kibana, find **Integrations** and add the **System** integration to an agent policy, for example `soc-lab-ubuntu`. Enable authentication and syslog collection. For file-based collection, check paths covering `/var/log/auth.log*` and `/var/log/syslog*`. Consult the [System integration reference](https://www.elastic.co/docs/reference/integrations/system) for supported inputs and requirements.

Use **Add agent** in Fleet or the integration setup flow. Select the Ubuntu machine's architecture and follow the generated Linux installation and enrollment instructions **on Ubuntu**. The generated command supplies the version, enrollment token, and endpoint for your deployment. Keep tokens out of Git and screenshots.

For a self-managed deployment, complete Fleet Server setup when prompted and ensure Ubuntu can reach it. A VM's `localhost` refers to that VM; services on Windows need an address reachable from the VM.

Check the installed agent:

```bash
sudo elastic-agent status
sudo systemctl status elastic-agent --no-pager
```

Confirm it appears healthy in Fleet and has the policy containing your System integration.

### 4. Verify ingestion

Generate a small administrative event on Ubuntu:

```bash
sudo -k
sudo whoami
```

Enter your own account password if prompted. Expected command output: `root`.

In Kibana **Discover**:

1. Select a data view covering `logs-*`. Create one using time field `@timestamp` if needed. For an existing Filebeat setup, use a view covering `filebeat-*` instead.
2. Select **KQL** if the UI offers multiple search languages.
3. Set the time picker to **Last 15 minutes** and refresh.
4. Search:

   ```kql
   event.dataset : "system.auth"
   ```

5. Inspect a recent event from your Ubuntu host. Useful columns include `host.name`, `process.name`, `user.name`, `event.outcome`, `source.ip`, and `message`, where available.
6. Narrow the search:

   ```kql
   event.dataset : "system.auth" AND process.name : "sudo"
   ```

**Checkpoint:** find a recent event from your endpoint before attempting the exercises. Not every event populates every field; expand a document to inspect its parsed fields and message.

### 5. Return later

Start the Ubuntu VM and your Elastic services if self-managed, reopen your saved Kibana URL, check agent health, and select the correct time range. There is no separate application process to start from this folder.

## Practice exercises

Run these commands only on your lab Ubuntu endpoint. They generate controlled examples of the report scenarios; exact messages and counts depend on your logging configuration.

### A. Account creation

Check that the exercise username is unused:

```bash
getent passwd soclab-demo
```

If an account is returned, choose a different unused name and substitute it throughout. Otherwise, create the test account and set a temporary lab password:

```bash
sudo useradd --create-home --shell /bin/bash soclab-demo
sudo passwd soclab-demo
```

Search for `process.name : "useradd"`. Inspect the created account in the message. Account creation alone does not establish that it was unauthorized; this exercise is planned activity.

### B. Failed and successful local authentication

From your normal, non-root Ubuntu shell:

```bash
su - soclab-demo
```

Enter a deliberately incorrect password to produce a failure. Repeat manually a few times to observe the pattern, taking account of any configured lockout policy. Run it again with the correct temporary password. After successful login:

```bash
whoami
exit
```

Search for `su` events and compare failures with the session-open message. A successful session after failures deserves investigation, but does not by itself prove stolen credentials.

### C. Privileged command execution

From your normal shell:

```bash
sudo -k
sudo whoami
```

Search for `sudo` events. Inspect the initiating account, command, and root session messages. This exercises privileged-session monitoring without leaving an interactive root shell open.

### D. Local SSH authentication failure

To reproduce the SSH exercise, install and start the SSH server on the lab VM:

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no soclab-demo@127.0.0.1
```

Verify the localhost host key fingerprint before accepting it on first connection. Enter an incorrect password, then stop with `Ctrl+C`. Repeat manually if needed to observe several failures.

This requires the SSH server to permit password authentication. If it does not, skip this exercise or use a separate VM configured for password-login testing. Keep access restricted to your lab network.

Search for `sshd` failures. The loopback source `127.0.0.1` is expected here and is not an external attacker address.

### Cleanup

Exit test-account sessions. If you created `soclab-demo` specifically for these exercises and no longer need its home directory, remove it:

```bash
sudo userdel --remove soclab-demo
```

If SSH was enabled only for this exercise:

```bash
sudo systemctl disable --now ssh
```

Stop the disposable VM when finished. Separately stop or remove cloud resources you no longer need according to the provider's billing rules.

## Detection queries and alerts

These starting filters are scoped to authentication logs. Validate them against a real event before using them in a rule.

| Behavior | KQL starting filter |
| --- | --- |
| Failed local `su` | `event.dataset : "system.auth" AND process.name : "su" AND message : ("FAILED" OR "authentication failure")` |
| Root session through `sudo` | `event.dataset : "system.auth" AND process.name : "sudo" AND message : "session opened for user root"` |
| Account creation | `event.dataset : "system.auth" AND process.name : "useradd"` |
| SSH authentication failures | `event.dataset : "system.auth" AND process.name : "sshd" AND message : ("authentication failure" OR "Failed password" OR "Invalid user")` |

The original [detection notes](detections/) include broader filters. For example, `message : "authentication failure"` also matches non-SSH activity; the filter above adds the `sshd` process restriction.

**KQL filters match events; they do not count failures or create alerts on their own.** The Markdown files are not importable Elastic rule exports.

Use Elastic's [rule creation guide](https://www.elastic.co/docs/solutions/security/detect-and-alert/using-the-rule-ui) to create and enable rules. A custom query rule can monitor individual account-creation or privileged-session events. A threshold rule can monitor repeated failures. Set its index patterns, schedule, search window, count, grouping fields, and severity explicitly.

For example, the local brute-force notes propose **more than five failures within one minute against the same target account**: a count of six in a one-minute search window. First inspect events to identify the field containing the target account; do not assume `user.name` represents the target in every log format. Group by host and the verified target-account field. For SSH, consider grouping by source address as well.

Test a lower count with a small number of manual attempts before tuning. Scheduling, ingestion delay, and overlapping windows affect results. Preview the rule, inspect execution history, and record the final settings. Routine administration can match the sudo and account-creation filters, so investigate authorization before assigning malicious intent.

## Investigation walkthrough

1. **Establish scope:** record the host, time window, activity, and reason for investigation.
2. **Inspect events:** confirm process, initiating user, target account, outcome, and source address where present.
3. **Build a timeline:** compare failures, successes, privileged sessions, and account creation around the same time.
4. **Check context:** distinguish expected administration and simulations from unexplained activity. Repeated failures alone do not prove automation or compromise.
5. **Assess impact:** explain severity using the observed outcome; failures followed by success have different implications from failures alone.
6. **Save evidence:** include the query, timestamps and timezone, relevant fields, and screenshots. Remove secrets before publication.
7. **Recommend a response:** distinguish proposed containment from actions actually taken.

Suggested report structure: summary, data source, query and rule settings, evidence, timeline, analysis, severity, recommended response, and lessons learned.

## Existing investigations

Severity below follows the individual reports. These are lab assessments, not proof that the same behavior is malicious in every environment.

| Report | Recorded scenario | Severity in report | ATT&CK reference |
| --- | --- | --- | --- |
| [01 — Local brute force](incidents/incident-01-bruteforce-detection/README.md) | Repeated `su` failures against `hacker`, followed by a successful session | High | T1110 — Brute Force |
| [02 — Privileged session](incidents/incident-02-privilege-escalation/README.md) | User `oye` opens and closes a root session using `sudo` | Medium | T1548.003 — Sudo and Sudo Caching |
| [03 — Failed su attempts](incidents/incident-03-su-bruteforce/README.md) | Repeated failures; no success observed in the investigation | Medium | T1110 — Brute Force |
| [04 — Account creation](incidents/incident-04-unauthorized-user-creation/README.md) | Account `attacker` created using `useradd` | Medium | T1136.001 — Local Account |
| [05 — SSH failures](incidents/incident-05-ssh-bruteforce/README.md) | Localhost failures against `hacker`; no successful login observed | Medium | T1110 — Brute Force |

Mappings describe the behavior being studied. Ordinary `sudo` use is not evidence of exploitation. The older sudo detection note also lists T1068, but the recorded session alone does not demonstrate exploitation of a vulnerability.

Example evidence from Incident 01:

![Kibana timeline of local authentication activity](screenshots/incident-01-su-activity-timeline.png)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No Kibana page | Verify the deployment URL and service health. Cloning this repository does not start Kibana. |
| No events in Discover | Check agent health, assigned policy, data view, time picker, and whether new local logs exist. |
| Local logs exist but never arrive | Inspect agent logs, output connectivity, TLS trust, and enrollment configuration. |
| No auth.log file | Check rsyslog and the journal. Match the integration input to the logging source actually in use. |
| A query returns no results | Start with `event.dataset : "system.auth"`, expand an event, then add conditions one at a time. |
| Live results differ from screenshots | Screenshots are historical evidence. This repository has no event data to import or replay. |
| SSH connection refused | Check `sudo systemctl status ssh --no-pager` on Ubuntu. |
| SSH has no password prompt | Inspect SSH authentication policy; password login may be disabled. |
| An alert never fires | Check rule enablement, index patterns, count and window, permissions, and execution errors. |
| Duplicate events | Check whether Filebeat and Elastic Agent collect the same files. |

Useful Ubuntu checks:

```bash
sudo elastic-agent status
sudo journalctl -u elastic-agent -n 50 --no-pager
sudo tail -n 50 /var/log/auth.log
```

## Limitations and next steps

This project demonstrates Linux log analysis, KQL filtering, investigation writing, and evidence collection. It does not currently include automated deployment, reproducible event fixtures, exported detection rules, or automated response actions. Authentication logs also do not provide a complete record of commands executed inside a shell.

Useful improvements include:

- Record Elastic, integration, and Ubuntu versions with each new investigation.
- Export tested rules with schedules, thresholds, grouping fields, and tuning notes.
- Add sanitized sample events and repeatable validation steps.
- Expand coverage to password spraying, unusual login times, persistence, and network reconnaissance.
- Add process telemetry for investigations requiring command execution detail.
