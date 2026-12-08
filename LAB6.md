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
