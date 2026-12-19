
# Nationwide Computer-Based Testing (CBT) Network 🌐

A Computer Networks semester project at **Namal University Mianwali**, Department of Computer Science.

This project focuses on designing, implementing, and testing a secure and reliable nationwide Computer-Based Testing (CBT) network using Cisco Packet Tracer.

The proposed network connects a central Head Office with three city-based examination centers through redundant WAN connections. It provides centralized examination services, secure candidate access, dynamic routing, network segmentation, and fault-tolerant connectivity.

---

## 🎯 Project Objectives

- Design a nationwide network connecting one Head Office and three city centers.
- Develop an efficient VLSM-based IP addressing scheme.
- Implement VLANs for network segmentation.
- Configure DHCP and inter-VLAN routing.
- Establish dynamic routing using OSPF.
- Implement redundant WAN links with automatic failover.
- Configure NAT/PAT for controlled internet access.
- Deploy centralized DNS, HTTP, FTP, and Email services.
- Implement ACLs to restrict unauthorized network access.
- Secure network devices using SSH, encrypted passwords, and port security.
- Test network connectivity, security policies, and WAN redundancy.

## 🏗️ Network Architecture

The proposed network consists of:

### 1. Head Office

The central Head Office hosts the network's centralized services and provides connectivity between all examination centers.

Planned services:

- DNS Server
- HTTP Examination Portal
- FTP Result Upload Server
- Email Server
- Centralized network management

### 2. City Examination Centers

Three examination centers are connected to the Head Office through primary and backup WAN links.

Each city center includes:

- Two examination halls.
- Up to 300 candidates per hall.
- Invigilators and administrative staff.
- Local servers and network infrastructure.

### 3. Network Segmentation

Separate VLANs will be configured for:

- Hall A
- Hall B
- Invigilators
- Staff
- Servers

Candidate networks will have restricted access, allowing communication only with authorized examination services and DNS.

## 🛠️ Technologies & Networking Concepts

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| VLANs | Network segmentation |
| VLSM | Efficient IP addressing |
| DHCP | Automatic IP assignment |
| OSPF | Dynamic routing |
| Static & Floating Routes | WAN redundancy |
| NAT/PAT | Network address translation |
| ACLs | Traffic filtering and access control |
| SSH | Secure device management |
| Port Security | Unauthorized device prevention |
| DNS | Domain name resolution |
| HTTP | Examination portal |
| FTP | Result file transfer |
| Email | Email communication |

## 🔒 Network Security

Security is a major requirement of this project.

The proposed security measures include:

- Candidate network isolation for all.
- ACL-based traffic filtering.
- Restricted access to examination servers.
- Protection of the centralized question bank.
- SSH-only network device management.
- Encrypted device passwords.
- Console access protection.
- Login banners.
- Switch port security to prevent unauthorized devices.

## 🔄 WAN Redundancy & Failover

Network availability is critical during examination sessions.

Each city center will have two WAN paths:

- Primary WAN connection.
- Backup WAN connection.

Routing mechanisms will be configured to provide automatic failover when the primary connection becomes unavailable.

Failover behavior will be tested through simulated WAN link failures in Cisco Packet Tracer.

## 📊 Network Requirements

| Component | Requirement |
|---|---:|
| Head Office | 1 |
| City Centers | 3 |
| Examination Halls per City | 2 |
| Candidates per City | 600 |
| Staff per City | 40 |
| Servers per City | 20 |
| Growth Allowance | 30% |
| WAN Connections per City | 2 |

## 📁 Project Structure

```text
nationwide-cbt-network/
│
├── README.md
├── .gitignore
│
├── packet-tracer/
│   └── network-topology.pkt
│
├── documentation/
│   ├── requirements.md
│   ├── network-design.md
│   ├── vlsm-addressing.md
│   ├── acl-test-matrix.md
│   └── failover-test-log.md
│
├── configurations/
│   ├── routers/
│   ├── switches/
│   └── servers/
│
├── diagrams/
│   └── network-topology.png
│
└── reports/
    └── final-report.pdf
```

*The directory structure represents the planned organization of project deliverables.*

## 🧪 Testing & Verification

The network will be evaluated through the following tests:

- Connectivity between Head Office and all city centers.
- VLAN isolation and inter-VLAN routing.
- DHCP address allocation.
- OSPF neighbor establishment and route propagation.
- Primary WAN failure and backup link activation.
- NAT/PAT functionality.
- Candidate access to the examination portal.
- Candidate access restrictions to unauthorized internal systems.
- ACL verification and question bank protection.
- SSH-based network device management.
- Port security and unauthorized device blocking.

## 📦 Project Deliverables

1. Cisco Packet Tracer network topology.
2. Network requirements document.
3. VLSM IP addressing table.
4. Router and switch configurations.
5. ACL testing matrix.
6. WAN failover testing log.
7. Final project report.
8. Live network demonstration.

## 👥 Team Members

**Department of Computer Science**  
**Namal University Mianwali**

| Name | Registration No. | Role |
|---|---|---|
|  Bilal Ahmed Khan | NUM-BSCS-2024-21 | Team Lead |
| Muhammad Wasif | NUM-BSCS-2024-59 | Member |
| Muhammad Jamal | NUM-BSCS-2024-51 | Member |
| Muhammad Naveed | NUM-BSCS-2024-54 | Member |

## 🧑‍💻 Team Responsibilities

| Member | Primary Responsibilities |
|---|---|
|  Bilal Ahmed Khan | Head Office servers, ACL design, SSH and device security |
| Muhammad Wasif | WAN design, OSPF, default and floating static routes, NAT/PAT, failover testing |
| Muhammad Jamal | VLANs, trunking, DHCP, inter-VLAN routing, port security |
| Muhammad Naveed | Project coordination, VLSM addressing, requirements documentation, final report integration |

All team members will participate in integration, testing, and the final demonstration.

## 📅 Project Timeline

| Week | Activities |
|---|---|
| Week 1 | Requirements analysis, VLSM, IP addressing, topology design |
| Week 2 | VLANs, trunking, DHCP, inter-VLAN routing |
| Week 3 | WAN connectivity, OSPF, NAT/PAT, centralized servers |
| Week 4 | ACLs, SSH, port security, failover configuration |
| Week 5 | Testing, troubleshooting, documentation, final demonstration |

## 🚀 Getting Started

### Requirements

- Cisco Packet Tracer
- A computer capable of running Cisco Packet Tracer
- Basic knowledge of computer networking

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/nationwide-cbt-network.git
```

Navigate to the project directory:

```bash
cd nationwide-cbt-network
```

Open the Cisco Packet Tracer project file:

```text
packet-tracer/network-topology.pkt
```

## 📌 Project Status

**Status:** In Development

This project is being developed as a five-week semester project for the Computer Networks course. Network configurations, implementation details, testing results, and documentation will be added as development progresses.

## 👨‍🏫 Project Information

- **University:** Namal University Mianwali
- **Department:** Computer Science
- **Course:** Computer Networks
- **Project:** Nationwide Computer-Based Testing Network
- **Submitted To:** Muhammad Shahzad Arif
- **Proposal Date:** November 23, 2026

## 📄 License

License and distribution terms will be determined by the project team.

---

**Developed as a Computer Networks Semester Project at Namal University Mianwali.**
