# 17A Cyber Warfare Officer Portfolio: Projects & Homelab Roadmap

> Purpose: Build a practical, documented portfolio demonstrating technical foundations, systems thinking, disciplined testing, and communication relevant to an Army National Guard 17A Cyber Warfare Officer candidate.
>
> This is a personal learning roadmap, not an official Army selection rubric. Projects do not guarantee selection, branch assignment, or a security clearance.

## Guiding principles

- Work only on systems you own or are explicitly authorized to test.
- Use synthetic data, intentionally vulnerable training targets, and simulated enterprise environments.
- Never connect offensive tooling or vulnerable targets to military, employer, school, or third-party networks.
- Do not publish classified, CUI, OPSEC-sensitive, personal, or restricted information.
- Prefer a few complete, reproducible projects over many unfinished repositories.
- Document the threat model, architecture, setup, test evidence, limitations, and after-action review for every project.

## The 10-project portfolio

Projects are ordered to progress from networking and systems fundamentals through defensive operations, automation, and operational planning. Several extend work already represented in this GitHub portfolio.

### 1. Segmented Cyber Range and Network Architecture

**Goal:** Design and operate a small, segmented enterprise-style cyber range.

- Build separate management, services, simulated enterprise, monitoring, and isolated range network segments.
- Configure virtual switches or VLANs, firewall rules, routing policy, DNS, DHCP, and centralized logging.
- Document allowed and denied traffic flows; test that segmentation works.
- Deliver an architecture diagram, IP plan, firewall matrix, and validation scripts.

**Demonstrates:** TCP/IP, routing, segmentation, infrastructure design, security boundaries, and technical documentation.

**Suggested stack:** Proxmox VE, Linux bridges or VLAN-aware bridges, OPNsense or pfSense, Debian/Ubuntu, Wireshark.

### 2. Network Visibility and Protocol Analysis Toolkit

**Goal:** Turn packet captures and network metadata into useful operational insight.

- Capture traffic generated inside your lab.
- Analyze DNS, DHCP, TCP, TLS metadata, and common service patterns.
- Create scripts summarizing hosts, conversations, protocol distribution, and unusual connection patterns.
- Produce a CLI report or dashboard with timestamps and evidence references.

**Demonstrates:** Network fundamentals, packet analysis, scripting, troubleshooting, and reporting.

**Suggested stack:** Wireshark, tcpdump, Zeek, Python, Pandas.

### 3. Defensive Network Monitoring and Detection Engineering

**Goal:** Create and validate detections for suspicious activity in a simulated enterprise.

- Collect endpoint and network telemetry.
- Write detections for repeated authentication failures, unusual DNS activity, unexpected remote administration, and suspicious process execution.
- Map detections to MITRE ATT&CK techniques where appropriate.
- Track false positives, coverage, and tuning decisions.

**Demonstrates:** Defensive cyber operations, detection logic, telemetry engineering, and analytical judgment.

**Suggested stack:** Wazuh or Security Onion, Sysmon, Zeek, Sigma, MITRE ATT&CK.

### 4. Incident Response Automation and Case Management

**Goal:** Build a repeatable workflow from alert to documented incident.

- Ingest sample alerts from your monitoring stack.
- Enrich events with host, user, process, and network context.
- Assign severity, preserve evidence references, and create an incident timeline.
- Generate an incident report and lessons-learned record.
- Keep response actions simulated or limited to lab assets.

**Demonstrates:** Incident handling, automation, evidence discipline, prioritization, and communication.

**Suggested stack:** Python, FastAPI, SQLite or PostgreSQL, Wazuh API, TheHive (optional).

### 5. Identity, Directory Services, and Privilege Monitoring Lab

**Goal:** Understand how identity and access control affect enterprise security.

- Build a small Windows Server Active Directory domain with Windows clients in an isolated lab.
- Configure users, groups, organizational units, Group Policy, service accounts, and least privilege.
- Enable auditing and monitor authentication and privilege changes.
- Demonstrate controlled misconfiguration scenarios and remediate them.

**Demonstrates:** Enterprise identity, Windows administration, access control, auditing, and defensive hardening.

**Suggested stack:** Windows Server evaluation, Windows client evaluation, Sysmon, Wazuh.

### 6. Cloud Security Monitoring and Threat Detection

**Goal:** Extend defensive visibility into cloud infrastructure.

- Use a dedicated cloud sandbox/account with budget alerts and least-privilege access.
- Generate synthetic or controlled audit events.
- Detect suspicious API patterns, privilege changes, unusual sign-ins, and disabled logging.
- Document alert logic, cost controls, and cleanup procedures.

**Demonstrates:** Cloud security, audit logging, event analysis, infrastructure-as-code awareness, and cost discipline.

**Suggested stack:** AWS CloudTrail, EventBridge, Lambda, S3, AWS SAM, Python.

**Build on:** Your existing CloudTrail Anomaly Alerter repository.

### 7. Host Hardening and File Integrity Baseline

**Goal:** Establish a measurable security baseline for Linux and Windows lab systems.

- Define secure configuration baselines for selected lab hosts.
- Automate configuration checks and file-integrity monitoring.
- Record deviations, severity, remediation guidance, and verification results.
- Compare baseline results before and after hardening.

**Demonstrates:** System administration, configuration management, integrity monitoring, and measurable remediation.

**Suggested stack:** Ansible, OpenSCAP or Lynis, osquery, SHA-256, your File Integrity Monitor project.

### 8. Threat Intelligence and Indicator Enrichment Pipeline

**Goal:** Convert public, non-sensitive threat data into useful defensive context.

- Ingest public threat feeds or curated sample indicators.
- Normalize domains, IPs, hashes, timestamps, and source confidence.
- Deduplicate and enrich indicators while preserving provenance and retrieval time.
- Produce a human-readable intelligence summary and export format for lab detections.
- Label stale, unverified, or low-confidence indicators.

**Demonstrates:** Data engineering, threat research, source evaluation, automation, and analytical writing.

**Suggested stack:** Python, STIX/TAXII concepts, MISP (optional), SQLite, public feeds.

### 9. Secure Communications and Resilient Network Services Lab

**Goal:** Explore how to design dependable, protected communications services.

- Build a private lab VPN between your own lab segments or devices.
- Configure DNS resolution, authenticated administration, certificate-based service access, and encrypted backups.
- Test service availability, recovery after failure, and key/certificate rotation.
- Document trust boundaries, dependencies, recovery steps, and failure modes.

**Demonstrates:** Secure networking, service operations, resilience, key-management concepts, and troubleshooting.

**Suggested stack:** WireGuard, Unbound, Pi-hole, SSH, TLS certificates, encrypted backups.

**Build on:** Your Raspberry Pi 4 DNS setup and Proxmox environment.

### 10. Cyber Operations Planning and Tabletop Exercise

**Goal:** Demonstrate the ability to translate technical findings into an organized operational plan and communicate decisions.

- Create a fictional organization, mission, network diagram, assets, and constraints.
- Design a tabletop exercise involving a simulated cyber incident.
- Define objectives, assumptions, roles, decision points, reporting cadence, and escalation criteria.
- Produce a decision log, risk register, communications plan, and after-action report.
- Keep the scenario fictional and unclassified; do not reproduce real unit procedures or sensitive details.

**Demonstrates:** Mission analysis, planning, leadership, risk management, concise briefing, and after-action learning.

**Suggested stack:** Markdown, Mermaid diagrams, draw.io, incident timeline, and a briefing document.

## Recommended build order

Do not attempt all ten at once. Complete a small number thoroughly, then expand.

| Phase | Projects | Completion target |
|---|---|---|
| Foundation | 1. Segmented range; 2. Network visibility | Working topology, traffic captures, diagrams, repeatable tests |
| Defensive operations | 3. Detection engineering; 4. Incident response | Working alerts, tested detections, incident timeline and report |
| Enterprise systems | 5. Identity; 7. Host hardening | Domain lab, audit events, baseline and remediation evidence |
| Advanced integration | 6. Cloud monitoring; 8. Threat intelligence; 9. Secure communications | Integrated data flows, automation, recovery tests |
| Leadership and synthesis | 10. Tabletop exercise | Briefing, decision log, risk register, after-action report |

**Portfolio priority:** Projects 1, 3, 4, 5, and 10 create a strong end-to-end story: build a network, observe it, detect and respond to events, understand enterprise identity, and communicate an operational plan.

---

## Homelab architecture

### Existing equipment and services

This design starts with the equipment and work already documented in this repository:

- GMKtec G3 Pro Mini PC, Intel Core i3-10110U.
- Proxmox VE host.
- 8 GB DDR4 RAM and 256 GB SSD listed in the current repository README.
- 1 TB M.2 NVMe drive encrypted with LUKS for personal-cloud data.
- Nextcloud LXC.
- Kali Linux VM on a separate virtual lab bridge.
- Raspberry Pi 4 Model B used for home DNS services, including Pi-hole and Unbound.
- Existing work with network scanning, file integrity monitoring, CloudTrail anomaly detection, and log anomaly detection.

**Hardware note:** The current README lists 8 GB RAM. Before buying memory, verify the exact GMKtec model's supported capacity, module type, and configuration. The current hardware is suitable for a small foundational lab, but constrained when running a Windows domain, SIEM, multiple endpoints, and vulnerable targets simultaneously.

### Target logical topology

~~~text
                         Internet
                            |
                    Home router / firewall
                            |
                  Managed switch (optional)
                            |
             +--------------+----------------+
             |              |                |
        Home network   Lab networks     Management
             |              |                |
       Personal devices  Proxmox bridges   Admin workstation
             |
       Raspberry Pi 4
       Pi-hole + Unbound
       (DNS service)

                 Proxmox VE host
                       |
       +---------------+-------------------------------+
       |               |              |                |
   vmbr0 / LAN      vmbr-mgmt      vmbr-enterprise   vmbr-range
   Existing host    Host/admin     Simulated users   Isolated
   services         management    and servers       attack/targets
       |               |              |                |
   Nextcloud       Admin access   AD / Linux VMs    Kali + vulnerable
   (LXC)           restricted     endpoints         training targets

                 vmbr-monitoring
                       |
                 Wazuh / Zeek /
                 log collection
~~~

This is a logical design, not a claim that every network is already implemented. Proxmox bridges alone do not provide complete isolation if the host can route between them. Enforce firewall policy, restrict management access, disable unintended forwarding, and validate the boundaries.

### Network zones

| Zone | Purpose | Security rule |
|---|---|---|
| Management | Proxmox administration and trusted admin workstation | Allow only trusted admin devices and required management ports |
| Home / services | Personal devices and Nextcloud | Do not expose lab targets to this network |
| Enterprise simulation | Windows domain, Linux servers, test clients | Permit only explicitly required services |
| Monitoring | SIEM, packet analysis, log collection | Receive telemetry; tightly restrict administrative access |
| Cyber range | Kali and intentionally vulnerable targets | No direct route to home or production networks; no public exposure |

If you use VLANs, configure them consistently on the router/firewall, managed switch, and Proxmox. If you use virtual bridges only, keep the range bridge without a physical uplink and verify that no host routing or firewall rule creates an unintended path.

### Suggested virtual machines and services

| System | Role | Initial allocation* |
|---|---|---:|
| Proxmox VE | Hypervisor | Host |
| Debian/Ubuntu LXC | Utility services and scripts | 1 vCPU / 1 GB RAM |
| Kali Linux | Authorized testing workstation | 2 vCPU / 2–4 GB RAM |
| Debian/Ubuntu server | Enterprise Linux workload | 1–2 vCPU / 1–2 GB RAM |
| Windows Server evaluation | Active Directory and DNS lab | 2 vCPU / 4 GB RAM |
| Windows client evaluation | Simulated endpoint | 2 vCPU / 4 GB RAM |
| Wazuh all-in-one or equivalent | Endpoint telemetry and SIEM | Start after RAM upgrade; size per current vendor guidance |
| Zeek sensor | Network telemetry | 1–2 vCPU / 1–2 GB RAM, depending on traffic |

*Rough starting allocations, not guaranteed minimums. Do not run all of these concurrently on the current 8 GB host. Begin with one or two lightweight guests, use snapshots carefully, and expand RAM and storage only after checking hardware compatibility.

### Hardware upgrade priorities

1. **Memory first:** Verify the platform's supported maximum and upgrade from the listed 8 GB if possible. 16 GB is a useful next step; 32 GB or more is preferable for concurrently running a Windows domain and monitoring stack, if supported.
2. **Storage capacity:** Keep VM disks, ISO images, and snapshots organized. Monitor SSD wear and free space. Snapshots are not backups.
3. **Network segmentation:** A managed switch and router/firewall with VLAN support are useful when you need physical separation between devices and virtual networks.
4. **Backup and recovery:** Maintain encrypted backups of important configurations and project data on a separate device or destination. Test restoration.
5. **Dedicated endpoint:** An older spare laptop or desktop can provide a realistic client or sensor, but is optional.

### Raspberry Pi 4 role

Keep the Raspberry Pi as a small, always-on network-services node:

- Pi-hole for DNS filtering.
- Unbound as the recursive resolver.
- SSH administration using keys.
- Regular OS updates and configuration backups.
- Monitoring of DNS availability and query behavior.

Keep its administration interface accessible only from trusted management devices. If the Pi serves the home network, do not make it a bridge between the home network and the isolated cyber range.

---

## Documentation standard for every project

- [ ] Clear problem statement and learning objectives
- [ ] Scope, authorization statement, and safety boundaries
- [ ] Architecture or data-flow diagram
- [ ] Hardware/software prerequisites and versions
- [ ] Reproducible installation and configuration instructions
- [ ] Test cases with expected and actual results
- [ ] Screenshots, sanitized logs, or other evidence
- [ ] Security considerations and limitations
- [ ] Troubleshooting notes
- [ ] Short after-action review: what worked, what failed, what changed
- [ ] No secrets, tokens, personal data, classified information, or CUI in the repository

## Suggested repository layout

~~~text
lobo-homelab/
├── README.md
├── docs/
│   ├── 01-proxmox-setup.md
│   ├── 02-network-design.md
│   ├── 03-luks-encryption.md
│   ├── 04-nextcloud-setup.md
│   ├── 05-kali-setup.md
│   └── 06-17a-projects-and-homelab-roadmap.md
├── projects/
│   ├── 01-segmented-cyber-range/
│   ├── 02-network-visibility/
│   ├── 03-detection-engineering/
│   ├── 04-incident-response/
│   ├── 05-identity-lab/
│   ├── 06-cloud-security-monitoring/
│   ├── 07-host-hardening/
│   ├── 08-threat-intelligence/
│   ├── 09-secure-communications/
│   └── 10-cyber-operations-tabletop/
└── diagrams/
~~~

## Professional portfolio description

> I build and document a segmented cybersecurity lab to develop practical skills in network architecture, defensive monitoring, incident response, cloud security, identity management, and secure communications. My projects emphasize authorized testing, repeatable validation, technical documentation, and translating technical findings into clear operational recommendations.

Keep the portfolio honest: distinguish completed work from planned work, and describe exactly what you personally designed, implemented, tested, and documented.


## ASUS laptop with Kali Linux

The ASUS laptop running Kali Linux is a second, physical lab system. Use it as your **dedicated operator/workstation platform**, while the GMKtec Proxmox host runs the virtual infrastructure, enterprise targets, monitoring services, and cyber range.

### Recommended role split

| System | Primary role |
|---|---|
| ASUS laptop — Kali Linux | Operator workstation for authorized testing, packet analysis, scripting, SSH administration, and documentation |
| GMKtec mini PC — Proxmox VE | Virtualization host for target systems, Windows/ Linux servers, monitoring, and isolated lab networks |
| Raspberry Pi 4 | Always-on DNS services with Pi-hole and Unbound |
| Home router / firewall and optional managed switch | Physical network boundary and VLAN enforcement |

### Connection design

- Connect the ASUS laptop to the dedicated lab network when conducting exercises against lab targets.
- Prefer a wired Ethernet connection for repeatable packet captures and predictable lab connectivity; Wi-Fi is useful for ordinary administration but should not bypass the intended segmentation.
- If the ASUS laptop has both Wi-Fi and Ethernet active, verify routing and firewall behavior so the laptop does not unintentionally bridge the home network and isolated range.
- Keep Proxmox management access limited to the trusted management network.
- Do not connect the laptop or lab targets to military, employer, school, or other third-party networks for testing.
- Use snapshots and disposable target VMs for exercises; store sanitized notes and evidence in GitHub.

### Practical workflow

1. Administer Proxmox from the trusted management network.
2. Start only the target VMs needed for the current exercise.
3. Connect the ASUS Kali laptop to the lab segment authorized for that exercise.
4. Capture and analyze traffic, run approved tests against your own lab targets, and preserve sanitized evidence.
5. Shut down targets and return the lab to its known baseline when finished.

### Kali workstation baseline

- Keep Kali and its packages updated.
- Use a standard, non-root account for everyday work; elevate privileges only when required.
- Use SSH keys for administration and protect private keys with a passphrase.
- Enable host firewall rules appropriate to the laptop's role.
- Avoid storing credentials, cloud keys, VPN secrets, or other sensitive material in Git repositories.
- Keep a separate encrypted backup of important notes and configuration.
- Record the laptop's hardware model, RAM, storage, wireless chipset, and Ethernet adapter in your private inventory before deciding whether upgrades are needed.

The ASUS laptop complements the Proxmox host; it does not need to run the same Kali VM again. Keeping Kali on the physical laptop gives you a dedicated operator workstation and leaves the mini PC's limited memory available for servers, monitoring, and targets.


## Additional personal computers: Windows laptop and Mac

Treat the Windows laptop and Mac as trusted productivity and administration endpoints—not as cyber-range targets by default. They complement the ASUS Kali workstation and Proxmox host.

### Recommended roles

| Device | Primary role | Recommended use |
|---|---|---|
| ASUS laptop — Kali Linux | Dedicated operator workstation | Authorized testing, packet analysis, security tooling, lab SSH |
| Windows laptop | Main productivity and Windows administration workstation | WSL2, PowerShell, VS Code, Git, documentation, Windows Server/client administration tools, RDP to lab systems |
| Mac | Secondary development and portability workstation | macOS development, Python, Git, documentation, reviewing dashboards, SSH administration |
| GMKtec — Proxmox VE | Virtualization and lab infrastructure | Linux and Windows VMs, enterprise simulation, monitoring, isolated targets |
| Raspberry Pi 4 | Always-on network services | Pi-hole, Unbound, DNS monitoring |

### Windows laptop workflow

- Use Windows as the everyday workstation for project development, PowerShell, Git, VS Code, documentation, and administration.
- WSL2 with a Linux distribution can provide a convenient Linux development environment; keep it separate from the intentionally vulnerable cyber-range networks.
- Use Remote Desktop or SSH to access lab VMs from the management network, with access restricted by firewall policy.
- Use Windows tools such as Event Viewer and PowerShell to learn endpoint administration and logging.
- If you use the laptop as a Windows endpoint in the Active Directory project, create a dedicated lab VM or a separate test machine/account rather than joining your everyday personal Windows installation to the lab domain.

### Mac workflow

- Use the Mac as a flexible secondary development and administration endpoint.
- Use native Terminal, SSH, Git, Python, and your preferred editor for code, documentation, and infrastructure notes.
- Access Proxmox and monitoring dashboards through a browser on the trusted management network.
- Keep secrets in an appropriate local secret store; never commit credentials, API keys, VPN profiles, or private SSH keys to GitHub.
- You do not need to install Kali on the Mac if the ASUS already serves as your dedicated Kali workstation.

### Device trust and network access

- Create a trusted management path for your Windows laptop and Mac, and keep the isolated cyber-range segment separate.
- Only connect the ASUS Kali laptop to the range segment when needed for an authorized exercise.
- Do not enable Internet Connection Sharing, network bridging, or dual-homed routing between the home/management network and isolated targets unless you have explicitly designed and validated the security boundary.
- Use unique accounts, MFA where available, full-disk encryption, screen locks, updates, and encrypted backups on personal endpoints.
- Keep lab credentials separate from personal accounts and never reuse passwords across systems.
- Do not use any personal computer or lab environment to test against military, employer, school, or other third-party systems.

The result is a practical multi-device workflow: Windows for daily engineering and administration, macOS for flexible development, Kali on ASUS for authorized operator tasks, Proxmox for the virtual environment, and the Raspberry Pi for always-on DNS.
