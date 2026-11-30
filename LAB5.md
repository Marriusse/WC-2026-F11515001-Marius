# Lab 5: From Initial Access to RRC Connection Setup

This report reconstructs and analyzes the 5G NR Initial Access and RRC Connection Setup procedure—from Cell Search to `RRC_CONNECTED`—using the supplied OpenAirInterface (OAI) UE log (`Lab5-ue.log`), gNB log (`Lab5-gnb.log`), and Wireshark MAC-NR trace (`Lab5.pcap`).

---

## Task 1: From Cell Search to Msg2 RAR

### Step 1: Cell Search and Initial Synchronization

Command executed on `Lab5-ue.log`:

```bash
grep -nE 'Starting cell search|Initial sync successful' Lab5-ue.log
```

<img width="581" height="243" alt="step1" src="https://github.com/user-attachments/assets/063883e7-2e34-4870-bd4c-d3f65e441447" />

**Recorded Values:**
* **Cell search started:** line `56` (center frequency `3619200000` Hz, bandwidth `106` PRBs)
* **UE initial synchronization succeeded:** **Yes** (`Initial sync successful`, line `63`)
* **PCI:** `0`

**Explanation:**  
The UE log confirms that cell search and initial synchronization succeeded on cell **PCI = 0**. After completing initial time and frequency synchronization (by detecting the PSS/SSS and identifying the PCI), the UE is locked onto the cell's frame and slot timing. It is now able to decode the Physical Broadcast Channel (PBCH) to read the Master Information Block (MIB) and subsequently receive downlink broadcast system information (SIB1).

---

### Step 2: MIB and SIB1

Wireshark display filter: `nr-rrc`

* **MIB Frame number:** `502`
* **SIB1 Frame number:** `503`

#### MIB (Frame 502)
<img width="1512" height="947" alt="step2-mib" src="https://github.com/user-attachments/assets/ebd38a55-6530-41f2-95a9-85873e72f8cc" />

#### SIB1 (Frame 503)
<img width="1512" height="947" alt="step2-sib1" src="https://github.com/user-attachments/assets/75506e3b-79ed-4cdd-9e29-b0a10e7f6cae" />

**Explanation:**  
MIB and SIB1 are periodically broadcast system-information messages that provide the common cell configuration required before the UE can attempt Random Access:
* **MIB** (sent on `BCCH-BCH`) delivers the minimum physical-layer parameters needed to receive SIB1, including the System Frame Number (SFN), common subcarrier spacing (`scs30or120`), `pdcch-ConfigSIB1` (CORESET 0 scheduling info), and cell barring status (`notBarred`).
* **SIB1** (sent on `BCCH-DL-SCH`) provides cell access and selection information (PLMN `MCC=208, MNC=95`, `trackingAreaCode = 40960`, `cellIdentity`, `q-RxLevMin`), frequency band (`n78`), TDD pattern, and common uplink/PRACH parameters (`servingCellConfigCommon`) required for the UE to initiate the Random Access procedure.

---

### Step 3: Msg1 PRACH

Command executed on `Lab5-ue.log`:

```bash
grep -nE 'PRACH' Lab5-ue.log
```

<img width="582" height="334" alt="step3-terminal" src="https://github.com/user-attachments/assets/da4b33f8-668f-4755-bf29-ae7ddee427da" />

Wireshark search (`Packet details` → `RACH Preamble chosen`):

<img width="1512" height="947" alt="step3-rapid" src="https://github.com/user-attachments/assets/7dc0182e-3211-4023-9292-4fffec6a67ab" />

**Recorded Values:**
* **Msg1 log line number:** `81`
* **`frame.slot`:** `553.19`
* **`preambleIndex`:** `16`
* **Wireshark Frame number:** `489` (`MAC-LTE RACH Preamble chosen`)
* **Wireshark `RAPID`:** `16`

**Answers:**
1. **Which Random Access message is this PRACH transmission?**  
   This is **Msg1 (Random Access Preamble)**, the first message of the 4-step Contention-Based Random Access (CBRA) procedure.
2. **At which `frame.slot` and with which `preambleIndex` does the UE log show transmission?**  
   Line `81` of `Lab5-ue.log` shows the PRACH transmission at **`frame.slot = 553.19`** with **`preambleIndex = 16`**.
3. **Does the Wireshark `RAPID` match the UE-log `preambleIndex`? What does this show?**  
   **Yes**, both values are **`16`**. This confirms that the gNB successfully detected the exact PRACH preamble sent by the UE, correlating the UE-side transmission log with the gNB-side Wireshark capture.

---

### Step 4: Msg2 RAR in Wireshark

Wireshark search (`Packet details` → `RAR`):

<img width="1512" height="947" alt="step4-packet490" src="https://github.com/user-attachments/assets/201094a4-71aa-4b61-b74c-74be3fbe1976" />

**Recorded Values:**
* **Frame number:** `490` (`MAC-NR RAR`, `RA-RNTI = 0x010f (271)`)
* **`RAPID`:** `16`
* **`Temporary C-RNTI`:** `0xf21e` (`61982`)

**Explanation:**  
In Frame `490`, the gNB transmits **Msg2 (Random Access Response)** addressed to `RA-RNTI = 0x010f`. Matching `RAPID = 16` confirms reception of the UE's Msg1 preamble. The RAR provides a Timing Advance command (`TA = 0`), allocates an uplink PUSCH resource grant for Msg3, and assigns **`Temporary C-RNTI = 0xf21e (61982)`** so the UE can be identified during the remaining steps of the Random Access procedure.

---

## Task 2: Complete Random Access and RRC Connection Setup

### Step 1: RRCSetupRequest (Msg3)

Wireshark display filter: `nr-rrc.rrcSetupRequest_element`

<img width="1512" height="947" alt="t2step1" src="https://github.com/user-attachments/assets/ce7ce1f4-1988-4078-9504-789b7c5eeb1f" />

**Recorded Values:**
* **Frame number:** `491`
* **Context RNTI:** `61982` (`0xf21e`)

**Answers:**
1. **Does the `Context RNTI` match the `Temporary C-RNTI` in the Task 1 / Step 4 RAR? What does this show?**  
   **Yes**, `61982` matches `Temporary C-RNTI = 0xf21e (61982)` from Frame `490`. This confirms that the UE successfully decoded the Msg2 RAR and used both the assigned Temporary C-RNTI and the allocated uplink grant to transmit **Msg3 (`RRCSetupRequest`)** on `UL-CCCH` (SRB0).
2. **Can you claim that the RRC connection has been established after seeing only `RRCSetupRequest`? Why or why not?**  
   **No.** `RRCSetupRequest` is only the UE's initial request to establish a connection. At this point, contention resolution has not yet completed (another UE could have selected the same preamble), the gNB has not yet accepted the request or configured SRB1 via `RRCSetup`, and the UE has neither entered `RRC_CONNECTED` nor sent `RRCSetupComplete`.

---

### Step 2: RRCSetup (Msg4)

Wireshark display filter: `nr-rrc.rrcSetup_element`

<img width="1512" height="947" alt="t2step2" src="https://github.com/user-attachments/assets/b60469de-7b46-4857-806f-90132f91220a" />

**Recorded Values:**
* **Frame number:** `492`
* **Context RNTI:** `61982` (`0xf21e`)
* **`rrc-TransactionIdentifier`:** `1`
* **`Contention Resolution` present:** **Yes** (`MAC-NR DL-SCH (Contention Resolution)` / `Subheader: (Contention Resolution)`)

**Answers:**
1. **Which message is this in four-step Random Access?**  
   This is **Msg4 (Contention Resolution / RRCSetup)**.
2. **What does it mean that `Contention Resolution` and `RRCSetup` appear in the same downlink message?**  
   It means the gNB combines the MAC-layer **UE Contention Resolution Identity CE** (which echoes the UE's Msg3 identity to resolve any RACH collision and confirm this UE won contention) and the RRC-layer **`RRCSetup`** message (which configures SRB1 and radio resources) in the same `DL-SCH` transport block. This completes the 4-step Random Access procedure and advances RRC connection establishment in a single downlink transmission.

---

### Step 3: RRCSetupComplete

Wireshark display filter: `nr-rrc.rrcSetupComplete_element`

<img width="1512" height="947" alt="t2step3" src="https://github.com/user-attachments/assets/ed2aec6b-7dea-42cb-9fdd-e588aead6eaf" />

**Recorded Values:**
* **Frame number:** `498` (`MAC-NR UL-SCH`, `RLC-NR` → `PDCP-NR` → `UL-DCCH-Message` → `rrcSetupComplete`)
* **Context RNTI:** `61982` (`0xf21e`)
* **`rrc-TransactionIdentifier`:** `1`

**Answers:**
1. **Does the `Context RNTI` still match the `Temporary C-RNTI` in the RAR?**  
   **Yes**, it remains `61982` (`0xf21e`). Following successful contention resolution in Msg4, the Temporary C-RNTI has been promoted to the UE's permanent **C-RNTI** in this cell.
2. **Does the `rrc-TransactionIdentifier` match the `RRCSetup` in Step 2? What is the purpose of this comparison?**  
   **Yes**, both messages carry `rrc-TransactionIdentifier = 1`. Comparing this identifier verifies that the uplink `RRCSetupComplete` message is the exact confirmation corresponding to the downlink `RRCSetup` transaction initiated in Frame `492`.

---

### Step 4: Confirm the Final Random Access and RRC Connection Result

Command executed on `Lab5-ue.log`:

```bash
grep -nE '4-Step RA procedure succeeded|Received NR_RRCSetup|RRCSetupComplete|State = NR_RRC_CONNECTED' Lab5-ue.log
```

<img width="579" height="355" alt="t2step4" src="https://github.com/user-attachments/assets/f2bca6b5-ffdd-401d-a0c0-300b396055b1" />

**Recorded Line Numbers:**
* **`4-Step RA procedure succeeded`:** line `87`
* **`Received NR_RRCSetup`:** line `88`
* **`State = NR_RRC_CONNECTED`:** line `90`
* **`Generating RRCSetupComplete`:** line `93`

**Answers:**
1. **In log order, what are the three events from successful Random Access to generating `RRCSetupComplete`?**  
   After `4-Step RA procedure succeeded` (line `87`), the three events are:
   1. `Received NR_RRCSetup` on `DL-CCCH (SRB0)` (line `88`)
   2. `State = NR_RRC_CONNECTED` (line `90`)
   3. `Generating RRCSetupComplete` on `UL-DCCH (SRB1)` (line `93`)
2. **What do `4-Step RA procedure succeeded` and `State = NR_RRC_CONNECTED` each prove?**  
   * **`4-Step RA procedure succeeded`** proves at the **MAC layer** that Contention Resolution succeeded, uplink synchronization and resource allocation are complete, and `0xf21e` is confirmed as the UE's active C-RNTI.
   * **`State = NR_RRC_CONNECTED`** proves at the **RRC layer** that the UE has processed `RRCSetup`, established SRB1, and transitioned from `RRC_IDLE` to `RRC_CONNECTED` with the gNB—completing radio-level connection setup before 5GC NAS Registration begins.

---

## Task 3: Initial Access MSC Diagram

```mermaid
sequenceDiagram
    participant UE
    participant gNB

    Note over UE: State - RRC_IDLE<br/>Cell Search and Initial Sync (PCI = 0, Line 63)

    gNB->>UE: MIB / SIB1 (Frames 502, 503)<br/>Broadcasts essential cell, timing, and common RACH parameters for initial access.

    UE->>gNB: Msg1 - PRACH Preamble (Frame 489, slot 553.19, RAPID=16)<br/>Initiates 4-step Random Access and requests uplink synchronization and resources.

    gNB->>UE: Msg2 - RAR (Frame 490, RA-RNTI=0x010f, RAPID=16, TC-RNTI=0xf21e)<br/>Acknowledges preamble, sends Timing Advance, assigns Temporary C-RNTI, and grants UL for Msg3.

    UE->>gNB: Msg3 - RRCSetupRequest (Frame 491, RNTI=61982)<br/>Requests RRC connection setup on UL-CCCH (SRB0) using the allocated UL grant.

    gNB->>UE: Msg4 - RRCSetup + Contention Resolution (Frame 492, RNTI=61982, xid=1)<br/>Resolves RACH contention and configures SRB1 so the UE can establish the RRC connection.

    Note over UE: 4-Step RA Succeeded (Line 87)<br/>State - RRC_CONNECTED (Line 90)

    UE->>gNB: RRCSetupComplete (Frame 498, RNTI=61982, xid=1)<br/>Confirms RRC connection setup on UL-DCCH (SRB1) and carries the initial NAS Registration Request.
```
