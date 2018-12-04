## Xiaomi M365 ESC (motor controller)
### Hardware
 Ref | Name | Manufacturer | Function
-----|------|--------------|-------------
 U3 | TPS563200 | TI | DC-DC step-down converter (12V->5V)
 U4 | TPS54160A | TI | DC-DC step-down converter (VBAT->12V)
 U5 | TPS78233 | TI | 3.3V DC-DC step-down converter (5V->3V)
 U6 | STM32F103C8T6 | ST | Cortex-M3 MCU

### MCU I/O ports
 I/O  | Pin | Mode | Periph | Function 
----- | --- | ---- | ------ | --------
 PD1  |  6  | OPP  | -      | LED      
 PA2  | 12  | AIN  | ADC1   | VBatt
 PA0  | 10  | AIN  | ADC1   | ESC temperature NTC
 PA15 | 38  | AFOD | TIM2   | Tail light
 PC14 | 3   | INF  | -      | Power button
 PC15 | 4   | OPP  | -      | PS_HOLD
 PB4  | 40  | INF  | TIM3   | HALL_A
 PB5  | 41  | INF  | TIM3   | HALL_B
 PB0  | 18  | INF  | TIM3   | HALL_C
 PA8  | 29  | AFPP | TIM1   | MOTOR_HFET_A
 PA9  | 30  | AFPP | TIM1   | MOTOR_HFET_B
 PA10 | 31  | AFPP | TIM1   | MOTOR_HFET_C
 PB13 | 26  | AFPP | TIM1   | MOTOR_LFET_A
 PB14 | 27  | AFPP | TIM1   | MOTOR_LFET_B
 PB15 | 28  | AFPP | TIM1   | MOTOR_LFET_C
 PA3  | 13  | AIN  | ADC1/2 | IA
 PA4  | 14  | AIN  | ADC1/2 | IB
 PA5  | 15  | AIN  | ADC1/2 | IC
 PA6  | 16  | AIN  | ADC1/2 | VA
 PA7  | 17  | AIN  | ADC1/2 | VB (not used)
 PA9  | 19  | AIN  | ADC1/2 | VC (not processed
 PB6  | 42  | AFOD | USART1 | BLE RxTx, 115200, single wire half-duplex
 PB7  | 43  | INF  | USART1 | Not used
 PB11 | 22  | INF  | USART3 | BMS RxD, 115200
 PB10 | 21  | AFPP | USART3 | BMS TxD

### Memory map
 Addr | Name
----- | ----
08000000 | bootloader
08001000 | app
08008400 | update
0800F800 | app_config
0800FC00 | upd_config

### Error codes
 Code | Component | Description
 ---- | --------- | ------------
 1    | ESC boot  | UpdConfig.size invalid
 2    | ESC boot  | Flash erase failed
 3    | ESC boot  | Flash program failed
 4    | ESC boot  | WriteUpdConfig failed
 5    | ESC boot  | App MSP invalid
 6    | ESC boot  | Update MSP invalid
