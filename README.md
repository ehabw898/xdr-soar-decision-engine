# XDR–SOAR Incident Response Lab

A lab walkthrough of our graduation project, *Automated Threat-Intelligence-Based Decision Engine for Open-Source XDR-SOAR Incident Response*.

## Project Overview

When Wazuh detects repeated failed SSH logins, should the system block the source IP? In this lab, we built a Python decision engine to answer that question using threat intelligence from Cortex. TheHive tracks the incident, and the engine records which findings justify a response.

In a controlled simulation using synthetic SSH authentication logs, **21.07 seconds** elapsed between the Wazuh alert and the recorded `BLOCK_APPLIED` action.

## Objectives

- Trace a single SSH incident from the monitored Linux host to a case in TheHive.
- Explain which analyzer findings can authorize containment under the configured policy.
- Verify the firewall response and measure elapsed time from detection to enforcement.

## Lab Architecture

The monitored Linux host runs the Wazuh agent. The Wazuh manager collects authentication events and applies correlation rules. TheHive holds the investigation record, while Cortex runs analyzers against the source IP. A custom Python integration exchanges alerts and enrichment results through REST APIs using JSON. The decision engine sits between the analyzer reports and the active response layer.

![Reference architecture showing Wazuh, TheHive, Cortex, and the orchestration layer](./screenshots/f5.png)

The diagram shows the framework architecture. The timed experiment below follows one monitored Linux endpoint.

## Tools Used

| Tool | Role in the lab |
| --- | --- |
| Wazuh agent and manager | Collect SSH authentication events, correlate repeated failures, and trigger Active Response. |
| TheHive | Track the incident as a case and associate it with the source IP. |
| Cortex | Run analyzers that validate the observable and return contextual and reputation data. |
| Python | Connect the components, evaluate reports, and record reasons for blocking. |
| iptables | Enforce the approved block on the responding Linux host. |

## Automated Workflow

```mermaid
flowchart TD
    A["Monitored Linux host"] -->|SSH events| B["Wazuh"]
    B -->|Alert| C["TheHive case"]
    C -->|Source IP| D["Cortex analyzers"]
    D -->|Reports| E{"Reason to block?"}
    E -->|Yes| F["Apply firewall block"]
    E -->|No| G["Log event for review"]
```

### How the decision works

The `decide_block` function compares each reported taxonomy level with the levels selected in the blocking policy. A proxy or hosting flag can also supply a reason when its corresponding policy option is enabled. The function returns the verdict together with its reasons. The orchestration layer tracks processed alerts and previously blocked addresses to avoid duplicate cases and repeated firewall actions.

![Python decision function collecting taxonomy and policy matches and returning the verdict and reasons](./screenshots/f4.png)

## Installation & Configuration Steps

These steps describe how the components fit together in the research deployment. The [source archive](https://github.com/ehabw898/Source-codes) accompanies the paper.

### Step 1 — Prepare the lab environment

Identify the Linux endpoint that produces the SSH events, the Wazuh manager that receives them, and the services that will host TheHive and Cortex. Record which Linux host will enforce the response so that the final check is performed on the correct firewall.

### Step 2 — Set up the Wazuh manager

Configure the manager to receive agent events and apply SSH authentication rules. The relevant detection in this lab is a sequence of failed logins from the same source address.

### Step 3 — Enroll the Linux agent

Install the Wazuh agent on the monitored host and enroll it with the manager. Confirm that the agent appears in Wazuh and that its SSH authentication events include a source IP and timestamp.

### Step 4 — Prepare TheHive for case tracking

Configure the lab organization and API access for the integration that creates investigation records. Each SSH case needs enough alert context to identify the event and its source address.

### Step 5 — Configure Cortex analyzers

Enable observable validation, IP context lookup, and DShield lookup in Cortex. Check that the integration can retrieve completed reports for an IP observable.

### Step 6 — Connect case management to enrichment

Configure access between TheHive and Cortex so that the IP associated with a case can be submitted for analysis. Preserve the association between the case, the observable, and the returned reports.

### Step 7 — Route Wazuh alerts to TheHive

Configure the custom integration to forward the selected SSH alerts. Check the case title and source address against the originating Wazuh event.

### Step 8 — Configure the decision policy

Select the analyzer taxonomy levels that count as reasons to block. Set the proxy and hosting policy options explicitly. Those choices determine how `decide_block` interprets the same enrichment report.

### Step 9 — Connect the decision to Active Response

Route an approved block decision to the firewall response mechanism. Record the decision and its reasons so that the enforcement action can be traced back to the analyzer output.

### Step 10 — Check the complete path

Follow one lab event across Wazuh, TheHive, Cortex, the decision record, and the responding host. Use a consistent time reference when comparing the alert and response timestamps.

## Attack Simulation

The lab exercised the detection and response pipeline by writing eight synthetic SSH failure messages to the authentication log with `logger`. The source field was supplied by the test. It does not identify the owner of the address as an attacker.

![Terminal showing the generation of eight synthetic sshd log entries](./screenshots/f6.png)

### Step 1 — Detect repeated SSH login failures in Wazuh

The monitored Linux host recorded the simulated login failures. The Wazuh agent forwarded the events to the manager, where correlation rules generated a brute-force alert. The alert supplied the source IP used for enrichment and the timestamp used to start the measurement.

![Wazuh SSH brute-force alert](./screenshots/f1.png)

### Step 2 — Open an investigation in TheHive

The custom integration forwarded the alert to TheHive. The screenshot shows case **#4**, whose title identifies repeated SSH attempts against a nonexistent user.

![TheHive case created from the Wazuh alert](./screenshots/f2.png)

### Step 3 — Extract the source IP

The integration took the source address from the alert and attached it to the investigation as an observable. In the Wazuh evidence, `data.srcip` identifies this value and `agent.ip` identifies the monitored agent.

### Step 4 — Validate the observable

Cortex received the IP for enrichment. Observable validation established that the value could be processed as an IP address.

### Step 5 — Retrieve IP context

In the completed run, the response notification includes a successful IP-API lookup for the test address. A separate diagnostic capture illustrates an input error: the job completed, but the underlying lookup returned `invalid query` because it received an alert description instead of an IP address. Check the submitted observable and the nested report status before interpreting any enrichment fields.

### Step 6 — Collect reputation findings

The DShield summary in the response notification lists zero attacks and two threat feeds. The analyzer assigned the taxonomy level `suspicious`.

### Step 7 — Evaluate the reports

The decision function checked the returned taxonomy levels and applicable infrastructure flags. It collected the policy matches that could justify a block.

### Step 8 — Record the containment decision

The notification names the reason recorded for this run: the DShield taxonomy level matched `suspicious`. The IP-API country result appears separately in the analyzer summary.

### Step 9 — Inspect the response record

The SOAR email records the action result `BLOCK_APPLIED`, the Wazuh alert ID, the UTC timestamp, and the DShield reason. This is an application-level record of the block. Independent firewall verification would require a ruleset or packet-level observation.

![SOAR notification recording BLOCK_APPLIED, its timestamp, and the DShield reason](./screenshots/f7.png)

### Step 10 — Calculate elapsed time

Subtract the timestamp of the first Wazuh alert from the timestamp of response execution. This includes case creation, enrichment, policy evaluation, and enforcement.

## Results

| Measurement | Recorded value |
| --- | --- |
| First Wazuh alert (UTC) | `21:51:54.248` |
| Recorded BLOCK_APPLIED action (UTC) | `21:52:15.320542` |
| Elapsed time | `21.072542 s` (approximately **21.07 seconds**) |

The result describes one controlled SSH experiment. The paper compares the design with a direct rule-based response pipeline. Baseline latency was not measured, so the experiment provides no measured speedup or average response time across incidents.

## Key Concepts

| Concept | Example from the incident |
| --- | --- |
| Observable | The source IP extracted from the SSH alert and submitted to Cortex. |
| Enrichment | Analyzer findings that add context to the IP before a response is chosen. |
| Decision policy | The configured conditions that turn findings into a verdict and reasons. |
| Containment | The firewall block applied after the decision engine authorizes it. |
| End-to-end response latency | Time from the first Wazuh alert to execution of the firewall response. |

## Resources

- [Project source code](https://github.com/ehabw898/Source-codes)
- Wazuh Documentation
- TheHive Project
- Shuffle Documentation
- Sysmon Config
## Author

**Portfolio walkthrough:** Ehab Waleed Al-Junid · [GitHub profile](https://github.com/ehabw898)
