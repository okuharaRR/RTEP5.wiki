# System Requirements
The choice of sub-modules and electronic components is determined by the product specification. As set out in the initial pitch, the system must heat up water to a desired temperature, dispense a precise amount of tea leaves and heated water, infuse the leaves and finally, dispense the tea. A diagram of the final product is shown below.


In order to facilitate testing and software integration, each sub-module has been designed separately and is discussed in detail in the following section. The schematics and PCB layouts can be found under /Hardware in the _Code_ section.
# Sub-modules

## Water Heating
A commercially available kettle has been chosen to heat up the water. This has been done in order to bring the cost of this sub-system down, but also because of potential health and safety risks. A mains relay has been designed to turn the kettle on and off from the PI. The design offers sufficient insulation between the mains side and low-voltage PI side. Tracks with sufficient current handling capabilities and appropriate heat-sinking of crucial components guarantees reliable operation. Finally, the whole sub-module is mounted in an earthed metal enclosure and thus meets all safety requirements for a commercial product.

![alt text](https://github.com/okuharaRR/RTEP5/blob/master/Hardware/Images/IMG_1481.JPG "Mains Relay")

_Note: Due to the disruptions caused by Covid-19, the sub-module could not be tested running from mains power. However, appropriate low-voltage functional testing has been carried out with simulated outputs from the PI. The operation of the module has been verified and it is ready for integration._

## Temperature Sensor

Each tea variety requires a different water temperature for infusion. To implement the temperature control, the DS18B20 sensor has been chosen. It is a digital sensor in a waterproof package and hence requires no further interfacing circuitry to connect to the PI.

More on the software to interface the sensor is given in the _Software_ section.

![alt text](https://github.com/okuharaRR/RTEP5/blob/master/Hardware/Images/DS18B20.jpg "DS18B20 Temp. Sensor")

## Dispensing

The correct amount of water or tea is dispensed via solenoid valves controlled from the PI and the valve driver board shown below. The board is easy to interface from the PI and only requires an external DC source from a wall adapter.

![alt text](https://github.com/okuharaRR/RTEP5/blob/master/Hardware/Images/IMG_1484.JPG "Solenoid Valve Driver")

## Stepper Motor Driver

The tea dispensing mechanism is achieved via a stepper motor which rotates a slotted disk under a tea container. The stepper motor driver chosen is the DRV8825. It was selected as it generates all the required voltages for the stepper motor and requires only two control signals - a direction signal and step signal, which simplified the testing and software development.

![alt text](https://github.com/okuharaRR/RTEP5/blob/master/Hardware/Images/IMG_1490.JPG "Stepper Motor Board")


