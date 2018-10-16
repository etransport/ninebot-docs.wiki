### Xiaomi
#### Vehicle network
Phone  
|  
Bluetooth LE  
|  
[[BLE|M365BLE]]  
|  
Single wire half-duplex UART 115200 8n1  
|  
[[ESC|M365ESC]]  
||  
Two wire UART 115200 8n1  
||  
[[BMS|M365BMS]]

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

### Ninebot
#### Vehicle network
Phone  
|  
[[BLE|ES2BLE]]  
|  
Single wire half-duplex UART 115200 8n1  
|  
[[ESC|ES2ESC]] ==Two wire UART 115200 8n1== [[External BMS|ES2BMS]]  
||  
Two wire UART 115200 8n1  
||  
[[Internal BMS|ES2BMS]]

#### Packet
5A A5 bLen bSrcAddr bDstAddr bCmd bParam bPayload[bLen] wChecksumLE

* bLen - length of bPayload
* bSrcAddr - source address
* bDstAddr - destination address:
  * 0x20 - ESC
  * 0x21 - BLE
  * 0x22 - BMS
  * 0x23 - External BMS (ESC translates it to 0x22 but forwards to external port)
  * 0x00 - ? - ESC handles it as 0x20
  * 0x01 - ?
* bCmd - command, see below
* bParam - command parameter, depends on command type
* bPayload[] - optional command payload, can be empty
* wChecksumLE - little-endian checksum, 0xFFFF xor (16-bit sum of bytes <bLen bAddr bCmd bPayload[]>)
