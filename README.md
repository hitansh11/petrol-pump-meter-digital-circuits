# Petrol pump meter using digital circuits

A Digital Circuits mini-project that simulates a petrol pump meter where the user enters the amount in Indian Rupees (₹) instead of fuel quantity in litres.

## Overview

Traditional petrol pumps require users to specify fuel quantity. This project reverses the process by allowing customers to enter a monetary amount, which is then converted into the corresponding fuel quantity based on a predefined fuel price.

The project was designed using standard 7400-series digital ICs and demonstrates concepts such as:

- Decimal to BCD Encoding
- Shift Register Based Storage
- Sequential Logic
- BCD to 7-Segment Display Conversion
- Digital Input Processing

## Features

- Accepts amount input through push buttons
- Converts decimal input to BCD format
- Stores input using IC74194 Universal Shift Registers
- Displays fuel quantity on a 7-segment display
- Uses TTL logic ICs from the 7400 series
- Regulated 5V power supply using IC7805

## Working Principle

1. The user enters the amount in ₹.
2. Decimal input is converted to BCD using IC74LS147.
3. The inverted output is corrected using IC7404 NOT Gate.
4. Data is stored using IC74194 Universal Shift Registers.
5. Stored data is decoded using IC7447.
6. Fuel quantity is displayed on a 7-segment display.

Assumption:
- Petrol price = ₹100/Litre

Thus,

Fuel Quantity (L) = Amount (₹) / 100

## Components Used

| Component | Quantity |
|------------|-----------|
| Push Buttons | 10 |
| IC74194 Universal Shift Registers | 4 |
| IC7404 NOT Gate | 1 |
| IC74LS147 Decimal-to-BCD Encoder | 1 |
| IC7447 BCD-to-7 Segment Decoder | 1 |
| 7-Segment Display | 1 |
| IC7805 Voltage Regulator | 1 |
| Breadboards | 2 |
| Resistors | Multiple |
| Capacitors | 2 |
| 9V Battery | 1 |


## Limitations

- Petrol price fixed at ₹100/Litre.
- Input range limited to ₹100–₹900.
- Prototype implementation only.
- Signal propagation delays due to physical components.

## Future Improvements

- Dynamic fuel pricing.
- Microcontroller-based implementation.
- LCD/OLED display.
- Real fuel dispensing control.
- IoT-based monitoring system.



## Course

Digital Circuits Laboratory (ECP207)

Department of Electrical and Electronics Engineering

Visvesvaraya National Institute of Technology (VNIT), Nagpur
