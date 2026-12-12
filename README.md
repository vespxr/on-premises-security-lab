# On-Premises Security Lab

A self-hosted security monitoring environment built to explore Active Directory, endpoint telemetry, SIEM integration, and network threat detection.

**Status:** Decommissioned

## Environment & Technology

| Technology | Purpose |
|---|---|
| Windows Server | Active Directory, DNS, DHCP |
| Windows 11 | Domain-joined endpoint |
| Ubuntu | Linux endpoint |
| Wazuh | SIEM and log management |
| Security Onion | Network monitoring and intrusion detection |
| Kali Linux | Controlled security testing |
| VirtualBox | Virtualisation and lab infrastructure |
| Sysmon | Windows endpoint telemetry |

## Implementation

- Built an isolated multi-VM network using VirtualBox.
- Deployed Active Directory, DNS, and DHCP.
- Configured and joined Windows endpoints to the domain.
- Integrated Sysmon for endpoint event collection.
- Forwarded endpoint telemetry to Wazuh.
- Configured Security Onion for network monitoring.
- Generated controlled security events and investigated resulting alerts.

## Technical Challenges

- Resolved DNS issues affecting Active Directory authentication.
- Investigated Kerberos authentication failures caused by VM clock drift.
- Managed Elasticsearch memory consumption and virtual machine resource constraints.
- Troubleshot virtualisation compatibility during migration to Apple Silicon.

The environment was eventually decommissioned due to hardware limitations and the resource requirements of running multiple monitoring systems simultaneously.

## Security Investigation

Used Kali Linux for controlled internal security testing, exploring:

- Network enumeration
- Credential security
- Privilege escalation concepts
- Lateral movement
- Persistence mechanisms

Investigated generated activity through endpoint telemetry and network monitoring alerts.

## Outcome

Successfully built and integrated an on-premises security monitoring environment combining Windows and Linux infrastructure, Active Directory, endpoint telemetry, SIEM, and network detection.

**Key experience gained:** Infrastructure deployment, Windows domain administration, log integration, security monitoring, incident investigation, and troubleshooting.

## Evidence

![Ubuntu Linux Environment](img/Ubuntu.PNG)

![VirtualBox Environment](img/vbox.jpg)

![SIEM Tool Wazuh](img/wazuh.jpg)

**Endpoint Telemetry:** Sysmon  
**Network Monitoring:** Security Onion  
**Project Status:** Decommissioned
