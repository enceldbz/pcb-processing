
# pcb-processing
The PCB will be a daughter board that will be plugged on the 4 STM8S. A audio microphone (micro : electret , AOP : LM358AP), an I2C magnetic sensor (TLE493D-P2B6), an UART/USB interface (MCP2221A) will be integrate on the daughter board. 

## technologies utilisées
- Python
- C++
- EasyEda
- Visual Studio

### components
- STM8 board
- AOP : LM358AP
- micro : electret
- I2C magnetic sensor: TLE493D-P2B6
- UART/USB interface MCP2221A

#### features
- Communicate with pc by UART/USB interface 
- Shift the volume of voice with I2C magnetic sensor
- Speak through the electret and send the signal to the STM8 board
- Sample the signal of the voice and send it to the pc to hear the voice through pc's speakers
