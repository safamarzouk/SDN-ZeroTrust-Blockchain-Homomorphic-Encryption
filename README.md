# SDN Zero Trust Security with Blockchain & Homomorphic Encryption

### Secure Architecture for Medical Networks

**Developed by Safa Marzouk & Salma Maraoui**

## Overview

This project presents the design and implementation of a multi-layered **Zero Trust security architecture for Software-Defined Networking (SDN)**, targeting secure communication between healthcare institutions such as hospitals, clinics, and medical laboratories.

The solution integrates dynamic network access control, a simulated blockchain for authorization and traceability, homomorphic encryption for sensitive numerical metadata, and centralized cryptographic key management.

The architecture was implemented and evaluated in a virtualized simulation environment.

## Key Features

- **Zero Trust SDN:** Dynamic authorization of network flows through ALLOW/DENY decisions.
- **Blockchain-based access control:** Simulated blockchain server for permission verification and transaction traceability.
- **Homomorphic encryption:** CKKS encryption implemented with TenSEAL to protect numerical packet metadata.
- **Secure key management:** HashiCorp Vault for managing cryptographic keys assigned to network nodes.
- **Real-time monitoring:** HTML5/JavaScript dashboard displaying authorization decisions, blockchain records and network statistics.
- **Network simulation:** NS-3 with OpenFlow to simulate communications between healthcare institutions.

## System Architecture

The security workflow follows these steps:

1. A healthcare institution initiates a network communication.
2. The SDN Zero Trust controller intercepts the network flow.
3. The controller checks the applicable authorization policy through the simulated blockchain service.
4. Unauthorized traffic is blocked with a **DENY** decision.
5. For authorized flows, the system retrieves the required cryptographic key through HashiCorp Vault.
6. The TenSEAL module applies CKKS encryption to selected numerical packet metadata.
7. The system records authorization decisions and displays activity through the monitoring dashboard.

## Technologies

| Technology | Purpose |
|---|---|
| NS-3 / OpenFlow | SDN network simulation |
| C++ | Zero Trust SDN controller |
| Python | Simulated blockchain service |
| SHA-256 | Cryptographic hashing and block chaining |
| TenSEAL / CKKS | Homomorphic encryption |
| HashiCorp Vault | Cryptographic key management |
| REST API | Communication with monitoring components |
| HTML5 / JavaScript | Real-time dashboard |
| VirtualBox | Virtualized experimentation environment |

## Validation and Results

The solution was tested using simulated communications between hospitals, clinics and laboratories.

The reported experiments demonstrated:

- Successful authorization of permitted communication flows.
- Blocking of unauthorized flows through **DENY** decisions.
- Cryptographic key retrieval for authorized flows.
- CKKS encryption of selected packet metadata.
- Recording of network decisions and blockchain transactions.
- Monitoring of access decisions and traffic statistics through the dashboard.

The experiments recorded **322 packet-level trace entries** and **six blockchain authorization decisions** for the tested flows.

These results demonstrate the operation of the prototype in its simulated environment; they do not constitute a production deployment or an assessment against real-world attacks.

## Scope and Limitations

The project uses a **simulated blockchain**, not a deployed Hyperledger Fabric or Ethereum network.

HashiCorp Vault was used in a local development configuration, and CKKS encryption was applied to selected numerical metadata rather than complete medical records.

Future improvements include integration with a distributed blockchain, extended encrypted-data processing, real-network performance evaluation and adaptive access control.

## Project Documentation

The complete implementation approach, architecture diagrams, configuration details, experiments and screenshots are available in the project report.

## Developers

This project was jointly designed and implemented by:

- **Safa Marzouk**
- **Salma Maraoui**

**Focus areas:** Network Security · SDN · Zero Trust · Blockchain · Homomorphic Encryption · Healthcare Cybersecurity
