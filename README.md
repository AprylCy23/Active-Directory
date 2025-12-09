# Active Directory Security Lab

A hands-on cybersecurity lab environment designed for practicing Active Directory attack simulation, detection, and security monitoring using Splunk SIEM.

## 🎯 Project Overview

This project demonstrates a complete enterprise security monitoring setup with Active Directory infrastructure, SIEM integration, and attack simulation capabilities. The lab enables realistic blue team detection exercises and threat hunting scenarios in a controlled environment.

## 🏗️ Lab Architecture

### Network Configuration
- **Domain**: MyDFIRSOC
- **Network**: 192.168.10.0/24
- **Domain Controller**: 192.168.10.7
- **Splunk Server**: 192.168.10.10
- **Target Machine**: 192.168.10.100 (DHCP)
- **Attack Machine**: 192.168.10.250

### Virtual Machines

| Machine | Role | IP Address | Key Components |
|---------|------|------------|----------------|
| **Windows Server 2022** | Active Directory Domain Controller | 192.168.10.7 | AD DS, Splunk Universal Forwarder, Sysmon |
| **Ubuntu Server** | SIEM Platform | 192.168.10.10 | Splunk Enterprise |
| **Windows 10** | Target Endpoint | 192.168.10.100 | Splunk Universal Forwarder, Sysmon, Atomic Red Team |
| **Kali Linux** | Attack Simulation | 192.168.10.250 | Crowbar, Hydra, penetration testing tools |

## 🔧 Technologies & Tools

### Security Monitoring
- **Splunk Enterprise** - SIEM platform for log aggregation and analysis
- **Splunk Universal Forwarder** - Log forwarding agent
- **Sysmon** - System Monitor for detailed Windows event logging

### Attack Simulation
- **Atomic Red Team** - Framework for testing detection capabilities with known TTPs
- **Crowbar** - RDP brute-force tool
- **Hydra** - Network authentication cracker

### Infrastructure
- **Active Directory** - Domain controller and centralized identity management
- **VirtualBox** - Virtualization platform

## 📋 Key Features & Learning Objectives

### Infrastructure Setup
- ✅ Built isolated virtual network environment using VirtualBox
- ✅ Configured and promoted Windows Server 2022 to domain controller
- ✅ Created domain users and joined Windows 10 endpoint to domain
- ✅ Established group policies for domain management

### Security Monitoring
- ✅ Deployed Splunk Enterprise as centralized SIEM
- ✅ Installed Splunk Universal Forwarder on domain-joined machines
- ✅ Configured Sysmon for enhanced Windows telemetry collection
- ✅ Integrated AD logs and Sysmon events into Splunk for correlation

### Attack Simulation & Detection
- ✅ Simulated brute-force attacks against RDP using Crowbar and Hydra
- ✅ Deployed Atomic Red Team to generate known attack behaviors (MITRE ATT&CK)
- ✅ Created Splunk queries to detect authentication failures and lateral movement
- ✅ Analyzed telemetry for indicators of compromise (IoCs)

### Operational Skills
- ✅ Troubleshot telemetry ingestion and log source validation
- ✅ Practiced log analysis and security event correlation
- ✅ Developed custom detection rules and alerts in Splunk
- ✅ Gained hands-on experience with Windows event logs and Sysmon data

## 🚀 Setup Guide

### Prerequisites
- VirtualBox (or similar hypervisor)
- Windows Server 2022 ISO
- Windows 10 ISO
- Ubuntu Server ISO
- Kali Linux ISO
- Splunk Enterprise installer
- Splunk Universal Forwarder installer
- Sysmon from Sysinternals

### Network Configuration
1. Create Host-Only network adapter in VirtualBox (192.168.10.0/24)
2. Configure static IPs on server machines
3. Set DNS to point to Domain Controller (192.168.10.7)

### Active Directory Setup
1. Install Windows Server 2022
2. Promote to Domain Controller (domain: MyDFIRSOC)
3. Create organizational units and domain user accounts
4. Configure DNS and DHCP services

### Splunk Deployment
1. Install Splunk Enterprise on Ubuntu server
2. Install Splunk Universal Forwarder on Windows machines
3. Configure forwarders to send data to indexer (192.168.10.10:9997)
4. Create inputs.conf for Windows Event Logs and Sysmon

### Sysmon Configuration
1. Download Sysmon and SwiftOnSecurity config
2. Install on Windows Server and Windows 10
3. Verify events in Splunk (sourcetype: XmlWinEventLog:Microsoft-Windows-Sysmon/Operational)

### Attack Tools Setup
1. Configure Kali Linux with network connectivity
2. Install Crowbar: `apt-get install crowbar`
3. Install Hydra: `apt-get install hydra`
4. Deploy Atomic Red Team on Windows 10 target

## 🔍 Attack Scenarios & Detection

### Brute Force Attack Detection
**Attack**: RDP brute-force from Kali (192.168.10.250) to Windows 10 (192.168.10.100)

**Tools**: Crowbar, Hydra

**Detection Query**:
```spl
index=main EventCode=4625 
| stats count by src_ip, user 
| where count > 5
```

### Atomic Red Team Testing
**Purpose**: Validate detection capabilities against MITRE ATT&CK techniques

**Example Test**: T1003 (Credential Dumping)

**Detection**: Monitor Sysmon Event ID 10 (Process Access) for LSASS access

## 📊 Use Cases

- **SOC Training** - Practice triage, investigation, and incident response
- **Threat Hunting** - Proactive search for compromise indicators
- **Detection Engineering** - Develop and test custom detection rules
- **Attack Simulation** - Generate realistic adversary behaviors
- **Log Analysis** - Master Windows event log interpretation

## 🎓 Skills Developed

- Active Directory administration and security
- SIEM deployment and configuration
- Log source integration and data normalization
- Security event correlation and analysis
- Attack simulation and adversary emulation
- Incident detection and response procedures
- Windows security monitoring and forensics

## 📈 Future Enhancements

- [ ] Implement additional attack techniques (Pass-the-Hash, Golden Ticket)
- [ ] Create custom Splunk dashboards for SOC monitoring
- [ ] Add automated alerting for critical security events
- [ ] Integrate threat intelligence feeds
- [ ] Deploy additional endpoints for lateral movement scenarios
- [ ] Implement EDR solution for comparison with Sysmon

## 📝 Notes

- This is a **lab environment** for educational purposes only
- All attack activities are contained within isolated virtual network
- Disable NLA on target RDP for certain brute-force testing scenarios
- Regularly snapshot VMs before destructive testing

## 🔗 References

- [Splunk Documentation](https://docs.splunk.com/)
- [Sysmon Configuration Guide](https://github.com/SwiftOnSecurity/sysmon-config)
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

## 📄 License

This project is for educational and training purposes.

---

**Author**: SOC Analyst in Training  
**Last Updated**: December 2025
