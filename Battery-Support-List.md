# Battery support list and frame IDs

This page tracks Deye battery models reported to work with this project and the CAN frame IDs seen for them. It is community documentation, not an official Deye protocol specification; firmware and hardware revisions may change what is broadcast.

To add or correct a report, comment on [issue #12](https://github.com/Psynosaur/esphome-deye-bms/issues/12) with the battery model, firmware (if known), bus and bitrate, interface, observed frame IDs, and whether the wake frame was tried.

## Support status

| Battery | Status | Buses | Reported behaviour |
| --- | --- | --- | --- |
| Deye RW-M6.1 | Wake frame tested | PCS 500 kbps and InterCAN 250 kbps | Per-pack summaries on PCS; a single wake frame on InterCAN enables the extended cell-voltage frames. |
| Deye SE-G5.1 Pro | Wake frame tested | PCS 500 kbps and InterCAN 250 kbps | Same dual-bus behaviour as the RW-M6.1. An SE-G5.1 Pro-B owner also reported missing individual cell voltages before the wake frame was identified ([#3](https://github.com/Psynosaur/esphome-deye-bms/issues/3)). |
| Deye SE-F5 Pro-C | Community report only; wake frame not verified | InterCAN 250 kbps (reported); PCS 500 kbps for summaries (recommended) | Four-pack system: slave summaries `0x151`–`0x153` seen on InterCAN, no master `0x150` there, and no extended cell frames before a wake. See [issue #12](https://github.com/Psynosaur/esphome-deye-bms/issues/12). |

- **RW-M6.1 and SE-G5.1 Pro** — The project README says wake-frame testing was done on these models. The wake frame is transmitted by the MCP2515 on InterCAN at 250 kbps. It enabled the extended cell frames, but it did not bring the master's standard `0x150` summary onto InterCAN. The per-pack summaries, including the master's SOC, voltage and cell limits, were available on PCS at 500 kbps.
- **SE-F5 Pro-C (community report, [issue #12](https://github.com/Psynosaur/esphome-deye-bms/issues/12))** — An owner with four SE-F5 Pro-C packs on a SUN-15K-SG05LP3-EU-SM2 monitored InterCAN with an MCP2515 at 250 kbps. They decoded Packs 2–4 from `0x151`, `0x152` and `0x153`, but never saw the master's `0x150` on InterCAN. They saw `0x08020101`, `0x08028001` and `0x0803FF01`, but not `0x02098001` or `0x04008001`–`0x04038001`. The Deye Cloud app still showed all four packs. The owner had not reported trying the wake frame by the end of the thread, so treat the wake procedure as experimental on this model.

## Low-voltage dual-bus frame IDs

### PCS CAN — 500 kbps, standard 11-bit frames

The checked-in example uses the ESP32 native CAN controller on PCS. Only the master battery's PCS port is connected to the inverter; the slave PCS ports stay empty. For the master's per-pack summary, tap PCS with a passive splitter at the master.

Array and aggregate frames decoded by `deye-can-bus.yaml`:

| Frame ID | Decoded data |
| --- | --- |
| `0x351` | Charge voltage limit, charge current limit, discharge current limit and discharge voltage limit. Also used as the wake trigger in the example. |
| `0x355` | Array SOC and SOH. |
| `0x356` | Battery voltage, current and temperature. |
| `0x359` | Protection and alarm flags. |
| `0x35C` | Charging/discharging allowed and request flags. |
| `0x35E` | Total capacity and cell manufacturer code. |
| `0x361` | Maximum/minimum cell voltage and maximum/minimum temperature. |
| `0x364` | Module counts and status. |
| `0x371` | Array charge and discharge current limits. |

Per-pack summary frames decoded by `deye-can-bus.yaml`:

| Data | Pack 1 | Pack 2 |
| --- | --- | --- |
| MOS states (heat, precharge, discharge, charge, parallel finish) | `0x110` | `0x111` |
| Pack voltage, current, SOC and SOH | `0x150` | `0x151` |
| Maximum/minimum cell voltage and temperature | `0x200` | `0x201` |
| MOS temperature, heat-member temperature and charge/discharge current limits | `0x250` | `0x251` |
| Operation mode, fault level, cycle count and cell balancing | `0x400` | `0x401` |
| Charged/discharged energy | `0x550` | `0x551` |
| Fault counters: over/under-voltage, short circuit, MOS over-temperature | `0x700` | `0x701` |
| Fault counters: over-current, over-temperature | `0x750` | `0x751` |

- The per-pack summary IDs continue as `0x150`, `0x151` and later numbers for further packs. The checked-in YAML explicitly decodes Packs 1 and 2.
- `0x110` is only partially integrated: bytes 0–6 were skipped, which leaves another 56 entities per pack undecoded.

### InterCAN — 250 kbps, extended 29-bit frames

Connect the MCP2515 at the last slave battery's OUT port. It receives traffic for the whole array and transmits the wake frame.

#### Wake / enable frame

| CAN ID | DLC | Data | Sent on | Notes |
| --- | --- | --- | --- | --- |
| `0x18A2FF80` | 1 | `0x01` | InterCAN, 250 kbps, by the MCP2515 | 29-bit extended. Broadcast; one transmission per ESP boot was enough until the batteries were power-cycled. PCS is only the trigger, not the transport. |

`0x18A20080` is associated with the Deye app and is not required.

Cell-voltage frames decoded by `deye-can-bus.yaml`:

| Frame ID | Pack | Decoded data |
| --- | --- | --- |
| `0x02098001` | Pack 1 | High cell voltage and position, low cell voltage and position. |
| `0x04008001` | Pack 1 | Cell voltages 1–4. |
| `0x04018001` | Pack 1 | Cell voltages 5–8. |
| `0x04028001` | Pack 1 | Cell voltages 9–12. |
| `0x04038001` | Pack 1 | Cell voltages 13–16. |
| `0x02098002` | Pack 2 | High cell voltage and position, low cell voltage and position. |
| `0x04008002` | Pack 2 | Cell voltages 1–4. |
| `0x04018002` | Pack 2 | Cell voltages 5–8. |
| `0x04028002` | Pack 2 | Cell voltages 9–12. |
| `0x04038002` | Pack 2 | Cell voltages 13–16. |

- Cell voltages are decoded as 16-bit big-endian values in millivolts.
- The trailing `01` or `02` in these extended IDs selects the pack. The README says InterCAN carries extended cell data for the whole array; the checked-in example explicitly decodes Packs 1 and 2.
- Extended background frames such as `0x08020101`, `0x08028001` and `0x0803FF01` may be visible without the cell-voltage broadcasts. Their presence does not mean the cell data is enabled.

> **Master battery summary:** The wake frame does not make the master's standard `0x150` summary appear on InterCAN. Read the per-pack summaries, including the master's SOC, voltage and cell limits, from PCS at 500 kbps.

## High-voltage BMS example

[`hv-bms.yaml`](https://github.com/Psynosaur/esphome-deye-bms/blob/main/hv-bms.yaml) is a separate high-voltage configuration contributed by @gehoel in [issue #11](https://github.com/Psynosaur/esphome-deye-bms/issues/11). The repository does not name the battery model. It is a single MCP2515 bus at 500 kbps using extended IDs, not the low-voltage PCS/InterCAN dual-bus layout above.

| Frame ID | Decoded data |
| --- | --- |
| `0x4210` | Battery pack total voltage, current, temperature, SOC and SOH. |
| `0x4220` | Charge/discharge cutoff voltage and maximum current. |
| `0x4230` | Maximum/minimum single-cell voltage. |
| `0x4240` | Maximum/minimum single-cell temperature. |
| `0x4250` | Basic status, cycle period, fault, alarm and protection. |
| `0x4260` | Module maximum/minimum voltage. |
| `0x4270` | Module maximum/minimum temperature. |
| `0x4280` | Charge/discharge forbidden marks. |
| `0x4290` | Extended fault. |
| `0x42E0` | Serial number (ASCII). |
| `0x42F0` | Manufacturer name (ASCII). |
| `0x7310` | System equipment info: hardware/software version. |
| `0x7320` | System equipment info: battery configuration. |
