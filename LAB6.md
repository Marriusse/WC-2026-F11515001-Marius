# Lab 6 — NTN Initial Access and RRC Connection Setup

## Experimental Setup

The experiment ran in a Linux VM in UTM on macOS using OpenAirInterface v2.4.0 and the RFsimulator. The OAI 5G Core containers were running and healthy before the experiment.

The gNB ran in standalone mode with the band 254 transparent LEO configuration and 25 PRBs. The gNB address was `192.168.70.129`, and the AMF address was `192.168.70.132`. The successful run used the lab guide’s UE settings plus `--autonomous-ta` to update timing advance based on downlink timing drift.

The T-tracer recorded `WIRESHARK` events in `Lab6-NTN.raw`. The raw trace was converted to `Lab6-NTN-macnr.pcap` using `macpdu2wireshark`. The PCAP, UE log, and gNB log all came from the same successful run.

## Task 1 — LEO Channel and Initial Synchronization

<img width="1173" height="292" alt="Capture d’écran, le 2026-12-08 à 17 14 44" src="https://github.com/user-attachments/assets/8ae1460f-6137-4f6a-a951-7078749c1580" />

The UE loaded the `SAT_LEO_TRANS` channel model and synchronized with the cell while the simulator applied satellite propagation delay and Doppler shift.

| Measurement | Value | UE log line |
|---|---:|---:|
| Satellite orbit height | 600 km | 70 |
| Configured propagation delay | 20.000000 ms | 78 |
| First observed downlink delay | 18.885125 ms | 86 |
| First observed downlink Doppler shift | +57.341459 kHz | 86 |
| Physical cell ID (PCI) | 0 | 101 |

The `propagation delay` line reports the 20 ms value configured when launching the RFsimulator. The first `Downlink delay` reports the delay calculated by the LEO channel model at that point in the simulated orbit. The model uses the satellite geometry, so the calculated delay can differ from the configured value and change as the satellite moves.

Line 101, `Initial sync successful, PCI: 0`, confirms that the UE found and synchronized with the cell.

## Task 2 — NR and NTN System Information

### Step 1 — MIB and SIB1

<img width="1512" height="949" alt="Capture d’écran, le 2026-12-08 à 21 51 54" src="https://github.com/user-attachments/assets/dfe63d40-7a12-480a-8668-8da6f75cdb97" />

Frame 1 contains the MIB on BCH. Its `pdcch-ConfigSIB1` field provides the control channel configuration the UE uses to find SIB1.

<img width="1512" height="947" alt="Capture d’écran, le 2026-12-08 à 21 53 08" src="https://github.com/user-attachments/assets/056d763f-7a92-497a-9de1-f1766f05efdc" />

Frame 2 contains SIB1 on DL-SCH. Under `cellAccessRelatedInfo`, the `trackingAreaCode` is `0x00A000`, or `40960` in decimal.

| Field | Observed value |
|---|---|
| MIB frame number | 1 |
| MIB transport channel | BCH |
| SIB1 frame number | 2 |
| SIB1 transport channel | DL-SCH |
| SIB1 `trackingAreaCode` | `0x00A000` (40960) |

The gNB broadcasts MIB and SIB1 periodically so UEs that start cell acquisition at different times can receive them. This is why both messages appear repeatedly in the capture.

The NTN UE still needs the basic NR cell configuration. It reads the MIB to locate SIB1, then uses SIB1 to learn the cell access configuration and how to acquire additional system information, including SIB19.

### Step 2 — SIB19

<img width="1512" height="947" alt="Capture d’écran, le 2026-12-08 à 22 00 22" src="https://github.com/user-attachments/assets/bfea442d-6811-4fa5-8572-a3da0f1c4089" />

Frame 36 carries SIB19 on DL-SCH. The expanded `ntn-Config-r17` contains the uplink synchronization validity, scheduling offset, common timing advance and drift, and satellite ephemeris.

| Field | Observed value |
|---|---|
| SIB19 frame number | 36 |
| Transport channel | DL-SCH |
| `ntn-UlSyncValidityDuration-r17` | `s5` (5 seconds) |
| `cellSpecificKoffset-r17` | `40` |
| `ta-Common-r17` | `4627000` |
| `ta-CommonDrift-r17` | `-230000` |
| `ephemerisInfo-r17` type | `positionVelocity-r17` |

<img width="1073" height="158" alt="Capture d’écran, le 2026-12-08 à 21 58 27" src="https://github.com/user-attachments/assets/51f51d26-e6b5-410c-adf4-774ec0f80588" />

Line 111 shows `Found SIB19`. Line 114 reports `k_offset = 40 ms (40 slots)` and a total timing advance of `37.645073 ms`, with a computed advance of `289083 samples`.

1. SIB19 adds NTN-specific information to the basic NR cell configuration from MIB and SIB1. It provides timing and scheduling parameters for the satellite link, along with the satellite's position and velocity.
2. As the satellite moves, the path length and relative velocity change. The UE uses the timing, drift, and ephemeris information to account for changing propagation delay and Doppler, so its uplink transmissions can reach the gNB at the intended time and frequency.
3. Wireshark shows `cellSpecificKoffset-r17 = 40`, and the UE log shows `k_offset = 40 slots`. With numerology 0, each slot is 1 ms. This confirms that the UE decoded the broadcast scheduling offset and used the same value in its NTN timing configuration.

## Task 3 — Random Access

### Step 1 — Msg1 PRACH

<img width="1054" height="288" alt="Capture d’écran, le 2026-12-08 à 22 05 57" src="https://github.com/user-attachments/assets/3e27c521-3bda-41fe-a16c-73242c15462e" />

The UE log records three PRACH transmissions. The third was followed by a matching RAR at `26.1` on line 131.

| UE log line | PRACH frame.slot | `preambleIndex` |
|---:|---:|---:|
| 117 | `1.4` | 58 |
| 120 | `15.4` | 1 |
| 127 | `25.4` | 49 |

<img width="1512" height="947" alt="Capture d’écran, le 2026-12-08 à 22 09 03" src="https://github.com/user-attachments/assets/8050ecd5-d3c9-47bd-a7e7-f99f5c73878f" />

| Successful-chain field | Observed value |
|---|---:|
| PRACH frame.slot | `25.4` |
| UE `preambleIndex` | 49 |
| Wireshark PRACH tracer frame | 4620 |
| Tracer RAPID | 49 |
| Tracer RACH Attempt Number | 0 |

The UE's `preambleIndex` of `49` matches the tracer's RAPID in frame 4620. This ties the UE transmission at `25.4` to the preamble identified on the gNB side and to the RAR that the UE accepted.

The UE log records what the UE transmitted. The gNB tracer records what the gNB detected and exported. A transmitted preamble can be missed or detected with a different index, so the absence of a matching tracer entry is insufficient to conclude that the UE never sent it.

### Step 2 — Msg2 Random Access Response

<img width="1512" height="947" alt="Capture d’écran, le 2026-12-08 à 22 11 29" src="https://github.com/user-attachments/assets/1c07f46f-541a-4651-9478-8c84b843f2bc" />

The gNB sent the RAR in radio frame 26, slot 1. It included an uplink grant for Msg3 and assigned Temporary C-RNTI `0x47d3`.

| Field | Observed value |
|---|---|
| RAR Wireshark frame number | 4621 |
| Radio frame.slot | `26.1` |
| RA-RNTI | `0x0041` (65) |
| RAPID | 49 |
| Timing Advance command | 0 |
| Temporary C-RNTI | `0x47d3` (18387) |

The RAR's RAPID `49` matches the `preambleIndex` of the UE transmission at `25.4`. This identifies the RAR as the response to that PRACH transmission.

The Temporary C-RNTI gives the gNB and UE a temporary identifier for the connection attempt while contention resolution is pending. The same value should appear in the MAC context of Msg3, which carries `RRCSetupRequest`.

## Task 4 — RRC Connection Setup

### Step 1 — Msg3 RRCSetupRequest

<img width="1512" height="947" alt="Capture d’écran, le 2026-12-08 à 22 14 52" src="https://github.com/user-attachments/assets/02c803e0-0f68-4435-9fee-39ca7eacf70b" />

The UE sent `RRCSetupRequest` on UL-CCCH, carried by UL-SCH.

| Field | Observed value |
|---|---|
| `RRCSetupRequest` Wireshark frame number | 4627 |
| Context RNTI | `0x47d3` (18387) |
| `ue-Identity` type | `randomValue` |
| `establishmentCause` | `mo-Signalling` (3) |

The Context RNTI matches the Temporary C-RNTI assigned in RAR frame 4621. This links the setup request to the same random access attempt.

`RRCSetupRequest` shows that the UE requested a connection. The gNB still has to resolve contention and send `RRCSetup`, and the UE has to apply the configuration and respond with `RRCSetupComplete`.

### Step 2 — Msg4 RRCSetup

<img width="1512" height="947" alt="Capture d’écran, le 2026-12-08 à 22 18 47" src="https://github.com/user-attachments/assets/c073374c-6eb7-4ebe-846f-f8865f5c3264" />

The gNB sent `RRCSetup` to the UE on DL-CCCH, carried by DL-SCH. The same downlink MAC PDU contained the Contention Resolution control element.

| Field | Observed value |
|---|---|
| `RRCSetup` Wireshark frame number | 4628 |
| Context RNTI | `0x47d3` (18387) |
| `rrc-TransactionIdentifier` | 1 |
| Contention Resolution present | Yes |
| SRB identity | 1 (SRB1) |

Msg4 resolves contention in the four-step Random Access procedure and delivers the initial RRC configuration. The Contention Resolution Identity `18b6228ee5e6` matches the UL-CCCH payload in Msg3, allowing the UE to recognize that the gNB accepted its request. `RRCSetup` configures SRB1 and supplies `masterCellGroup` with the radio configuration the UE needs to continue RRC signaling.

### Step 3 — RRCSetupComplete

<img width="1512" height="947" alt="Capture d’écran, le 2026-12-08 à 22 21 39" src="https://github.com/user-attachments/assets/3f5710fa-19bb-43be-8677-a736273a4baa" />

Wireshark reassembled the RRC message from three RLC-NR fragments. The PDCP context identifies the message as uplink signaling on SRB1.

| Field | Observed value |
|---|---|
| `RRCSetupComplete` Wireshark frame number | 4649 |
| Context RNTI | `0x47d3` (18387) |
| `rrc-TransactionIdentifier` | 1 |
| `selectedPLMN-Identity` | 1 |

The Context RNTI matches the Temporary C-RNTI assigned in RAR frame 4621, and transaction ID `1` matches `RRCSetup` in frame 4628. Together, these values link the completion message to the same UE and RRC setup transaction.

`RRCSetupComplete` completes RRC connection establishment. The embedded `dedicatedNAS-Message` carries a Registration Request, which initiates a separate 5G Core procedure. Confirming registration completion requires subsequent NAS signaling.

### Step 4 — Confirm the RRC state

<img width="1193" height="199" alt="Capture d’écran, le 2026-12-08 à 22 23 37" src="https://github.com/user-attachments/assets/32f3905b-a9b6-4043-8a6c-e1ed8b526c69" />

| UE log event | Line |
|---|---:|
| `4-Step RA procedure succeeded` | 134 |
| `Received NR_RRCSetup` | 135 |
| `State = NR_RRC_CONNECTED` | 137 |
| `Generating RRCSetupComplete` | 140 |

Line 134 confirms that the MAC-layer Random Access procedure reached successful contention resolution. To verify RRC connection establishment, line 135 shows that the UE received `RRCSetup`, line 137 shows that it entered the connected state, and Wireshark frame 4649 shows the transmitted `RRCSetupComplete`.

`NR_RRC_CONNECTED` confirms the UE's RRC state with the gNB. Confirming 5G Core registration or PDU session establishment requires evidence from those separate procedures.

## Task 5 — NTN Initial Access Compared with Terrestrial NR

### Step 1 — NTN LEO Message Sequence Chart

```mermaid
sequenceDiagram
    participant UE
    participant gNB

    Note over UE,gNB: LEO channel, propagation delay, and Doppler (UE log 70, 78, 86)
    Note over UE: Cell search and initial synchronization (UE log 101)
    gNB-->>UE: MIB broadcast (PCAP frame 1)
    gNB-->>UE: SIB1 broadcast (PCAP frame 2)
    gNB-->>UE: SIB19 broadcast (PCAP frame 36, UE log 111)
    UE->>gNB: Msg1 PRACH, preamble 49 (UE log 127, PCAP frame 4620)
    gNB-->>UE: Msg2 RAR, RAPID 49 (PCAP frame 4621)
    UE->>gNB: Msg3 RRCSetupRequest (PCAP frame 4627)
    gNB-->>UE: Msg4 RRCSetup and Contention Resolution (PCAP frame 4628)
    UE->>gNB: RRCSetupComplete (PCAP frame 4649)
    Note over UE: Final state NR_RRC_CONNECTED (UE log 137)
```

The chart follows the successful access attempt. The UE also transmitted two earlier PRACH preambles at `1.4` and `15.4` (log lines 117 and 120). The final note summarizes the state reached. The UE logged its local transition at line 137, then logged generation of `RRCSetupComplete` at line 140.

### Step 2 — Comparison with Terrestrial NR

The two message sequences below show independent runs. Read each pair of lifelines from top to bottom. The terrestrial reference is my [Lab 5 report](LAB5.md).

```mermaid
sequenceDiagram
    box Lab 5 Terrestrial NR
        participant TUE as UE
        participant TGNB as gNB
    end
    box Lab 6 NTN LEO
        participant NUE as UE
        participant NGNB as gNB
    end

    Note over TUE: Initial synchronization
    Note over NUE,NGNB: LEO delay and Doppler
    Note over NUE: Initial synchronization

    TGNB-->>TUE: MIB and SIB1
    NGNB-->>NUE: MIB, SIB1, and SIB19
    TUE->>TGNB: Msg1 PRACH
    NUE->>NGNB: Msg1 PRACH
    TGNB-->>TUE: Msg2 RAR
    NGNB-->>NUE: Msg2 RAR
    TUE->>TGNB: Msg3 RRCSetupRequest
    NUE->>NGNB: Msg3 RRCSetupRequest
    TGNB-->>TUE: Msg4 RRCSetup and Contention Resolution
    NGNB-->>NUE: Msg4 RRCSetup and Contention Resolution
    TUE->>TGNB: RRCSetupComplete
    NUE->>NGNB: RRCSetupComplete
    Note over TUE: Final state RRC_CONNECTED
    Note over NUE: Final state RRC_CONNECTED
```

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | Msg1 PRACH → Msg2 RAR → Msg3 `RRCSetupRequest` → Msg4 `RRCSetup` with Contention Resolution → `RRCSetupComplete`. | Same four-step Random Access and RRC setup sequence. | Same | PCAP frames 4620, 4621, 4627, 4628, and 4649. |
| System information the UE must read | MIB and SIB1, shown in frames 502 and 503. | MIB and SIB1, followed by SIB19 for the NTN configuration. | Different | PCAP frames 1, 2, and 36. UE log line 111 confirms SIB19 reception. |
| Timing relationship between Msg2 and Msg3 | `554.10` → `554.19`, or 9 slots × 0.5 ms = **4.5 ms**. | `26.1` → `30.9`, or 48 slots × 1 ms = **48 ms**. SIB19 supplies a 40-slot scheduling offset. | Different | PCAP frames 4621 and 4627 show the radio frame and slot. UE log line 114 shows `k_offset = 40 slots`. |
| Number of Msg1 transmissions | One transmission at `553.19`, shown in UE log line 81. | Three transmissions at `1.4`, `15.4`, and `25.4`. The third received the matching RAR. | Different in these runs | UE log lines 117, 120, 127, and 131. |
| Source of the timing advance | The gNB provides the timing advance command in the RAR. Its value was `0` in frame 490. | The UE computes NTN timing advance using SIB19 and its position. The RAR also carries a timing advance command, with value `0` in this run. | Different | SIB19 in PCAP frame 36, computed advance of `289083 samples` in UE log line 114, and RAR timing advance `0` in frame 4621. |
| Final RRC state | `NR_RRC_CONNECTED` in UE log line 90. | `NR_RRC_CONNECTED` in UE log line 137. | Same | UE log line 137 and `RRCSetupComplete` in PCAP frame 4649. |

### Step 3 — Procedure and Parameter Differences

1. **Message sequence and names:** Both runs use the same four-step Random Access exchange and the same RRC setup messages.
2. **System information:** SIB19 adds a system-information acquisition step before Random Access so the NTN UE can obtain the satellite timing and ephemeris parameters.
3. **Msg2-to-Msg3 timing:** Both UEs use the RAR uplink grant for Msg3. NTN uses an additional scheduling offset to accommodate the longer propagation delay.
4. **Number of Msg1 transmissions:** The three transmissions in Lab 6 are retries observed in this run, each using the existing Msg1 step.
5. **Timing advance:** NTN adds geometry-based uplink timing compensation. Both runs still use the RAR timing advance field.
6. **Final RRC state:** The meaning of `RRC_CONNECTED` is the same in both runs. It confirms that the UE has established its radio connection with the gNB. The `RRCSetupComplete` captures show the UE's response to setup. Confirming 5G Core registration or PDU session establishment requires separate signaling evidence in either run.
