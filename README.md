ARM-Based Real-Time Digital Automotive Instrument Cluster

An embedded automotive instrument-cluster project built around the LPC2129 (ARM7) microcontroller. The system monitors vehicle parameters, packs sensor and switch-status information into CAN messages, and transfers the data between two controller nodes.

Display note: This project does not use an LCD. Vehicle information and status messages are displayed on a PC serial terminal through UART0. The active Node B code uses polling to receive CAN messages; the interrupt-based CAN receive fragment is commented/incomplete.

Project Overview

The project is designed to collect and communicate important vehicle information in real time.
- Temperature monitoring: An LM35 analog temperature sensor is read through the LPC2129 ADC.
- Fuel-level estimation: An ultrasonic sensor measures distance. The measured distance is used to estimate the fuel level based on a configured tank height.
- Vehicle status inputs: External interrupts are used to track three switch states, represented in the source as tx_flag1, tx_flag2, and tx_flag3.
- CAN communication: Sensor readings and switch states are packed into a CAN data frame for communication between Node A and Node B.
- UART communication: UART0 is initialized at 9600 baud for serial-terminal output and debugging.

System Architecture

The project uses two LPC2129 controller nodes:

Node	Intended role
Node A	Reads sensors and switch inputs, prepares the CAN message, and transmits it.
Node B	Receives and processes the information sent by Node A.

Main data flow

1. The LM35 sensor provides an analog temperature signal.
2. The ADC reads the temperature signal. Node A averages 30 readings before calculating the temperature.
3. The ultrasonic sensor measures the distance used for fuel-level estimation.
4. External-interrupt routines update the switch-status flags.
5. Node A packs temperature, speed, fuel percentage, and switch flags into a CAN message.
6. The CAN driver transmits the message to Node B.
7. Node B waits for a CAN message, checks the message ID and frame type, extracts the received values, and prints the vehicle status through UART0.

Hardware Requirements

- LPC2129 ARM7 microcontroller boards (two nodes)
- LM35 temperature sensor
- Ultrasonic sensor
- CAN interface / CAN transceiver hardware
- Switches for vehicle controls
- LEDs for status indication
- UART-to-serial interface for terminal monitoring
- Suitable regulated power supply
- Connecting wires and required supporting components

Software and Tools

- Keil µVision – Embedded C development, compilation, and debugging
- Embedded C – Application and peripheral-driver development
- CAN driver – CAN message transmission
- UART0 driver – Serial communication
- ADC driver – Analog sensor reading
- Timer-based delay driver – Timing support
- External interrupt and VIC configuration – Switch event handling
Proteus may be used for circuit simulation. Vehicle information is displayed through the UART0 serial terminal; no LCD is used in this implementation.

Sensors and Monitoring

LM35 Temperature Sensor
- Measures temperature and provides an analog voltage output.
- The LPC2129 ADC reads the analog value.
- Node A takes 30 samples and calculates an average temperature.
- The temperature value is included in the CAN data payload.

Ultrasonic Sensor
- Uses a trigger and echo signal to measure distance.
- The source configures a tank height of 20 cm.
- The measured distance is converted into an estimated fuel percentage.
Note: This is a distance-based fuel-level estimate using the ultrasonic sensor; it is not a direct measurement of liquid volume.
Speed Input
The supplied Node A main.c reads ADC channel 1 and scales the result to a value from 0 to 100. The source does not identify the physical speed sensor connected to this ADC input, so the actual sensor/interface should be documented when finalized.

CAN Communication

The supplied CAN driver configures:
- CAN controller: CAN1
- CAN bitrate: 125 kbps
- CAN message ID used by Node A: 0x100
- Frame type: Data frame (rtr = 0)
- Data length: 8 bytes

CAN payload layout in Node A

Node A packs values into two 32-bit words:
Payload location	Information
byteA bits 0–7	Temperature (low 8 bits)
byteA bits 8–15	Speed
byteA bits 16–23	Fuel percentage
byteB bits 0–7	tx_flag1
byteB bits 8–15	tx_flag2
byteB bits 16–23	tx_flag3
The values are packed in Node A main.c before calling can1_tx(v1). Node B reads the received words through C1RDA and C1RDB in can1_rx().

External Interrupts and Indicators

The supplied Externalinterrupt.c contains ISR routines for EINT0, EINT1, and EINT2. Each routine toggles its corresponding status flag and updates an LED output.
- tx_flag1 – associated with EINT1
- tx_flag2 – associated with EINT2
- tx_flag3 – associated with EINT0
The three flags are included in the CAN payload so that switch status can be communicated to the other node.

Source Files

The supplied source documents include Node A and Node B modules. The Node A modules are:

File	                  Purpose
main.c	               Initializes peripherals, reads inputs, packs data, and transmits CAN messages
header.h	             Shared data types, structure definition, and function declarations
delay.c	               Timer0-based millisecond delay
ultrasonic.c	         Ultrasonic initialization, distance measurement, and fuel-percentage estimation
adc.c	                 ADC initialization and channel reading
can1_driver.c	         CAN1 initialization and message transmission
uart0_driver.c	       UART0 initialization and transmit/receive helper functions
Externalinterrupt.c    EINT0/EINT1/EINT2 interrupt service routines and VIC configuration

Node B files
File	                  Purpose
main_nodeB.c	    Receives CAN messages, extracts vehicle parameters and switch flags, controls output pins, and prints status                   through UART0
can1_driver.c	    CAN1 initialization, CAN message reception using can1_rx(), and CAN transmission using can1_tx()
uart0_driver.c	  UART0 initialization and serial transmit/receive helper functions
header.h	        Shared CAN structure and peripheral function declarations
p1.ini	          Keil simulation script with buttons and a repeated CAN message transmission function

How to Build
1. Open Keil µVision.
2. Create or open the LPC2129 project.
3. Add the required source files for the node being built. Keep Node A and Node B applications in their respective Keil projects.
4. Make sure header.h is available in the include path.
5. Select the correct LPC2129 device and configure the project settings for the target board.
6. Build the project and resolve any compiler or linker errors.
7. Program the Node A and Node B controllers with their respective application code.
8. Connect the CAN interface to the second node using the correct CANH/CANL wiring and suitable bus termination.
9. Open a serial terminal at 9600 baud to view UART output, if serial output statements are enabled.
The exact clock, pin connections, board wiring, and Node B receiver configuration must match the hardware setup.

Future Enhancements
- Add vehicle speed and RPM monitoring using a defined sensor interface.
- Add GPS-based vehicle tracking.
- Develop an advanced graphical dashboard.
- Add engine-health monitoring.
- Integrate wireless communication for remote monitoring.
- Extend vehicle safety and warning features.

Author
Prakturi Nandini

Node B Receive and Display Logic
Node B initializes CAN1 and UART0, then repeatedly calls can1_rx(&r1). The receive function waits until the CAN receive buffer contains a message, reads the identifier, DLC, RTR bit, and data words, and releases the receive buffer.

The application processes messages only when:
- CAN ID is 0x100
- The received frame is a data frame (rtr == 0)
It extracts:
- Temperature from byteA bits 0–7
- Speed from byteA bits 8–15
- Three switch flags from byteB bits 0–7, 8–15, and 16–23
Node B uses the three flags to control output pins and prints messages such as HEADLIGHT ON, indicator ON, and central lock ON through UART0.
Keil Simulation (p1.ini)
The supplied p1.ini script defines three debugger buttons and a repeated CAN transmission routine. The routine sends a standard data frame with CAN ID 0x100, DLC 8, and sample values in the first two data bytes. The button function toggles selected CAN data bytes for switch-state testing.
Current Code Notes
- In the supplied Node A code, fuel percentage is packed into byteA bits 16–23.
- In the supplied Node B main_nodeB.c, temperature and speed are extracted, but fuel is not currently extracted from byteA. The fuel variable is declared globally and printed without being assigned in the shown receive path. Update Node B to decode fuel = (r1.byteA >> 16) & 0xff; before treating the displayed fuel value as valid.
- The active Node B receive path is polling/blocking: can1_rx() waits until a frame is available. The commented CAN interrupt-handler fragment is not active as supplied.
- No LCD is used in this project. Node B displays temperature, speed, and vehicle switch-status messages on the serial terminal through UART0.
- Verify CAN pin connections, transceiver wiring, common ground, termination, and clock settings against the actual boards before hardware testing.
This README is based on the project presentation and the Node A and Node B source code shared for this project. Confirm pin mappings and hardware connections against the final circuit before publishing.
