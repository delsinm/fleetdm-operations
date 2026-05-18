![tugboat_sm](./images/tugboat_sm.png)

# FleetDM Operations, Helpdesk & Threat Detection Policies

This repository contains **FleetDM policy definitions** for macOS endpoint fleets, organised into three operational tiers: system and browser health monitoring, proactive end user computing support, and threat hunting for indicators of  
compromise and ransomware.

These policies are designed to surface conditions that require human investigation.

---

## What is FleetDM?

[FleetDM](https://fleetdm.com) is an open-source endpoint visibility platform built on [osquery](https://osquery.io). It deploys a lightweight agent on every managed device that continuously checks system state by running SQL queries  
against the operating system — think of it as a relational database view into your entire Mac fleet.

Each **policy** in Fleet is a SQL query that returns rows if a condition is met and no rows if it is not. Fleet evaluates every policy on every enrolled device and reports pass/fail results in real time.

**Example:** is CrowdStrike running?

```sql
SELECT 1 FROM processes WHERE name = 'falcond';
```

If `falcond` is running — the query returns a row — the device passes.  
If it is not running — no rows — the device fails. Fleet surfaces that failure  
so you can act on it.

---

## What this repository covers

```
fleetdm-operations/
├── README.md                          This file
├── policies-ops/                      Operational health policies
│   ├── ops-*.yml                      System health (hardware, MDM, OS, browser)
│   ├── ops-chrome-*.yml               Chrome browser health
│   ├── ops-firefox-*.yml              Firefox browser health
│   └── ops-helpdesk-*.yml             Preventive support — catch issues before users notice
│
└── policies-threat/                   Threat detection policies
    ├── Persistence detection          (LaunchDaemons, LaunchAgents, cron, login items)
    ├── Active threat detection        (fileless processes, temp directory execution)
    ├── Network / C2 detection         (unexpected listeners, known bad ports)
    ├── Browser threat detection       (dangerous extension permissions)
    ├── Rootkit / integrity detection  (modified system binaries)
    └── Ransomware detection           (ransomware, encrypted file proliferation)
```

All policies target **macOS** (Darwin). Each policy file is a self-contained YAML definition with the osquery query, resolution steps, and documentation explaining what it checks and why.

---

## The three policy tiers

### Tier 1 — Operational Health (`fleetdm-operations/policies-ops/`)

**What it does:** monitors device hardware, software, OS, and browser state to surface conditions that need attention before they become user-visible problems.

**When it fires:** when something is degraded, accumulating, or misconfigured but not necessarily an active threat.

**Who responds:** IT team — investigate the device, reach out to the user, or schedule maintenance.

**Examples:**

- Battery cycle count approaching end of life
- Chrome version more than one release behind current
- Unsigned extensions loaded in Firefox
- Device hasn't rebooted in 30 days
- MDM profile count outside expected range

---

### Tier 2 — Preventive Support (`fleetdm-operations/policies-ops/ops-helpdesk-*.yml`)

**What it does:** catches conditions that will generate a support ticket if left unaddressed — before the user even notices.

**When it fires:** when a device is heading toward a user-visible problem.

**Who responds:** IT team — reach out to the user proactively.

**Examples:**

- iCloud storage is full (user's files will stop syncing)
- Zoom has crashed 3+ times (user will have a bad meeting)
- macOS update hasn't completed in 7 days (user will get repeated update prompts)

---

### Tier 3 — Threat Hunting (`fleetdm-operations/policies-threat/`)

**What it does:** looks for indicators of compromise, malware persistence  
mechanisms, active C2 channels, and ransomware activity.

**When it fires:** when something suspicious that warrants security investigation  
is detected.

**Who responds:** security team or IR team — investigate as a potential incident.  
**Do not auto-remediate. Preserve evidence first.**

**Examples:**

- A process is running from `/tmp/` (malware staging location)
- A LaunchDaemon from an unknown vendor appeared overnight
- An established connection to a known Metasploit port (4444)
- Ransom note files found in the user's Documents folder

---

## How these policies complement an EDR

If you are running EDR software such as CrowdStrike, SentinelOne, or Cisco Secure Endpoint, these policies add a complementary detection layer — they do not replace your EDR.

```
EDR                                Fleet/osquery policies
──────────────────────────────     ─────────────────────────────────────────
Real-time execution detection      Periodic persistence enumeration
Behavioural analysis at runtime    Scheduled IOC sweeps (hourly)
Process injection detection        Fileless process detection (on_disk = 0)
Automatic threat quarantine        Ransom note and encrypted file detection
Memory scanning                    LaunchDaemon / LaunchAgent inventory
```

The key distinction: **EDR catches the attack as it executes. Fleet finds the foothold that persists after a reboot.** Sophisticated malware is specifically designed to evade real-time detection — osquery's scheduled queries catch the residue that survives.

---

## Repository structure

```
fleetdm-operations/
├── policies-ops/
│   ├── ops-battery-health.yml
│   ├── ops-chrome-extension-count.yml
│   ├── ops-chrome-password-manager-disabled.yml
│   ├── ops-chrome-safe-browsing.yml
│   ├── ops-chrome-unsigned-extensions.yml
│   ├── ops-chrome-version.yml
│   ├── ops-crash-reports.yml
│   ├── ops-filevault-in-progress.yml
│   ├── ops-firefox-unsigned-extensions.yml
│   ├── ops-firefox-version.yml
│   ├── ops-helpdesk-app-crashes.yml
│   ├── ops-helpdesk-icloud-storage.yml
│   ├── ops-helpdesk-update-stale.yml
│   ├── ops-home-directory-permissions.yml
│   ├── ops-login-items.yml
│   ├── ops-mdm-profile-count.yml
│   ├── ops-memory-pressure.yml
│   ├── ops-os-version-current.yml
│   ├── ops-osquery-version.yml
│   ├── ops-pending-restart.yml
│   ├── ops-process-count.yml
│   ├── ops-promiscuous-interface.yml
│   ├── ops-reboot-recent.yml
│   ├── ops-spotlight-enabled.yml
│   ├── ops-ssh-known-hosts.yml
│   ├── ops-thermal-throttling.yml
│   ├── ops-time-machine.yml
│   ├── ops-unexpected-kernel-extensions.yml
│   └── ops-unsigned-processes.yml
│
└── policies-threat/
    ├── threat-cron-jobs.yml
    ├── threat-encrypted-file-extensions.yml
    ├── threat-fileless-processes.yml
    ├── threat-high-permission-extensions.yml
    ├── threat-login-items-unusual-path.yml
    ├── threat-modified-system-binaries.yml
    ├── threat-processes-from-tmp.yml
    ├── threat-ransom-notes.yml
    ├── threat-suspicious-connections.yml
    ├── threat-unexpected-listeners.yml
    ├── threat-unknown-launch-agents.yml
    └── threat-unknown-launch-daemons.yml
```

---

## Setup

### What you need

- A running FleetDM server (self-hosted or Fleet Cloud)
- The `fleetctl` CLI installed and authenticated to your Fleet server
- macOS endpoints enrolled in Fleet via osquery

### Install the Fleet CLI

```bash
npm install -g fleetctl
fleetctl login --address https://your-fleet-server.com
```

### Apply the policies

```bash
# Operational health policies
fleetctl apply -f fleetdm-operations/policies-ops/

# Threat hunting policies (read allowlist guidance first)
fleetctl apply -f fleetdm-operations/policies-threat/

# Verify they were applied
fleetctl get policies
```

Policies begin evaluating on enrolled devices within minutes of being applied. Pass/fail results appear in Fleet under **Policies** in the web UI.

---

## Allowlist guidance

Six threat hunting policies require allowlisting before deployment. Without an allowlist they will generate constant false positives from legitimate software — which will be ignored, defeating the policy entirely.

**Policies that require allowlisting (marked ⚠️ in the threat hunting tables):**


| Policy                                  | What to allowlist                                 |
| --------------------------------------- | ------------------------------------------------- |
| `threat-unknown-launch-daemons.yml`     | LaunchDaemon names from legitimate software       |
| `threat-unknown-launch-agents.yml`      | LaunchAgent names from legitimate software        |
| `threat-cron-jobs.yml`                  | Legitimate crontab entries if any exist           |
| `threat-fileless-processes.yml`         | System processes that legitimately show on_disk=0 |
| `threat-unexpected-listeners.yml`       | Legitimate processes that open network listeners  |
| `threat-high-permission-extensions.yml` | Approved extension identifiers (not names)        |


### How to build your allowlist

Each policy file contains a `ALLOWLIST REQUIRED` block with a baseline query to run on healthy devices. The process:

**1. Run the baseline query** on 10+ known-good devices using Fleet live queries:

```
Fleet UI → Queries → New query → paste the baseline query → Run on selected hosts
```

**2. Collect results.** Every unique result from healthy devices is a candidate  
for your allowlist.

**3. Investigate each entry** before adding it. Confirm what software it belongs  
to. Do not blindly allowlist without understanding what you are excluding.

**4. Update the policy query.** Add your entries to the `NOT IN (...)` clause:

```yaml
# Example: threat-unknown-launch-daemons.yml
query: >
  SELECT 1 WHERE NOT EXISTS (
    SELECT 1 FROM launchd
    WHERE path LIKE '/Library/LaunchDaemons/%'
      AND name NOT LIKE 'com.apple.%'
      AND name NOT IN (
        'com.crowdstrike.falcon.App',
        'com.kandji.agent',
        'com.yourcompany.yourtool'   ← your entries go here
      )
  );
```

**5. Test on a subset** of 10-20 devices for one week before fleet-wide rollout.

**6. Maintain the allowlist** when new software is deployed. When a new tool is rolled out via MDM, check whether it adds LaunchDaemons or LaunchAgents and update the relevant policies before they start generating false positives.

> Use extension **identifiers** (not names) in the Chrome extension allowlist.  
> Extension names can be changed by publishers; identifiers are hash-based and  
> stable. Find identifiers in `chrome://extensions` with developer mode enabled.

---

## Policies requiring periodic maintenance

Some policy thresholds must be updated on a schedule. Add these to your IT operations calendar:


| Cadence                    | Policy                                  | What to update                   |
| -------------------------- | --------------------------------------- | -------------------------------- |
| Monthly                    | `ops-chrome-version.yml`                | `bundle_short_version` threshold |
| Monthly                    | `ops-firefox-version.yml`               | `bundle_short_version` threshold |
| Monthly                    | `ops-osquery-version.yml`               | `version` threshold              |
| Quarterly                  | `ops-unexpected-kernel-extensions.yml`  | Team ID allowlist                |
| Quarterly                  | `threat-unknown-launch-daemons.yml`     | Daemon name allowlist            |
| Quarterly                  | `threat-unknown-launch-agents.yml`      | Agent name allowlist             |
| Quarterly                  | `threat-high-permission-extensions.yml` | Extension identifier allowlist   |
| On new software deployment | `threat-unexpected-listeners.yml`       | Process allowlist                |
| On new software deployment | `threat-fileless-processes.yml`         | Process name allowlist           |


---

## Responding to findings

### Operational health findings

These do not require emergency response. Review the failing device in the Fleet UI, read the resolution steps in the policy file, and take the appropriate action — usually contacting the user or scheduling maintenance.

### Preventive support findings

Reach out to the user proactively before they experience the symptom. The resolution section of each policy file describes what to say and do.

### Threat hunting findings

Follow this sequence for every threat hunting finding:

```
1. Do NOT reboot the device
2. Do NOT delete suspicious files
3. Capture volatile evidence immediately:
     ps auxwww > /tmp/processes.txt
     netstat -an > /tmp/netstat.txt
     lsof > /tmp/lsof.txt
4. Isolate the device from the network
5. Escalate to the security / IR team
6. Read the resolution section of the policy file for specific steps
```

The resolution section of every `threat-*.yml` file contains specific investigation commands for that finding.

---

## Policy quick reference

### Operational health (29 policies)


| Policy                                     | Priority | Allowlist? |
| ------------------------------------------ | -------- | ---------- |
| `ops-battery-health.yml`                   | LOW      | No         |
| `ops-chrome-extension-count.yml`           | LOW      | No         |
| `ops-chrome-password-manager-disabled.yml` | MEDIUM   | No         |
| `ops-chrome-safe-browsing.yml`             | MEDIUM   | No         |
| `ops-chrome-unsigned-extensions.yml`       | HIGH     | Yes        |
| `ops-chrome-version.yml`                   | MEDIUM   | No         |
| `ops-crash-reports.yml`                    | LOW      | No         |
| `ops-filevault-in-progress.yml`            | MEDIUM   | No         |
| `ops-firefox-unsigned-extensions.yml`      | HIGH     | No         |
| `ops-firefox-version.yml`                  | MEDIUM   | No         |
| `ops-helpdesk-app-crashes.yml`             | MEDIUM   | No         |
| `ops-helpdesk-icloud-storage.yml`          | LOW      | No         |
| `ops-helpdesk-update-stale.yml`            | LOW      | No         |
| `ops-home-directory-permissions.yml`       | MEDIUM   | No         |
| `ops-login-items.yml`                      | LOW      | No         |
| `ops-mdm-profile-count.yml`                | MEDIUM   | No         |
| `ops-memory-pressure.yml`                  | MEDIUM   | No         |
| `ops-os-version-current.yml`               | MEDIUM   | No         |
| `ops-osquery-version.yml`                  | MEDIUM   | No         |
| `ops-pending-restart.yml`                  | LOW      | No         |
| `ops-process-count.yml`                    | MEDIUM   | No         |
| `ops-promiscuous-interface.yml`            | HIGH     | No         |
| `ops-reboot-recent.yml`                    | LOW      | No         |
| `ops-spotlight-enabled.yml`                | MEDIUM   | No         |
| `ops-ssh-known-hosts.yml`                  | LOW      | No         |
| `ops-thermal-throttling.yml`               | MEDIUM   | No         |
| `ops-time-machine.yml`                     | LOW      | No         |
| `ops-unexpected-kernel-extensions.yml`     | HIGH     | ⚠️ Yes     |
| `ops-unsigned-processes.yml`               | HIGH     | No         |


### Threat hunting (12 policies)


| Policy                                  | Category       | Allowlist? |
| --------------------------------------- | -------------- | ---------- |
| `threat-cron-jobs.yml`                  | Persistence    | ⚠️ Yes     |
| `threat-encrypted-file-extensions.yml`  | Ransomware     | No         |
| `threat-fileless-processes.yml`         | Active Threat  | ⚠️ Yes     |
| `threat-high-permission-extensions.yml` | Browser Threat | ⚠️ Yes     |
| `threat-login-items-unusual-path.yml`   | Persistence    | No         |
| `threat-modified-system-binaries.yml`   | Rootkit        | No         |
| `threat-processes-from-tmp.yml`         | Active Threat  | No         |
| `threat-ransom-notes.yml`               | Ransomware     | No         |
| `threat-suspicious-connections.yml`     | Network / C2   | No         |
| `threat-unexpected-listeners.yml`       | Network / C2   | ⚠️ Yes     |
| `threat-unknown-launch-agents.yml`      | Persistence    | ⚠️ Yes     |
| `threat-unknown-launch-daemons.yml`     | Persistence    | ⚠️ Yes     |


---

## Further reading

- [FleetDM documentation](https://fleetdm.com/docs)
- [osquery table reference](https://osquery.io/schema)
- [osquery on macOS — supported tables](https://osquery.io/schema/5.10.0/#darwin)
- [MITRE ATT&CK macOS techniques](https://attack.mitre.org/matrices/enterprise/macos/)  
— useful for understanding what the threat policies are detecting