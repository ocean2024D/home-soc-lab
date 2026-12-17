# Home SOC Lab – Wazuh, Suricata, Shuffle (SOAR), TheHive

A home Security Operations Center (SOC) lab built with free, open-source tools.
The goal: detect suspicious activity, **enrich** it automatically, open a case, and respond. It is the same workflow used in a real SOC, automated with a SOAR playbook.

> **In one sentence:** This lab detects attacks and vulnerabilities on a monitored machine and handles them automatically, from alert to case.

## Highlights so far
| What | Result |
| --- | --- |
| SIEM + endpoint | Wazuh in Docker, agent on an Ubuntu VM, reporting live |
| Vulnerability management | Full scan: **2,432 findings, 34 Critical**; 98% in one package (kernel) → patch plan ready |
| Alert triage | 49 "Trojaned file" alerts investigated, proven **false positive** with package hash checks |
| Tuning | Narrow exception rule written and verified: **49 → 0** false positives per scan |
| Risk thinking | Blind spot of the rule documented and covered by File Integrity Monitoring |
| Compliance | Alerts mapped to **GDPR** articles (Art. 32, Art. 35) on the Wazuh GDPR dashboard |

---

## Architecture

```mermaid
flowchart LR
    S[Suricata<br/>IDS - network traffic] --> W[Wazuh<br/>SIEM - alerts]
    W --> SH[Shuffle<br/>SOAR - playbooks]
    SH <--> VT[VirusTotal<br/>reputation check]
    SH <--> M[MISP<br/>threat intelligence]
    SH -->|if malicious| H[TheHive<br/>case management]
```

| Tool | Role in the SOC | Status |
| --- | --- | --- |
| Wazuh (Docker) | SIEM, log collection, vulnerability detection | ✅ Running |
| Wazuh agent | Endpoint monitoring on the Ubuntu VM | ✅ Running |
| Suricata | Network IDS | ✅ Running |
| Shuffle | SOAR, automated playbooks | ⏳ Planned |
| VirusTotal API | IP / domain / hash reputation | ⏳ Planned |
| TheHive | Case management | ⏳ Planned |
| MISP | Threat intelligence | ⏳ Planned |

### Lab setup

| Component | Details |
| --- | --- |
| Host | Windows + Docker Desktop (Wazuh manager, indexer, dashboard) |
| Monitored endpoint | VirtualBox VM `pink-ocean`, Ubuntu 26.04.1 LTS (as reported by Wazuh), 4 GB RAM |
| Network | VirtualBox NAT (private lab network) |
| Agent | `ubuntu-vm` (ID 002), Wazuh v4.14.10 |

---

## Progress log

### Day 1 – 16 December 2026: Endpoint rebuild and first vulnerability scan

**What I did**
- Rebuilt the Ubuntu VM from scratch.
- Redeployed the Wazuh agent (`ubuntu-vm`, ID 002) and connected it to the manager.
- Took a clean VM snapshot so I can restore a known-good state at any time.

**Problems I hit and how I solved them**

| Problem | Cause | Fix |
| --- | --- | --- |
| Old Wazuh agent missing | The VM was rebuilt, so the agent was gone | Removed the old agent in the dashboard, deployed a new one with *Deploy new agent* |

**Lesson learned:** Take a snapshot after every working milestone. A rebuild costs hours, a snapshot restore costs seconds.

---

## Report: First vulnerability scan (`ubuntu-vm`)

**Source:** Wazuh *Vulnerability Detection → Inventory*, filter `agent.id: 002`

![Wazuh vulnerability inventory for ubuntu-vm](day1-vulnerability-inventory.png)
*Wazuh Vulnerability Detection → Inventory for agent 002: 161 findings, all visible ones in the kernel package.*

### Summary
- First look (16 Dec, scan still running): **161 vulnerabilities** in the inventory.
- Full scan (17 Dec): **2,432 findings** (see the update below).
- Every finding visible on the first page belongs to one package: the Linux kernel **`linux-image-7.0.0-48-generic`** (version `7.0.0-48.48`).
- Severities seen are **High** and **Medium**. Some CVEs have no severity yet (`-`), which usually means they have not been scored.

### Update – full scan completed (17 Dec)

![Vulnerability Detection dashboard for ubuntu-vm](day2-vulnerability-dashboard.png)
*Vulnerability Detection dashboard after the full scan of agent 002.*

| Severity | Count |
| --- | --- |
| Critical | 34 |
| High | 445 |
| Medium | 634 |
| Low | 147 |
| Pending evaluation (no score yet) | 1,172 |
| **Total** | **2,432** |

- **98% of findings (2,385) are in one package:** the kernel `linux-image-7.0.0-48-generic`. The other 47 are in `firefox`.
- Almost half have **no score yet** (score `-1`, "Pending evaluation"). They cannot be prioritised until they are scored.
- The "Top 5 vulnerabilities" are very old CVEs (2012–2017) on a 2026 kernel. These are candidates for **false positives** and need manual checking.
- Wazuh reports the OS as **Ubuntu 26.04.1 LTS**; the VirtualBox profile still says 25.04. Lesson: trust the agent's data, not the VM label.

**Priority:** the 34 Critical findings first, then High. Patching the kernel should remove most of them at once.

### Sample findings

| CVE | Package | Severity | Description (short) |
| --- | --- | --- | --- |
| CVE-2026-99270 | linux-image-7.0.0-48-generic | High | Linux kernel vulnerability |
| CVE-2026-99239 | linux-image-7.0.0-48-generic | High | Linux kernel vulnerability |
| CVE-2026-98869 | linux-image-7.0.0-48-generic | High | Linux kernel vulnerability |
| CVE-2022-3238 | linux-image-7.0.0-48-generic | High | Double-free flaw |
| CVE-2022-2961 | linux-image-7.0.0-48-generic | High | Use-after-free flaw |
| CVE-2022-4543 | linux-image-7.0.0-48-generic | Medium | "EntryBleed" flaw |
| CVE-2022-41848 | linux-image-7.0.0-48-generic | Medium | Flaw in `synclink_cs.c` driver |

### Analysis
- The findings are concentrated in **one component**, so a single kernel update could fix most of them.
- A new install is not automatically secure. The ISO image is older than the latest security patches.
- Some old CVEs (2022) appear on a new kernel. These need manual checking: they may be already fixed upstream, or the vendor may not consider them exploitable (possible **false positives**).

### Remediation plan (CVE patching workflow)
1. **Patch:** update the system and reboot into the new kernel
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo reboot
   ```
2. **Rescan:** wait for the next Wazuh scan and compare with this baseline (2,432 findings, 34 Critical).
3. **Verify:** for each CVE that remains, check the Ubuntu security tracker to see whether it is really unpatched.
4. **Mitigation plan:** if a vulnerability remains after patching, document a mitigation (disable the affected module or service, restrict access) and track it as a case.

> Next step: automate this with Shuffle. When Wazuh finds a **critical** CVE, open a case in TheHive automatically.

---

## Day 2 – 17 December 2026: Alert triage – "Trojaned version of file detected"

### The alert
Wazuh **Malware Detection** raised **49 alerts** on `ubuntu-vm`.

| Field | Value |
| --- | --- |
| Rule ID / level | 510 / 7 |
| Rule | Host-based anomaly detection event (rootcheck) |
| Title | Trojaned version of file detected |
| Files flagged | 10 core utilities: `cat`, `chgrp`, `chmod`, `chown`, `date`, `echo`, `env`, `ls`, `md5sum`, `uname` (each under `/bin` and `/usr/bin`) |
| Signature | `bash\|^/bin/sh\|file\.h\|proc\.h\|/dev/\|^/bin/.*sh` (Generic) |
| Compliance mapping | GDPR `IV_35.7.d` (added automatically by Wazuh) |

![Rootcheck alerts list](day2-rootcheck-alerts-list.png)
*Events tab: the same rule 510 fires every few seconds during a rootcheck scan.*

![Malware Detection dashboard](day2-malware-detection-dashboard.png)
*Two bursts: ~29 alerts at the first scan (16 Dec, 22:10) and ~20 at the next scan (17 Dec, ~09:50). 29 + 20 = 49. The scan repeats, so the noise repeats.*

### Investigation

**Step 1 – Which file and why?**

![Alert detail for /usr/bin/chmod](day2-alert-detail-chmod.png)
*`/usr/bin/chmod` was flagged because it contains a string matching the generic signature (e.g. `/dev/`). This is a text match, not detected malicious behaviour.*

![Alert detail for /usr/bin/env](day2-alert-detail-env.png)
*Same signature on `/usr/bin/env`. The alert detail also shows the GDPR mapping.*

**Step 2 – Is the file original?** Both files come from the `coreutils` package. I compared them with the official package hashes:
```bash
dpkg --verify coreutils
```
Result: **no output** → every file in `coreutils` matches the original Ubuntu package.

**Step 3 – Is anything else on the system modified?**
```bash
sudo dpkg --verify
```
Result: [full output](day2-dpkg-verify.txt). **No system binary is listed.** All lines belong to the Wazuh agent itself:

| Output | Meaning | Verdict |
| --- | --- | --- |
| `missing /var/ossec/packages_files/...` | Installer files removed by Wazuh after installation | Expected |
| `??5?????? /var/ossec/etc/ossec.conf`, `client.keys` | Agent config changed during registration with the manager | Expected |
| `missing c /etc/init.d/wazuh-agent` | Old init script not used (systemd runs the agent) | Expected |

### Verdict
**False positive.** The 49 alerts come from a simple string signature matching normal Linux binaries. Package integrity checks confirm the files are original.

### Response: tuning
Because rootcheck runs periodically, these alerts would come back on every scan (**alert fatigue**). The fix is a narrow exception rule that silences only the verified files, not the whole rootcheck module:

```xml
<group name="rootcheck,">
  <rule id="100100" level="0">
    <if_sid>510</if_sid>
    <field name="title">Trojaned version of file detected</field>
    <field name="file" type="pcre2">^(/usr)?/bin/(cat|chgrp|chmod|chown|date|echo|env|ls|md5sum|uname)$</field>
    <description>Known false positive: original Ubuntu coreutils binary (verified with dpkg --verify)</description>
  </rule>
</group>
```
How I got the list of flagged files (inside the Wazuh manager container):
```bash
grep "Trojaned version" /var/ossec/logs/alerts/alerts.log | grep -o "file '[^']*'" | sort -u
```
![Flagged files listed from the manager container](day2-flagged-files-list.png)
*Docker Desktop → wazuh.manager container → Exec: unique list of files flagged as trojaned.*

Result: 20 paths, but only **10 programs**. On Ubuntu `/bin` is a link to `/usr/bin`, so every file appears twice. All 10 belong to the `coreutils` package, which passed `dpkg --verify`.

![Custom rule in local_rules.xml](day2-local-rules-xml.png)
*Wazuh dashboard → Server management → Rules → Custom rules → local_rules.xml: rule 100100 added under the default example.*

*Status: ✅ applied and verified.*

### Verification
| | Before the rule | After the rule |
| --- | --- | --- |
| Rule 510 "Trojaned" alerts | 49 (two scans, ~29 + ~20) | **0 new** |
| Last alert | 17 Dec, 09:54 | none after the rule (applied ~10:38) |
| Rootcheck scan after the rule | – | ✅ completed (agent restarted, "Ending rootcheck scan" in the agent log) |

![Rule 510 search after the rule](day2-rule-verified.png)
*DQL search `rule.id:510` up to 17 Dec, 11:15. The newest alert is still 09:54. A full rootcheck scan ran after the rule and produced no new alerts.*

Commands used:
```bash
# on the agent: restart to trigger a new rootcheck scan
sudo systemctl restart wazuh-agent
# confirm the scan really finished
sudo grep -i "rootcheck scan" /var/ossec/logs/ossec.log | tail -n 4
```

**Result: ✅ the exception rule works. 49 → 0 false positives per scan.**

### Residual risk and compensating control
The exception rule creates a small blind spot: if one of these 10 binaries were really replaced by a trojan, **rootcheck would no longer alert**.

This risk is covered by a second, stronger control: **File Integrity Monitoring (syscheck)**. Wazuh monitors `/bin` and `/usr/bin` by default and stores a hash of every file. Any change to `ls`, `chmod` etc. raises **rule 550 – "Integrity checksum changed"**, which is independent of rule 510. FIM checks whether the file *really changed*; rootcheck only matches strings inside it.

Improvement: FIM scans every 12 hours by default. For near-instant detection, enable real-time monitoring on the agent (`/var/ossec/etc/ossec.conf`):
```xml
<directories realtime="yes">/usr/bin,/usr/sbin</directories>
```
*Status: ⏳ planned.*

This is **defense in depth**: a noisy control was tuned only after confirming another control still covers the same risk.

### Bonus: compliance view (GDPR)
Wazuh tags many of its rules with compliance requirements (GDPR, PCI DSS, HIPAA, NIST). The **GDPR dashboard** collects every alert that carries a GDPR tag. It is a **mapping**, not a detected GDPR violation.

| Tag | GDPR article | Typical alerts |
| --- | --- | --- |
| `IV_35.7.d` | Art. 35(7)(d): measures and safeguards to address risks | Integrity and anomaly checks (e.g. rootcheck, file integrity) |
| `IV_32.2` | Art. 32(2): risks of unauthorised access, alteration or loss of data | Authentication and access events (e.g. logins, sudo) |

![GDPR dashboard](day2-gdpr-dashboard.png)
*All GDPR-tagged alerts come from `ubuntu-vm`. Most carry `IV_35.7.d`.*

![GDPR requirements over time](day2-gdpr-over-time.png)
*One big peak (~460 alerts) around 22:30 on 16 Dec, right after the agent was installed and ran its first scans, then a small rise at the next scan this morning.*

**Takeaway:** the same alert can serve two audiences: the SOC analyst (is it a threat?) and the compliance team (which control does it prove?). Tuning false positives also cleans up the compliance reports.

### Useful DQL queries
| Goal | Query |
| --- | --- |
| All "Trojaned file" alerts | `rule.id:510` |
| One file only | `rule.id:510 and data.file:"/usr/bin/ls"` |

### What this shows
- Triage based on evidence, not assumptions: **identify → verify → enrich → decide → tune**
- Telling a real threat from noise
- Reducing alert fatigue without creating blind spots

---

## Day 3 – 17 December 2026: Suricata (network IDS) connected to Wazuh

**Goal:** see network attacks in Wazuh, not only host events. Suricata runs on the monitored VM, writes its alerts to `eve.json`, and the Wazuh agent forwards that file to the manager.

**Setup (about 3 minutes for the install itself):**
```bash
# 1. install
sudo apt update
sudo apt install suricata -y
suricata -V                      # → 8.0.3

# 2. listen on the VM's network card (found with: ip a)
sudo sed -i 's/interface: eth0/interface: enp0s3/g' /etc/suricata/suricata.yaml

# 3. download the free Emerging Threats rules and restart
sudo suricata-update
sudo systemctl restart suricata
sudo systemctl status suricata   # → active (running)

# 4. tell the Wazuh agent to read Suricata's alerts
echo '<ossec_config><localfile><log_format>json</log_format><location>/var/log/suricata/eve.json</location></localfile></ossec_config>' | sudo tee -a /var/ossec/etc/ossec.conf
sudo tail -3 /var/ossec/etc/ossec.conf   # check the lines were added
sudo systemctl restart wazuh-agent
```
*Wazuh already ships with Suricata decoders and rules, so nothing is needed on the manager.*

**Test:** `testmynids.org` is a harmless page made for testing IDS tools (`sudo apt install curl -y` first, curl was not installed):
```bash
curl http://testmynids.org/uid/index.html
```

**Result – first Suricata alert in Wazuh** (Threat Hunting, DQL `rule.groups:suricata`):

![First Suricata alert in Wazuh](day3-suricata-first-alert.png)
*Rule 86601, level 3: "ET INFO GNU/Linux APT User-Agent Outbound likely related to package management". Suricata saw the VM download curl with `apt`. Low severity and expected, but it proves the full chain works: network traffic → Suricata → eve.json → Wazuh agent → Wazuh dashboard.*

*Status: ✅ pipeline working · ⏳ waiting for the testmynids alert (expected: "GPL ATTACK_RESPONSE id check returned root").*

### Detection engineering: custom Suricata rule for outbound port scans
**Test:** `sudo nmap -Pn -p 1-100 scanme.nmap.org` from the monitored VM (`scanme.nmap.org` is Nmap's official target that allows scanning; `-Pn` because VirtualBox NAT blocks ping).

**Gap found:** no alert. The Emerging Threats rules do include outbound scan rules, but they target specific ports across *many hosts* (horizontal scans, e.g. SSH/445 worms). My test was *one host, many ports* (vertical scan), which none of them covered.

**Rule written** (`/var/lib/suricata/rules/local.rules`, added under `rule-files` in `suricata.yaml`):
```
alert tcp $HOME_NET any -> $EXTERNAL_NET any (msg:"LAB - Possible outbound port scan"; flags:S; detection_filter:track by_src, count 20, seconds 10; classtype:attempted-recon; sid:1000001; rev:1;)
```
- Only connection attempts (`flags:S`) from my network to the outside
- Alert when one source sends **more than 20 SYNs in 10 seconds**
- MITRE ATT&CK: **T1046 – Network Service Discovery**
- Why it matters: an internal host scanning outward can mean a compromised machine, malware or misuse

**Validation:** `sudo suricata -T` (config loaded), restart, re-run the scan:

![Custom rule firing in Wazuh](day3-custom-rule-portscan.png)
*Wazuh Threat Hunting, `rule.groups:suricata`: "LAB - Possible outbound port scan" from ubuntu-vm. ✅ Detection works end to end: nmap → Suricata custom rule → eve.json → Wazuh.*

**Tuning needed (next step):**
| Problem | Fix |
| --- | --- |
| One scan created **~80 alerts** (one per SYN after the threshold) | Replace `detection_filter` with `threshold: type both, track by_src, count 20, seconds 10` → 1 alert per scan window |
| Arrives in Wazuh as **level 3** (all Suricata alerts use rule 86601) | Custom Wazuh rule on `data.alert.signature_id: 1000001` with a higher level (e.g. 10) |
| Slow scans (below 20 SYN / 10 s) are missed | Known trade-off: lower threshold = more false positives |

### Attack simulation 2: Denial of Service (SYN flood)
**Goal:** generate a DoS and detect it. Done safely: the target is my own machine (the VM's gateway `10.0.2.2`, i.e. the Windows host), never an external site. One VM = single-source **DoS** (a real DDoS is distributed across many hosts).

**Tool:** `hping3` crafts raw packets. `--flood` sends SYN packets as fast as possible.
```bash
sudo apt install hping3 -y
# custom Suricata rule: >100 SYN to one destination in 1 second
echo 'alert tcp $HOME_NET any -> any any (msg:"LAB - Possible SYN flood (DoS)"; flags:S; threshold:type both, track by_dst, count 100, seconds 1; classtype:attempted-dos; sid:1000002; rev:1;)' | sudo tee /var/lib/suricata/rules/local.rules
sudo systemctl restart suricata
# the attack (stop with Ctrl+C after ~5s)
sudo hping3 -S --flood -p 80 10.0.2.2
```

![SYN flood detected in Wazuh](day3-dos-syn-flood.png)
*Wazuh Threat Hunting: "LAB - Possible SYN flood (DoS)" from ubuntu-vm. ✅ Detection works.*

**Raising the alert level in Wazuh.** All Suricata alerts arrive as rule 86601, level 3 — too low for a DoS. I wrote a custom Wazuh rule that matches only my DoS signature and raises it to level 10:
```xml
<group name="suricata,attack,">
  <rule id="100200" level="10">
    <if_sid>86601</if_sid>
    <field name="data.alert.signature_id">1000002</field>
    <description>Suricata: SYN flood / DoS attack detected (LAB custom rule)</description>
    <mitre>
      <id>T1498</id>
    </mitre>
  </rule>
</group>
```
MITRE ATT&CK: **T1498 – Network Denial of Service**.

**DoS vs DDoS:** DoS = one source (what I did). DDoS = many sources at once, usually a botnet of compromised machines; much harder to stop because you can't just block one IP. Mitigation at scale uses services like Cloudflare, Akamai or AWS Shield that absorb the traffic before it reaches the server.

**⚠️ Safety / legality:** flooding is only legal against your own systems. Never run this against a company network or someone else's server without written permission.

---

## Roadmap
- [x] Docker Desktop + Wazuh manager
- [x] Wazuh agent on Ubuntu VM
- [x] First vulnerability scan + report
- [x] First alert triage: rootcheck false positive
- [x] Apply the tuning rule and confirm the alerts stop
- [ ] Patch and rescan (before/after comparison)
- [x] Suricata → Wazuh integration
- [ ] Real-time File Integrity Monitoring on `/usr/bin`, `/usr/sbin`
- [ ] Wazuh + VirusTotal integration (automatic hash check of changed files)
- [ ] Shuffle + VirusTotal playbook (IP reputation)
- [ ] TheHive automatic case creation
- [ ] MISP threat intelligence
- [x] Attack simulations: outbound port scan + SYN flood DoS (custom Suricata + Wazuh rules)
- [ ] More attack simulations: SSH brute force (Wazuh), suspicious file hash (VirusTotal)
- [ ] MITRE ATT&CK mapping and GDPR compliance dashboard
- [ ] Microsoft Sentinel version with Logic Apps playbooks
- [ ] 3-minute demo video

---

## Skills shown
`SIEM` · `SOAR` · `Vulnerability management` · `Alert triage` · `Threat intelligence enrichment` · `Incident response` · `Docker` · `Linux` · `Virtualization` · `Troubleshooting`
