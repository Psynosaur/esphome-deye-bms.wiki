Welcome to the esphome-deye-bms wiki!

### Project documentation

- [Battery support list and frame IDs](Battery-Support-List) — tested models, community reports, and the CAN IDs used on each bus.
- [Connection and wake-up guide](Connection-and-Wake-Up) — two-bus topology, where to connect each interface, and how the wake frame works.

The ESPHome YAML, README and issue tracker are in the [main repository](https://github.com/Psynosaur/esphome-deye-bms).

The pinout and transceiver drawings below are general ESP32/MCP2515 wiring references. For the battery-side topology and the corrected wake path, see the [connection and wake-up guide](Connection-and-Wake-Up).

### Connection diagram

![image](https://github.com/user-attachments/assets/390ebfe9-11a5-4209-b506-f241679a1811)

### Esp pinout reference
  ![image](https://github.com/user-attachments/assets/0e724823-9dc5-4361-9d6f-69b7dace4180)
### MCP2515
  ![image](https://github.com/user-attachments/assets/1d4ead2f-428c-46f8-8b1c-fd2d710b731c)
### TJA1050
  ![image](https://github.com/user-attachments/assets/6fababd5-c5e9-45aa-99a7-93a4d97a6658)
### SN65HVD230 transciever board
  ![image](https://github.com/user-attachments/assets/f3f4f72a-d383-4e9b-b36a-9e21102f5f83)

### ASCII diagram?
```objectivec
┌───────────────────────────────────────────────────────────┐
│                         ESP32                             │
│   (3.3 V or 5 V supply, depending on your modules)        │
├───────────────────────────────────────────────────────────┤
│  -- Built-in CAN (TWAI) --                                │
│    GPIO4  (TX)  ──────> TJA1050 TXD                       │
│    GPIO16 (RX)  <────── TJA1050 RXD                       │
│                                                           │
│  -- SPI for MCP2515 --                                    │
│    GPIO23 (MOSI) ──────> MCP2515 SI                       │
│    GPIO19 (MISO) <────── MCP2515 SO                       │
│    GPIO18 (SCK)  ──────> MCP2515 SCK                      │
│    GPIO17 (CS)   ──────> MCP2515 CS                       │
│                                                           │
│  3.3 V or 5 V ───────────> TJA1050 VCC & MCP2515 VCC      │
│  GND ─────────────────────> Common Ground                 │
└───────────────────────────────────────────────────────────┘


                   ┌────────────────────────────────┐
                   │        TJA1050 Transceiver     │
                   │   (for ESP32 Built-In CAN)     │
                   ├────────────────────────────────┤
                   │ TXD <─── from ESP32 GPIO4 (TX) │
                   │ RXD ───> to   ESP32 GPIO16 (RX)│
                   │ CANH ───> PCS LAN Port #3      │
                   │ CANL ───> PCS LAN Port #4      │
                   │ VCC ────> 3.3 V or 5 V         │
                   │ GND ────> Common Ground        │
                   └────────────────────────────────┘

       TJA1050 CAN to RJ45 splitter (BMS talks to Inverter and we listen in)
         LAN Cable Pin #4 = CANH
         LAN Cable Pin #5 = CANL
         (Other pins for RS485, etc. not used here)


                   ┌────────────────────────────────┐
                   │        MCP2515 Module          │
                   │ (SPI-based CAN Controller,     │
                   │  with built-in transceiver)    │
                   ├────────────────────────────────┤
                   │ SI  <── GPIO23 (MOSI)          │
                   │ SO  ──> GPIO19 (MISO)          │
                   │ SCK ──> GPIO18                 │
                   │ CS  ──> GPIO17                 │
                   │ INT <── GPIO2                  │
                   │                                │
                   │ VCC ──> 3.3 V or 5 V           │
                   │ GND ──> Common Ground          │
                   │                                │
                   │ CANH ──> IN/OUT LAN Port #2    │
                   │ CANL ──> IN/OUT LAN Port #1    │
                   └────────────────────────────────┘

       MCP2515 CAN to IN/OUT Port on BMS
         LAN Cable Pin #1 = CANL
         LAN Cable Pin #2 = CANH
         (Other pins DI+/DI− etc. not used)
```
