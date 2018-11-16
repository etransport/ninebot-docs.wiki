### Xiaomi
#### Vehicle network
Upper is master to lower  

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
55 AA bLen bAddr bCmd bArg bPayload[bLen-2] wChecksumLE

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
* bArg - argument, depends on command type
* bPayload[] - optional command payload, can be empty
* wChecksumLE - little-endian checksum, 0xFFFF xor (16-bit sum of bytes <bLen bAddr bCmd bPayload[]>)

### Ninebot
#### Vehicle network
Upper is master to lower  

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
5A A5 bLen bSrcAddr bDstAddr bCmd bArg bPayload[bLen] wChecksumLE

* bLen - length of bPayload
* bSrcAddr - source address:
  * 0x20 - ESC
  * 0x21 - BLE
  * 0x22 - BMS
  * 0x23 - External BMS (ESC translates it to/from 0x22 but forwards to/from external port)
  * 0x00 - ? - ESC handles it as 0x20
  * 0x01 - ?
* bDstAddr - destination address: same as above
* bCmd - command, see below
* bArg - argument, depends on command type
* bPayload[] - optional command payload, can be empty
* wChecksumLE - little-endian checksum, 0xFFFF xor (16-bit sum of bytes <bLen bAddr bCmd bPayload[]>)

### Commands
| bCmd | bArg | bPayload[] | BLE | ESC | BMS | Response bCmd bArg bPayload[] | Description |
| ---- | ---- | ---------- | --- | --- | --- | ----------------------------- | ----------- |
| 01   | ofs  | [0] - len  |  +  | +   | +   | 01/04 (Xiaomi/Ninebot) ofs data[len] | Read register(s). ofs is in 16-bit words|
| 02   | ofs  | data[]     | -   | +   | +   | 02/05 ofs bResult | Write register(s) |
| 03   | ofs  | data[]     | -   | +   | +   | None | Write register(s) w/o response |
| 05   | ofs_l| [0] ofs_h, [1] len| - | + | - | 05 ofs_l {ofs_h,data} | Read registers extended |
| 07 | any | dUpdateSize | + | + | + | 07/0B bResult - | Start firmware update |
| 08 | idx | data[] | + | + | + | 08/0B bResult - | Write update |
| 09 | any | dChecksum | + | + | + | 09/0B bResult - | Finish update |
| 0A | any | - | + | + | + | - | Reboot after update |
| 18 | 10 | bNewSN[], dAuth | - | + | + | 18 bResult - | Program serial number |
| 50 | any | bDevName[] | + | + | - | - | Set device name |
| 52 | ? | ? | - | - | + | 01 30 wStatus | Refresh status |
| 54 | ? | ? | - | - | + | - | ? |
| 55 | ? | ? | - | - | + | 55 30 {regs 30-35}  | ? |
| 57 | any | wValue | - | - | + | ? | write reg 21 |
| 57 | any | dAuth0, dAuth1, dReg69 | - | + | - | - | ? |
| 58 | ? | ? | - | - | + | ? | Factory reset |
| 58 | any | dAuth0, dAuth1, wUnused | - | + | - | - | Factory reset (total) |
| 59 | ? | ? | - | + | - | ? | ? |
| 5A | 'N' | 'S' | - | + | - | - | User reset (pin and settings) |
| 5C | any | dAuth, dValue, wUnused | - | + | - | - | write regs 29-30 |
| 61 | ofs | bReadLen, bWriteLen, bWriteData[bWriteLen] | - | + | - | 01 ofs data[] | Read regs, write something |
| 64 | any | bWriteLen, bWriteData[bWriteLen] | + | + | - | ? | ? |
| 65 | any | bWriteLen, bWriteData[bWriteLen] | - | + | - | ? | same |
