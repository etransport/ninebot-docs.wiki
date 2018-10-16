### Xiaomi
#### Vehicle network
Phone <--BLE link--> [[BLE|M365BLE]] <--Single wire half-duplex UART 115200 8n1--> [[ESC|M365ESC]] <--Two wire UART 115200 8n1--> [[BMS|M365BMS]]

#### Packet
55 AA bLen bAddr bCmd bParam bPayload[bLen-2] wChecksumLE

* bLen - length of <bCmd bParam bPayload[]> part (length of payload minus 2)
* bAddr:
  * 0x20 - request to ESC
  * 0x21 - request to BLE
  * 0x22 - request to BMS
  * 0x23 - reply from ESC
  * 0x24 - reply from BLE
  * 0x25 - reply from BMS
  * 0x01 - ?
  * 0xFF - ?
* bCmd - command, see below
* bParam - command parameter, depends on command type
* bPayload[] - optional command payload, can be empty
* wChecksumLE - little-endian checksum, 0xFFFF xor (16-bit sum of bytes <bLen bAddr bCmd bPayload[]>)
