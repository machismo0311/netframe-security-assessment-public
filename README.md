# NetFRAME Home Lab, Security Assessment (redacted public edition)

A defensive, non-destructive security assessment of my own home lab (**NetFRAME**), performed
under my own authorization. This public edition has all internal IP addresses, hostnames, MAC
addresses, topology specifics, and secrets **generalized or removed**; hosts appear as generic
roles (`NODE-A`, `STORAGE-HOST`, `WORKSTATION`). It is shared as a demonstration of
security-assessment methodology and reporting, not as an operational document.

## What this demonstrates

- **Scope and rules of engagement** written before any testing (read-only by default, a 95%
  safety bar, non-destructive, one change at a time, explicit approval for anything windowed).
- **Evidence-driven findings** ranked by severity with a confidence rating, each mapped to the
  finding it closes and given a concrete remediation, complexity, and priority.
- **Attack-chain analysis**: the assessment is framed around how individual medium findings
  *combine* into a realistic path from foothold to impact, not just a flat vulnerability list.
- **Honest coverage gaps**: the report states what was *not* tested (for example, detection
  efficacy was reasoned from configuration rather than proven by triggering alerts).
- **Confirmed positive controls**: what is already done right (default-deny inter-VLAN
  segmentation, out-of-band BMC isolation, key-only SSH, a fleet SIEM). Known limitation: two Internet-reachable services (a single inbound forward, WAN 443 to NPM, publishing the VPN control plane, and one key-gated SSH tunnel to the research node; identity gate planned).
- **A prioritized remediation roadmap** (break-the-chain items first, then blast-radius
  reduction, then hardening).

## The environment (generalized)

A 7-node Proxmox VE cluster with segmented VLANs behind a single firewall, a Kubernetes cluster,
shared ZFS storage with off-box backups, out-of-band management on a dedicated VLAN, and a
Prometheus/Grafana/Loki plus SIEM observability stack. Enough context is preserved to make the
findings legible; enough is removed that nothing here aids an attacker.

## The report

This page **is** the report. It covers engagement and authorization, scope and methodology,
the findings register with lifecycle status, analysis approach, positive controls confirmed,
coverage gaps, and a tiered remediation roadmap.

> **On the PDF edition.** A compiled PDF was previously published here. It has been withdrawn
> while the HIGH-severity items are being remediated, because it contained step-by-step chain
> walkthroughs that this page now deliberately summarises instead. Withdrawing it was preferred
> over shipping a PDF that contradicts the current page. A regenerated edition will be reissued
> from the private master, through the same compile-time redaction gate, once remediation is
> complete. Nothing in the findings register was removed.

---

## Assessment at a glance

| Field | Value |
|---|---|
| Engagement | Authorized internal security assessment of an owner-operated home laboratory |
| Authorization | Full written authorization by the environment owner; strictly defensive; non-destructive |
| Scope | Owner-controlled hosts, network, virtualization, Kubernetes, storage, services, repositories |
| Method | Passive and authenticated inspection, low-intensity enumeration, read-only auditors; no exploitation |
| Classification | Public: identifiers generalized, all secrets and addresses redacted |
| Date | 2026-07-13 |

**Headline.** Two Internet-reachable services as of 2026-12-05: a single inbound forward (WAN 443 to NPM) that publishes the VPN control plane, and one outbound Cloudflare Tunnel that carries SSH to the QuarkyLab research node, gated by SSH keys only. An identity gate (Cloudflare Access) in front of the SSH endpoint is planned and tracked as LKN-007. No other Internet-exposed services were identified in the records. As of 2026-12-05, no critical, Internet-exploitable exposure was identified; the OPNsense edge drops unsolicited IPv4 packets carrying IP options (CVE-2026-98432 path), and internal hosts remain on a vulnerable kernel pending the LKN-010 rollout.
The risk is internal: four HIGH-severity findings that chain together. Each finding
carries a lifecycle status below, so a reader can see what has since been remediated, what is
scheduled, and what remains open.

## Findings register

| ID | Sev | Conf | Status | Finding |
|---|---|---|---|---|
| F-001 | HIGH | Confirmed | Planned Remediation | Untrusted IoT/printer/mobile devices share Layer 2 with the management VLAN |
| F-003 | HIGH | Confirmed | Open | Admin workstation exposes cleartext FTP, end-of-life SMB, and NFS on that segment |
| F-006 | HIGH | Confirmed | Planned Remediation | Unencrypted SSH keys granting cluster-wide root and commit signing |
| K8S-01 | HIGH | Confirmed | Planned Remediation | Private container registry is anonymous (no authentication) |
| VIRT-01 | MED | Confirmed | Planned Remediation | Hypervisor datacenter/node firewall fully disabled |
| VIRT-02 | MED | Confirmed | Mitigated | Hypervisor management API bound to all interfaces |
| VIRT-03 | MED | Confirmed | Planned Remediation | Sole cluster admin is a shared superuser with no 2FA |
| NET-01 | MED | Probable | Fixed | OOB/BMC VLAN may initiate into management and server VLANs (asymmetric isolation) |
| NET-06 | MED | Confirmed | Planned Remediation | Config-backup credential can export all firewall secrets, including wildcard TLS key |
| HOST-01 | MED | Confirmed | Mitigated | Password-based root SSH enabled on four hosts |
| F-007 | MED | Confirmed | Planned Remediation | NFS exports use `no_root_squash` with UID-based auth |
| K8S-02 | MED | Confirmed | Planned Remediation | No Kubernetes network policies (flat pod network) |
| K8S-03 | MED | Confirmed | Open | No Pod Security Admission on workload namespaces |
| K8S-04 | MED | Low | Open | Kubernetes secrets likely not encrypted at rest |
| AI-01 | MED | Confirmed | Mitigated | LLM inference/router endpoint unauthenticated on the LAN |
| F-004 | MED | Suspected | Open | Unidentified host exposing X11 and FTPS |
| HOST-02 | LOW | Confirmed | Mitigated | No brute-force/lockout protection (fail2ban inactive) anywhere |
| HOST-03 | LOW | Confirmed | Open | Pending security updates across hosts |
| HOST-04 | LOW | Probable | Mitigated | `NOPASSWD` sudo entries to review |
| VIRT-04..06 | LOW | Confirmed | Open | No fail2ban; container nesting features; corosync authkey world-readable |
| NET-04 | LOW | Confirmed | Accepted Risk | Egress allowlist deliberately left non-enforcing pending a full observation cycle |
| NET-02/05 | LOW | Confirmed | Open | Management GUI on all interfaces; appliances on the management VLAN |
| K8S-05/06 | LOW | Confirmed | Open | A dashboard over plaintext HTTP; default SA token automount |
| F-008 | LOW | Confirmed | Planned Remediation | Storage encryption at rest disabled |
| NET-03 | INFO | Confirmed | Open | Default SNMP community present in config (daemon not running) |
| VIRT-07/08, AI-02 | INFO | Confirmed | Open | Non-expiring read-only token; leftover install media; a dashboard anon view |

**Status legend.** `Fixed` verified remediated and re-checked · `Mitigated` materially reduced,
residual work remains · `Planned Remediation` scheduled with an owner and a defined change ·
`Accepted Risk` deliberately retained with a recorded rationale · `Open` no remediation started ·
`Historical` no longer applicable to the current architecture.

Status is tracked in a private remediation register and reflected here **as of 2026-08-03**. The
assessment itself was performed 2026-07-13. Findings are never closed on prose: `Fixed` means the
change was applied *and* independently re-verified on the affected systems. Where confidence was
`Suspected` or `Probable`, that is stated rather than rounded up.

### Analysis approach

Findings were analysed in combination rather than in isolation, because a set of individually
moderate misconfigurations can compose into a single high-consequence path. Four such chains were
identified and used to drive remediation sequencing.

The dominant pattern was **Layer-2 placement undermining an otherwise-correct Layer-3
segmentation design**: the routed policy was sound, but device placement let untrusted equipment
share a broadcast domain with infrastructure, so the firewall never saw the traffic it would have
filtered. Two further patterns recurred: **credential blast radius**, where a single unencrypted
key authenticated far more than it needed to, and **implicit trust between components**, where one
system accepted artifacts from another without authenticating them.

Remediation was therefore ordered by **which fix breaks the most chains**, not by raw severity
ranking. That is why the roadmap below leads with segmentation and credential scope rather than
with the highest individual CVSS-style score.

Specific exploitation paths, affected hosts, and step-by-step chain walkthroughs are documented in
the private edition and are deliberately omitted here while remediation is in progress. This
public edition is intended to demonstrate assessment methodology and engineering judgement, not to
provide a targeting guide for a live estate.

## Positive controls confirmed

- As of 2026-12-05, no critical, Internet-exploitable exposure was identified; the OPNsense edge drops unsolicited IPv4 packets carrying IP options (CVE-2026-98432 path), and internal hosts remain on a vulnerable kernel pending the LKN-010 rollout.
- Enforced inter-VLAN Layer-3 segmentation
- Authenticated and encrypted cluster heartbeat
- All containers unprivileged with no host-path mounts
- Clean Kubernetes role bindings and least-privilege hypervisor API token
- Grade-A TLS on all inspected services
- Good secret-file permissions and no hardcoded secrets in scripts or shell history
- A working SIEM and a mature alerting pipeline (including backup and quorum dead-man switches)

## Known limitations

- Two Internet-reachable services: a single inbound forward (WAN 443 to NPM) publishing the VPN control plane, and one key-gated SSH tunnel to the research node (identity gate planned, LKN-007)

## What was NOT tested

Stating coverage gaps honestly is part of the exercise.

| Area | Why not covered |
|---|---|
| Core switch | Switch CLI authentication could not be reliably automated and the owner was remote. Layer-2 protections (DHCP snooping, dynamic ARP inspection, BPDU/root guard, storm control, 802.1X) and firmware status remain outstanding. |
| Kubernetes node-level CIS benchmark | Control-plane nodes were not directly reachable by shell, so node-file checks (kube-bench, secrets-encryption confirmation, kubelet/etcd flags) were not performed. |
| Firmware and wireless testing | Out of authorized scope. |
| Detection efficacy | Monitoring components are present and healthy, but attack traffic was deliberately not generated, so rule efficacy against the specific chains was not exercised. |
| CDN access-policy detail, per-application security headers | Require external-platform access not available in this pass. |

## Prioritized remediation roadmap

1. **Now (breaks the primary chain):** move IoT/printer/mobile devices off the management VLAN
   (F-001); add passphrases to the SSH keys (F-006); disable cleartext FTP and legacy SMB on the
   workstation (F-003); add authentication to the container registry (K8S-01).
2. **Near term (shrink internal blast radius):** enable the hypervisor firewall with a default-deny
   input policy and bind the management API to the management interface (VIRT-01/02); disable
   password-based root SSH and deploy brute-force protection (HOST-01/02); add a dedicated admin
   account with 2FA (VIRT-03); constrain the OOB-to-management path (NET-01).
3. **Hardening:** Kubernetes default-deny network policy and Pod Security Admission (K8S-02/03);
   confirm and enable Kubernetes secrets encryption (K8S-04); authenticate the LLM endpoint
   (AI-01); tighten NFS squashing (F-007); apply pending updates and review sudo scope
   (HOST-03/04).
4. **Follow-up:** complete the switch assessment when access is available; enforce the egress
   allowlist; rotate the config-backup credential and treat it as Tier-0 (NET-06); consider
   storage-at-rest encryption.

## Rules of engagement and methodology

Performed under explicit written authorization from the environment owner, against only
owner-controlled assets, strictly defensive and non-destructive:

- No exploitation, credential attacks, configuration changes, service restarts, or availability
  testing.
- Where a weakness would normally require exploitation to confirm, it was validated analytically
  from configuration and version evidence instead.
- Third-party platforms (the code-hosting provider, the CDN, the mobile carrier, and the external
  AI API) were treated as out of scope, except for review of the owner's own configuration.
- Evidence was recorded with commands and redacted output; secret values were never displayed.
  Raw evidence is retained by the assessor with restrictive permissions and is not committed to
  any repository.

Coverage spanned the network and segmentation, the firewall edge, host and OS hardening, the
virtualization and cluster identity layer, the Kubernetes/container platform, storage and backup,
identity and secrets, TLS, the application and AI layers, and monitoring. Tooling included nmap
(connect scans, service and cipher enumeration), gitleaks, trivy and kube-bench, authenticated
configuration inspection via SSH and the hypervisor/Kubernetes APIs, and read-only firewall
configuration review. Severity uses a qualitative scale informed by likelihood and
technical/operational impact; confidence is stated per finding.

## Companion work (also public)

The same environment is documented across a small portfolio:

- [Home-Lab](https://github.com/machismo0311/Home-Lab), the infrastructure itself, with topology
  references, runbooks, ADRs, and RCAs.
- [netframe-reliability-assessment-public](https://github.com/machismo0311/netframe-reliability-assessment-public),
  an SRE reliability assessment with a 12-mode FMEA, MTTR/MTBF reasoning, and DR planning.
- [netframe-ops-docs-public](https://github.com/machismo0311/netframe-ops-docs-public), a
  bare-metal build guide and disaster recovery plan.
- [netframe-monitor](https://github.com/machismo0311/netframe-monitor), a read-only cluster health
  monitor.

The full unredacted security edition and a red-team attack-path assessment are kept in private
repositories.

## Note

This is my own infrastructure, assessed under my own authorization, and published in redacted form
deliberately. Demonstrating what to *withhold* is part of the exercise.
