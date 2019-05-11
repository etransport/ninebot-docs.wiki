## Xiaomi M365 BLE (Head board)
### Hardware
 Ref | Name | Manufacturer | Function
-----|------|--------------|---------
 U1 | nRF51822 | Nordic Semiconductor | Cortex-M0 MCU with BLE
 U4 | ? | ? | Replacement: AP3032. CC step-up white LED driver (5V->up to 36V)

### MCU I/O ports
 I/O  | Pin | Mode | Periph | Function 
----- | --- | ---- | ------ | --------
 AIN3 |  6  | AIN  | ADC    | Throttle position sensor
 AIN4 |  7  | AIN  | ADC    | Brake position sensor
 AIN5 |  8  | AIN  | ADC    | ?
 AIN6 |  9  | AIN  | ADC    | ?
 P0.09 | 15 | O | GPIO | Beeper
 P0.10 | 16 | O | GPIO | Headlight
 P0.21 | 40 | O | GPIO | Bar LED 1 green
 P0.29 | 48 | O | GPIO | Bar LED 1 white
 P0.00 | 4 | O | GPIO | Bar LED 2
 P0.30 | 30 | O | GPIO | Bar LED 3
 P0.14 | 20 | O | GPIO | Bar LED 4

       