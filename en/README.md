# UDS Technical Book — From Diagnosis to a UDS Protocol Implementation

An open-source technical book that starts from the meta-questions of diagnostics, goes straight through the ISO 14229 specification and the AUTOSAR DCM source code, and ends with building a teaching-grade UDS stack by hand.

<p align="center">
  <a href="../README.md"><img src="../assets/lang-zh.svg" alt="中文" height="30"></a>&nbsp;&nbsp;&nbsp;<a href="README.md"><img src="../assets/lang-en-active.svg" alt="English" height="30"></a>
</p>

> 🌐 Chinese version: [uds-book (中文)](../README.md). Chinese chapters live in [`chapters/`](../chapters/).

## Read Online

[Browse this book online](https://web-l.github.io/lularible-books/uds-book/index.html)

## Live Demo

<img width="1475" height="920" alt="uds_demo" src="https://github.com/user-attachments/assets/5518ae1a-9abf-471c-bf2a-16bdd60f3a26" />

## What This Book Covers

The book has 48 sections in five chapters:

- **Chapter 1 (5 sections):** Starts from the meta-question "can you diagnose?", and works out the nature of diagnostics and where UDS sits in automotive electronics — the four methods of traditional Chinese medicine, the history of OBD-II, and how KWP2000 led to UDS.
- **Chapter 2 (23 sections):** Dismantles the UDS protocol service by service — all 26 SIDs, sessions and security, DTCs and DIDs, upload/download, and file transfer. Each section covers one service, with byte-level examples and NRC analysis.
- **Chapter 3 (4 sections):** The transport layer — the flow-control state machine of ISO 15765-2 multi-frame transfer over CAN, DoIP encapsulation and routing activation, and a CAN-vs-DoIP performance comparison.
- **Chapter 4 (10 sections):** Walks through the Arctic Core AUTOSAR DCM source code — the DSL session layer, the DSD dispatcher, the DSP execution layer, the CanTp transport layer, and the Lcfg configuration system; roughly 13,000 lines of C.
- **Chapter 5 (6 sections):** Builds a teaching-grade UDS stack from scratch (uds-lite, about 1,200 lines of C) — message encoding/decoding, the ECU server, the diagnostic client, an interactive shell, and a full test loop.

**You do not need the ISO 14229 text at your side. Every section implements one SID once, and you have "implemented" it.**

## Contents

### Chapter 1 — The Nature of Diagnostics (5 sections)

- [1.1 The Four Diagnostic Methods: The Prototype of Human Diagnosis](chapters/1.1-The-Four-Diagnostic-Methods-The-Prototype-of-Human-Diagnosis.md)
- [1.2 From Stethoscope to Warning Light: The First Cry of Automotive Diagnostics](chapters/1.2-From-Stethoscope-to-Warning-Light-The-First-Cry-of-Automotive-Diagnostics.md)
- [1.3 From OBD-I to OBD-II: The First Unification of a Language](chapters/1.3-From-OBD-I-to-OBD-II-The-First-Unification-of-a-Language.md)
- [1.4 KWP2000 and UDS: From Proprietary to Unified](chapters/1.4-KWP2000-and-UDS-From-Proprietary-to-Unified.md)
- [1.5 Thought Experiment: Registering an ECU for a Consultation](chapters/1.5-Thought-Experiment-Registering-an-ECU-for-a-Consultation.md)

### Chapter 2 — The UDS Services, One by One (23 sections)

- [2.1 The UDS Service Map: The 26 SIDs at a Glance](chapters/2.1-The-UDS-Service-Map-The-26-SIDs-at-a-Glance.md)
- [2.2 UDS Message Format: The Grammar Tree of Requests and Responses](chapters/2.2-UDS-Message-Format-The-Grammar-Tree-of-Requests-and-Responses.md)
- [2.3 DiagnosticSessionControl (0x10): Which Department to Register With](chapters/2.3-DiagnosticSessionControl-0x10-Which-Department-to-Register-With.md)
- [2.4 TesterPresent (0x3E): Is the Doctor Still There?](chapters/2.4-TesterPresent-0x3E-Is-the-Doctor-Still-There.md)
- [2.5 ECUReset (0x11): Please Restart the Patient](chapters/2.5-ECUReset-0x11-Please-Restart-the-Patient.md)
- [2.6 SecurityAccess (0x27): Getting Access to the Medical Record](chapters/2.6-SecurityAccess-0x27-Getting-Access-to-the-Medical-Record.md)
- [2.7 ReadDataByIdentifier (0x22): Ordering Lab Tests](chapters/2.7-ReadDataByIdentifier-0x22-Ordering-Lab-Tests.md)
- [2.8 WriteDataByIdentifier (0x2E): Adjusting Parameters](chapters/2.8-WriteDataByIdentifier-0x2E-Adjusting-Parameters.md)
- [2.9 ReadDTCInformation (0x19): Viewing the Symptom List](chapters/2.9-ReadDTCInformation-0x19-Viewing-the-Symptom-List.md)
- [2.10 The DTC Status Byte: Eight States of a Symptom](chapters/2.10-The-DTC-Status-Byte-Eight-States-of-a-Symptom.md)
- [2.11 ClearDiagnosticInformation (0x14): Clearing the Symptoms](chapters/2.11-ClearDiagnosticInformation-0x14-Clearing-the-Symptoms.md)
- [2.12 ControlDTCSetting (0x85): Pausing Symptom Recording](chapters/2.12-ControlDTCSetting-0x85-Pausing-Symptom-Recording.md)
- [2.13 RoutineControl (0x31): Executing Treatment](chapters/2.13-RoutineControl-0x31-Executing-Treatment.md)
- [2.14 InputOutputControlByIdentifier (0x2F): Palpation](chapters/2.14-InputOutputControlByIdentifier-0x2F-Palpation.md)
- [2.15 CommunicationControl (0x28): Muting the Interference](chapters/2.15-CommunicationControl-0x28-Muting-the-Interference.md)
- [2.16 Upload/Download (0x34/35/36/37): The Four-Step Surgery](chapters/2.16-Upload-Download-0x34-35-36-37-The-Four-Step-Surgery.md)
- [2.17 WriteMemoryByAddress (0x3D): Direct Injection](chapters/2.17-WriteMemoryByAddress-0x3D-Direct-Injection.md)
- [2.18 Negative Response Code (NRC): When the ECU Says No](chapters/2.18-Negative-Response-Code-NRC-When-the-ECU-Says-No.md)
- [2.19 ReadDataByPeriodicIdentifier (0x2A): A 24-Hour Holter Monitor](chapters/2.19-ReadDataByPeriodicIdentifier-0x2A-A-24-Hour-Holter-Monitor.md)
- [2.20 DynamicallyDefineDataIdentifier (0x2C): A Custom Lab Panel](chapters/2.20-DynamicallyDefineDataIdentifier-0x2C-A-Custom-Lab-Panel.md)
- [2.21 ResponseOnEvent (0x86): The Nurse Call Button](chapters/2.21-ResponseOnEvent-0x86-The-Nurse-Call-Button.md)
- [2.22 RequestFileTransfer (0x38): Filing the Medical Record](chapters/2.22-RequestFileTransfer-0x38-Filing-the-Medical-Record.md)
- [2.23 Authentication (0x29): Face Recognition](chapters/2.23-Authentication-0x29-Face-Recognition.md)

### Chapter 3 — The Transport Layer (4 sections)

- [3.1 ISO 15765-2: UDS over CAN](chapters/3.1-ISO-15765-2-UDS-over-CAN.md)
- [3.2 Multi-Frame Transfer in Practice: A Complete Conversation over CAN](chapters/3.2-Multi-Frame-Transfer-in-Practice-A-Complete-Conversation-over-CAN.md)
- [3.3 ISO 13400: The DoIP Protocol](chapters/3.3-ISO-13400-The-DoIP-Protocol.md)
- [3.4 The Transport-Layer Duel: CAN and DoIP Coexist](chapters/3.4-The-Transport-Layer-Duel-CAN-and-DoIP-Coexist.md)

### Chapter 4 — The AUTOSAR DCM Source Code (10 sections)

- [4.1 The DCM Panorama: A Transparent Building of the AUTOSAR Diagnostic Stack](chapters/4.1-The-DCM-Panorama-A-Transparent-Building-of-the-AUTOSAR-Diagnostic-Stack.md)
- [4.2 The Top-Level Scheduler: Dcm_MainFunction's Task Orchestration](chapters/4.2-The-Top-Level-Scheduler-Dcm-MainFunction-Task-Orchestration.md)
- [4.3 DSL: Buffer Management and Timing State Machine of the Session Layer](chapters/4.3-DSL-Buffer-Management-and-Timing-State-Machine-of-the-Session-Layer.md)
- [4.4 DSD: SID Dispatch Routing and Authorization](chapters/4.4-DSD-SID-Dispatch-Routing-and-Authorization.md)
- [4.5 DSP: A Panorama of UDS Service Implementation](chapters/4.5-DSP-A-Panorama-of-UDS-Service-Implementation.md)
- [4.6 DSP: Sessions and Security (The Full Implementation of 0x10 and 0x27)](chapters/4.6-DSP-Sessions-and-Security-Full-Implementation-of-0x10-and-0x27.md)
- [4.7 DSP: Data Reading (DID Lookup and Signal Read/Write for 0x22 and 0x2E)](chapters/4.7-DSP-Data-Reading-DID-Lookup-and-Signal-Read-Write-for-0x22-and-0x2E.md)
- [4.8 DSP: DTCs and Upload/Download (0x19 and 0x34-37)](chapters/4.8-DSP-DTCs-and-Upload-Download-0x19-and-0x34-37.md)
- [4.9 CanTp: The Implementation of ISO 15765-2](chapters/4.9-CanTp-The-Implementation-of-ISO-15765-2.md)
- [4.10 The Configuration System: The Static Art of DspDid[] and DsdServiceTable[]](chapters/4.10-The-Configuration-System-The-Static-Art-of-DspDid-and-DsdServiceTable.md)

### Chapter 5 — Building uds-lite from Scratch (6 sections)

- [5.1 uds-lite: An Overview — A Teaching-Grade UDS Implementation](chapters/5.1-uds-lite-Overview-A-Teaching-Grade-UDS-Implementation.md)
- [5.2 Message Encoding and Decoding: The Message Engine of SIDs and the Positive-Response Bit](chapters/5.2-Message-Encoding-and-Decoding-The-Message-Engine-of-SIDs-and-the-Positive-Response-Bit.md)
- [5.3 ECU Side: Session Management, SID Dispatch, and DID Storage](chapters/5.3-ECU-Side-Session-Management-SID-Dispatch-and-DID-Storage.md)
- [5.4 Tester Side: Per-Service Sending and Response Parsing](chapters/5.4-Tester-Side-Per-Service-Sending-and-Response-Parsing.md)
- [5.5 The Interactive Diagnostic Terminal: A UDS Console on the Command Line](chapters/5.5-The-Interactive-Diagnostic-Terminal-A-UDS-Console-on-the-Command-Line.md)
- [5.6 Full-System Test: One Complete Diagnostic Loop](chapters/5.6-Full-System-Test-One-Complete-Diagnostic-Loop.md)

## Quick Start

Read online: browse the Markdown files under `en/chapters/`, in section order (1.1 through 5.6).

Running the uds-lite teaching code:

```bash
git clone https://github.com/Lularible/uds-book.git
cd uds-book/uds-lite
make

# Terminal A: ECU simulator
./build/x86-64/uds_server

# Terminal B: automated diagnostic workflow
./build/x86-64/uds_client

# Or: interactive diagnostic terminal
./build/x86-64/uds_shell
```

## License

Book content: [CC BY-NC-ND 4.0](../LICENSE) · uds-lite source code: MIT

## Companion Books

This book is one volume of the "Automotive Electronics Septet" series. The other six volumes are already published:

- **[From Sand to Ruts — An Engineer's Understanding](https://github.com/Lularible/from-sand-to-ruts)** — From Turing machines to the CAN bus, from semiconductor physics to AUTOSAR; a panoramic primer written for automotive electronics engineers.
- **[PTP — From Thought Experiments to a Working Implementation](https://github.com/Lularible/ptp-book)** — Time synchronization, from thought experiments to protocol source code and a working implementation.
- **[HSM — From Thought Experiments to a Security Cornerstone](https://github.com/Lularible/hsm-book)** — From cave-painting cryptography to hardware security modules, covering the full technical chain of the automotive HSM.
- **[Storage — Building a Reliable Data Home on Unreliable Hardware](https://github.com/Lularible/storage-book)** — An in-depth technical book on the evolution of storage technology and the implementation of filesystems.
- **[Functional Safety — ISO 26262 Analysis and Code Implementation](https://github.com/Lularible/safety-book-iso26262)** — A functional-safety book narrated through the metaphor of the immune system, combining ISO 26262 analysis, source-code dissection, and hands-on implementation.
- **[Automotive Embedded Software Engineering — Engineering Through an Architectural Metaphor](https://github.com/Lularible/swe-book)** — The engineering-methodology volume: architecture principles and quality infrastructure, with a runnable CI-pipeline teaching project, eng-lite.

## Acknowledgements

- Thanks to [@web-l](https://github.com/web-l) for building and maintaining the [mdBook site](https://web-l.github.io/lularible-books/) for this series.

---

If you find it useful, a ⭐ is the best support. And if you can pass it on to someone who needs it, even better. 🚗💨
