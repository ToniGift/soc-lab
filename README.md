# SOC Lab

### Elastic SIEM · Linux monitoring · Detection engineering · Incident response

Investigate Linux authentication activity with Elastic Security. This lab follows events from an Ubuntu endpoint through centralized logging, KQL searches, and documented investigations.

**[Start the lab →](LAB-GUIDE.md)** · [Explore investigations](#investigations) · [Browse detections](detections/) · [View evidence](screenshots/)

---

## At a glance

| Focus | Coverage |
| --- | --- |
| Endpoint | Ubuntu Linux |
| Platform | Elasticsearch, Kibana, Elastic Security |
| Collection | Elastic Agent with the System integration in the setup guide |
| Investigation | Five reports with queries, analysis, and screenshots |
| Scenarios | Local authentication failures, root sessions, account creation, and SSH failures |

This is a documented security lab. The repository contains investigation reports, detection notes, and historical screenshots. Deploy Elastic and connect an endpoint to generate your own events; there is no standalone application or startup command in this checkout.

## Start here

1. **Build the environment.** Follow the [setup guide](LAB-GUIDE.md#1-install-the-tools) to install VirtualBox, create Ubuntu, and connect Elastic Agent.
2. **Verify the logs.** Confirm your events arrive in [Kibana Discover](LAB-GUIDE.md#6-verify-ingestion).
3. **Run the scenarios.** Reproduce all five investigations with [step-by-step exercises](LAB-GUIDE.md#8-incident-01--failures-followed-by-success).
4. **Create alerts.** Turn tested filters into [detection rules](LAB-GUIDE.md#13-create-and-test-alert-rules).
5. **Publish your evidence.** [Refresh screenshots and reports](LAB-GUIDE.md#14-refresh-screenshots-and-reports), then add new tasks.

The guide includes commands, checkpoints, cleanup, troubleshooting, and a suggested session schedule. Its reference environment is a Windows host, Ubuntu VM, and Elastic Cloud.

## Architecture

```mermaid
flowchart LR
    A[Ubuntu endpoint] --> B[Authentication and system logs]
    B --> C[Elastic Agent + System integration]
    C --> D[Elasticsearch]
    D --> E[Kibana / Elastic Security]
    E --> F[KQL searches and alerts]
    F --> G[Investigation and evidence]
```

The existing reports mention both Elastic Agent and Filebeat. The guide standardizes new reproductions on Elastic Agent; avoid collecting the same files twice.

## Investigations

Severity follows the individual reports and depends on context. Each scenario is studied in a controlled lab.

| Report | Recorded behavior | Severity | ATT&CK reference |
| --- | --- | --- | --- |
| [01 · Local brute force](incidents/incident-01-bruteforce-detection/README.md) | Repeated su failures followed by a successful session | High | T1110 |
| [02 · Privileged session](incidents/incident-02-privilege-escalation/README.md) | Root session opened and closed through sudo | Medium | T1548.003 |
| [03 · Failed su attempts](incidents/incident-03-su-bruteforce/README.md) | Repeated local failures; no success observed in the investigation | Medium | T1110 |
| [04 · Account creation](incidents/incident-04-unauthorized-user-creation/README.md) | New account created with useradd | Medium | T1136.001 |
| [05 · SSH failures](incidents/incident-05-ssh-bruteforce/README.md) | Localhost authentication failures; no success observed | Medium | T1110 |

These mappings describe behavior under investigation. A sudo session or new account can be legitimate; authorization and surrounding events determine significance. The older sudo detection note also lists T1068, but the recorded session alone does not demonstrate vulnerability exploitation.

## Detection engineering

| Detection note | Investigation goal |
| --- | --- |
| [Local brute force](detections/brute-force-detection-kql.md) | Identify repeated failed su authentication |
| [Privileged sessions](detections/privilege-escalation-detection-kql.md) | Review root access through sudo |
| [Account creation](detections/unauthorized-user-creation-detection.md) | Investigate useradd activity and authorization |
| [SSH failures](detections/ssh-bruteforce-detection-kql.md) | Investigate repeated SSH authentication failures |

**KQL filters events; it does not create alerts or count failures by itself.** These files are detection notes, not importable rule exports. The [guide](LAB-GUIDE.md#13-create-and-test-alert-rules) explains rule types, grouping, thresholds, and validation. Its SSH query adds an sshd restriction to the broader historical filter.

## Evidence

Historical Kibana captures support the written investigations. This example shows local authentication activity from Incident 01:

![Kibana timeline of local authentication activity](screenshots/incident-01-su-activity-timeline.png)

[Browse screenshots →](screenshots/) · [Capture fresh evidence →](LAB-GUIDE.md#14-refresh-screenshots-and-reports)

When refreshing an investigation, update its timestamps, account names, counts, analysis, and image links together. Keep conclusions tied to the events actually captured.

## Investigation workflow

**Identify → Inspect → Correlate → Assess → Document → Recommend**

Review raw events, distinguish initiating users from target accounts, and correlate failures with successful sessions or privileged activity. Record the host, time window, query, evidence, and severity rationale. Separate response recommendations from actions actually performed.

## Repository map

```text
soc-lab/
├── README.md          # Project overview
├── LAB-GUIDE.md       # Setup, all five exercises, and extension plan
├── detections/        # KQL examples and proposed detection logic
├── incidents/         # Five written investigation reports
└── screenshots/       # Kibana evidence referenced by the reports
```

## Next steps

- [ ] Refresh historical evidence with dated reproductions.
- [ ] Record Ubuntu, Elastic, and integration versions for each run.
- [ ] Export tested rules with schedules, thresholds, and tuning notes.
- [ ] Add successful SSH, account deletion, and baseline investigations.
- [ ] Build a dashboard and document false-positive tuning.
- [ ] Add process and network telemetry for broader scenarios.

See the [extension plan](LAB-GUIDE.md#15-add-more-tasks) for task ideas and expected learning outcomes.

## Scope and limitations

The repository does not include automated deployment, raw event fixtures, exported detection rules, or automated response actions. The original environment's exact versions were not recorded. Authentication logs do not provide a complete history of shell commands, and repeated failures alone do not prove compromise.
