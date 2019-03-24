## Ninebot ES2 ESC (motor controller)
### Memory map
 Addr | Name
----- | ----
08000000 | bootloader
08001000 | app
0800E800 | update
0801C000 | app_config
0801F800 | upd_config

### Error codes
 Code | Description
 ---- | ------------
 10 | No communication with BLE board
 11 | Motor phase A current out of range
 12 | Motor phase B current out of range
 13 | Motor phase C current out of range
 14 | Throttle handle position out of range
 15 | Brake handle position out of range
 18 | Motor Hall sensors stuck at 0/1
 19 | Internal battery voltage out of range
 20 | External battery voltage out of range
 21 | No communication with internal BMS
 22 | Internal BMS config invalid
 23 | Internal BMS not activated (has default S/N)
 24 | Supply voltage out of range
 27 | ESC config invalid
 32 | No communication with IoT device
 35 | ESC not activated (has default S/N)
 36 | Internal BMS - ???
 37 | Internal BMS - ???
 38 | Charging overcurrent
 39 | Internal battery overheat
 41 | External battery overheat
 42 | No communication with internal BMS
 43 | External BMS config invalid
 44 | External BMS not activated (has default S/N)
 45 | Internal BMS deep cell discharge
 46 | External BMS deep cell discharge
 47 | Internal BMS - ???
 48 | External BMS - ???
 49 | Internal BMS firmware version mismatch
 50 | External BMS firmware version mismatch

### Registers
Index | Size | Writable | Description
----- | ---- | -------- | -----------
 00 | 2 | - | Magic 0x515C
 0D | 2 | - | Motor phase A current
 0E | 2 | - | Motor phase B current
 0F | 2 | - | Motor phase C current
 10 | E | - | ESC serial number
 17 | 6 | + | Scooter PIN
 1A | 2 | - | ESC firmware version
 1B | 2 | - | Error code
 1C | 2 | - | Warning code
 1D | 2 | - | ESC status
 1F | 2 | - | ?
 22 | 2 | - | Battery level, %
 24 | 2 | - | Remaining mileage x0.8, km*100
 25 | 2 | - | Remaining mileage, km*100
 26 | 2 | - | Speed
 29 | 4 | - | Total mileage, m
 2F | 2 | - | Current mileage
 32 | 4 | - | Total run time
 34 | 4 | - | ? some run time
 3A | 2 | - | ? trip time
 3B | 2 | - | ? trip time
 3E | 2 | - | Frame temperature
 47 | 2 | - | ESC supply voltage (measured by ESC)
 48 | 2 | - | Battery voltage (from BMS)
 50 | 2 | - | Battery current (from BMS)
 53 | 2 | - | ?
 65 | 2 | - | Average speed
 67 | 2 | - | BMS firmware version
 68 | 2 | - | BLE firmware version
 69 | 2 | - | ?
 70 | 2 | + | Lock command (write 1 to lock)
 71 | 2 | + | Unlock command (write 1 to unlock)
 72 | 2 | + | Speed limit
 74 | 2 | + | ?
 75 | 2 | + | Eco mode
 78 | 2 | + | Reboot command (write 1 to reboot)
 79 | 2 | + | Powerdown command (write 1 to power off)
 7A | 2 | + | ?
 7B | 2 | + | KERS level
 7C | 2 | + | Cruise control enable
 7D | 2 | + | Tail light on
 B0 | 2 | - | Error code
 B1 | 2 | - | Warning code
 B2 | 2 | - | ESC status
 B3 | 2 | - | ?
 B4 | 2 | - | Battery level, %
 B5 | 2 | - | Speed, 100m/h (1=0.1km/h)
 B6 | 2 | - | Average speed
 B7 | 4 | - | Total mileage, m
 B9 | 2 | - | Trip distance, m*10
 BA | 2 | - | ?
 BB | 2 | - | Frame temperature
 BE | 2 | + | Previous warning code
 C6 | 2 | - | ?
 C8 | 2 | - | ?
 CA | 2 | - | ?
 CC | 2 | - | ?
 CE | 2 | - | ?
 DA | C | - | MCU UID copy (ESC activation)
