# Battery Management System (BMS) using Op-Amps 

A simple Battery Management System designed to monitor individual cell voltages using operational amplifiers.
Supports basic voltage detection, and cell status indication.

## Features
Uses op-amps as voltage comparators /buffers for each cell.
Scales each cell voltage to a measurable level for an ADC.
Detects undervoltage / overvoltage conditions.
To read cell voltages and display status (via LEDs / LCD / serial monitor).

# Hardware Used
Op-amps (OP07 etc.)
Voltage divider resistors
Battery cells (e.g., Lipo 4200mAh 350 3S)

Optional: microcontroller for monitoring & display

# How It Works
Each cell voltage is scaled with a resistor divider.
An op-amp buffers / compares the voltage.
Output is read by a microcontroller ADC or compared to thresholds for protection.
(Optional) Firmware displays voltages or alarms on LEDs/buzzer.

# Simulate or Build
Open the circuit in LTspice / Proteus / KiCad.
Or assemble on a breadboard and connect to a microcontroller.
