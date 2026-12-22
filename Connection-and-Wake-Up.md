# Connection and wake-up guide

The project uses two separate CAN buses. The wake frame is transmitted by the MCP2515 on InterCAN; PCS is only the trigger in the example and the source of the per-pack summaries, including the master's.

## Buses at a glance

| Bus | Bitrate | Interface in the example | Where it connects | Primary data |
| --- | --- | --- | --- | --- |
| PCS CAN | 500 kbps | ESP32 native CAN controller + transceiver | Master battery PCS port / inverter cable, tapped at the master | Per-pack summaries including the master, array summaries, and the `0x351` wake trigger |
| InterCAN | 250 kbps | MCP2515 over SPI | Last slave battery's OUT port | Wake transmission and extended cell-voltage frames |

- Only the master battery uses its PCS port. All slave PCS ports, including the last battery's, are empty.
- The master battery's InterCAN IN port is empty. InterCAN OUT goes to Pack 2 IN, and each remaining slave is daisy-chained OUT to IN. The last slave's OUT port goes to the MCP2515.
- The passive Y-splitter goes on the PCS cable between the inverter and the master battery. It is only needed to tap PCS for the optional summaries; it is not part of the wake path.
- No PCS connection is needed for the wake itself if you use a boot or timer trigger instead.
- Keep the tap stub short and preserve proper CAN bus termination.

For the frame IDs on each bus, see the [battery support list and frame IDs](Battery-Support-List).

## Simple monitoring layout (no inline MitM)

```mermaid
flowchart LR
    MASTER["Master battery: Pack 1<br/>PCS port: connected to inverter<br/>InterCAN IN: empty<br/>InterCAN OUT: to Pack 2 IN"]
    S2["Slave battery: Pack 2<br/>PCS port: empty<br/>InterCAN IN and OUT"]
    S3["Slave battery: Pack 3<br/>PCS port: empty<br/>InterCAN IN and OUT"]
    S4["Last battery: Pack 4<br/>PCS port: empty<br/>InterCAN IN from Pack 3<br/>InterCAN OUT to ESP"]
    ICBUS(("InterCAN network<br/>250 kbps"))

    subgraph ESP["ESP32 at Pack 4 OUT"]
        direction LR
        TRIGGER["Boot or timer trigger"]
        MCP["MCP2515<br/>250 kbps, NORMAL mode<br/>TX wake, RX extended cell frames"]
        PCSRX["Optional PCS receiver<br/>500 kbps CAN RX"]
        TRIGGER -->|"send once"| MCP
    end

    INV["Deye inverter"]
    YPC{{"Passive Y-splitter<br/>on the PCS link at the master battery"}}
    INV <-->|"PCS cable"| YPC
    YPC <-->|"continues to<br/>master PCS port"| MASTER
    YPC -->|"optional PCS tap"| PCSRX

    MASTER ---|"InterCAN OUT to Pack 2 IN<br/>250 kbps"| S2
    S2 ---|"OUT to next IN"| S3
    S3 ---|"OUT to Pack 4 IN"| S4
    S4 ---|"last battery OUT"| MCP

    MCP -->|"TX wake onto the InterCAN network<br/>from the last battery OUT at 250 kbps<br/>0x18A2FF80, 29-bit extended<br/>DLC 1, data 0x01"| ICBUS
```

The four-pack drawing is the layout discussed in [issue #12](https://github.com/Psynosaur/esphome-deye-bms/issues/12). For a different number of packs, end the InterCAN daisy chain at the last battery's OUT port and connect the MCP2515 there. The MCP2515 broadcasts the wake onto InterCAN from that point; it is not addressed to the master.

## Live installation with an active MitM

Our live system also runs an active `mitm-deye` inline on PCS between the master BMS and the inverter. A passive splitter downstream of the MITM, on the inverter side, feeds the separate `Deye Battery CAN` ESP with all forwarded BMS frames. That ESP's MCP2515 is at the last battery's OUT port, where it transmits the wake and receives the resulting cell frames.

```mermaid
flowchart LR
    subgraph PCS["PCS line: 500 kbps"]
        direction LR
        MASTER["Master battery: Pack 1<br/>PCS port<br/>InterCAN IN: empty<br/>InterCAN OUT: to Pack 2 IN"]
        MITM["mitm-deye ESP32<br/>inline active MITM<br/>500 kbps both sides"]
        SPLIT{{"Downstream splitter<br/>on inverter side"}}
        INV["Deye inverter"]

        MASTER <-->|"PCS from master BMS"| MITM
        MITM <-->|"forwarded or modified frames"| SPLIT
        SPLIT <-->|"PCS to inverter"| INV
    end

    subgraph DBC["Deye Battery CAN ESP: deye-pcs-can-bus"]
        direction LR
        PCSCAN["Native CAN receiver on PCS<br/>500 kbps<br/>sees 0x351"]
        MCP["MCP2515 on InterCAN<br/>250 kbps, NORMAL mode<br/>transmits wake and receives cells"]

        PCSCAN -.->|"0x351 triggers send once"| MCP
    end

    S2["Slave battery: Pack 2<br/>PCS port: empty<br/>InterCAN IN and OUT"]
    S3["Slave battery: Pack 3<br/>PCS port: empty<br/>InterCAN IN and OUT"]
    SN["Last slave battery: Pack N<br/>PCS port: empty<br/>InterCAN OUT to MCP2515"]
    ICBUS(("InterCAN network<br/>250 kbps"))

    SPLIT -->|"downstream PCS tap"| PCSCAN
    MASTER ---|"InterCAN OUT to Pack 2 IN<br/>250 kbps"| S2
    S2 ---|"OUT to next IN"| S3
    S3 ---|"OUT to next IN"| SN
    SN ---|"last battery OUT"| MCP

    MCP -->|"TX wake onto the InterCAN network<br/>from the last battery OUT at 250 kbps<br/>0x18A2FF80, 29-bit extended<br/>DLC 1, data 0x01"| ICBUS
```

The active MitM is not required for basic monitoring and lives in a separate project. The wake arrow ends at the InterCAN network because the MCP2515 broadcasts the frame onto the bus from the last battery's OUT port; every pack on InterCAN receives it.

## Wake-up frame and procedure

After the batteries are power-cycled, PCS data may still be available while the extended cell-voltage messages are missing on InterCAN. Send the wake frame to enable cell reporting:

| Field | Value |
| --- | --- |
| CAN ID | `0x18A2FF80`, 29-bit extended |
| DLC | 1 |
| Data | `0x01` |
| Bus and bitrate | InterCAN, 250 kbps |
| Sender | MCP2515 at the last slave battery's OUT port |
| Delivery | Broadcast to every pack on InterCAN; not addressed to the master |
| Repetition | One transmission per ESP boot was enough until the batteries were power-cycled again. A short 1 Hz test is another option. |

1. Connect the MCP2515 to InterCAN at the last battery's OUT port and configure it for 250 kbps. It must be in NORMAL mode, not `LISTENONLY`, to transmit the wake. In the checked-in configuration `mode: LISTENONLY` is commented out.
2. Trigger the send once per ESP boot. In the example, the ESP32's native CAN controller receives `0x351` on PCS and the firmware sends the wake once using a `send_flag`. A boot or timer trigger is an alternative if you do not want to decode any PCS traffic. The PCS frame is only the trigger; it is not the transport for the wake frame.
3. Transmit the following through the MCP2515 on InterCAN:

   ```cpp
   std::vector<uint8_t> data{0x01};
   id(mcp2515_can)->send_data(0x18A2FF80, true, data);
   ```

4. Once woken, the MCP2515 receives the extended cell frames for the whole array from the same InterCAN connection. It does not make the master's standard `0x150` summary appear on InterCAN.
5. If you also want the master's SOC and the other per-pack summaries, connect a separate 500 kbps PCS receiver to the Y-splitter on the inverter-to-master cable. For example, use the ESP32 native CAN interface with a transceiver or another MCP2515. That PCS interface is optional and is not involved in sending the wake.

## Behaviour and caveats

- Wake-frame testing was done on Deye RW-M6.1 and SE-G5.1 Pro batteries. The SE-F5 Pro-C has not been verified; treat the wake procedure as experimental on that model. See the [battery support list](Battery-Support-List).
- The wake enables the extended cell-voltage messages on InterCAN. It did not bring the master's standard `0x150` frame onto InterCAN; per-pack summaries, including the master's, belong on PCS CAN at 500 kbps.
- The MCP2515 cannot transmit the initial wake while in `LISTENONLY`. The firmware sends the wake once per ESP boot and leaves the interface in NORMAL mode. Switching it back to `LISTENONLY` after the wake was not tested.
- Restart the ESP (or otherwise arrange another wake transmission) after power-cycling the batteries, since one transmission per boot was what worked in testing.
- `0x18A20080` is associated with the Deye app and is not required.
- Extended background frames such as `0x08020101`, `0x08028001` and `0x0803FF01` may be visible without the cell-voltage broadcasts. Their presence does not mean the cell data is enabled.
