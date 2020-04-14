## Structure
The software consists of mainly 5 steps.
1. Turn on/off the heater (Relay)
2. Dispense tea leaves (Stepper Motor)
3. Measure water temperature (Temperature Sensor)
4. Dispense hot water (Valve 1)
5. Dispense tea (Valve 2)

```Motor``` and ```Sensor``` correspond to 'stepper motor' and 'temperature sensor' operations respectively. ```Switch``` contains 3 operations including 'relay', 'valve 1' and 'valve 2'.

## Stepper Motor
The [stepper motor](https://github.com/okuharaRR/RTEP5/wiki/Hardware-Electronics#stepper-motor-driver) chosen was operated with 3 input pins using the WiringPi library. One low to high transition gives 1.8 degrees rotation. Direction, angle and speed are passed on to ```Motor``` class, then the number of steps and frequency were specified. Suitable speed and angle were chosen depending on the amount of tea leaves required. 

This operation runs in a different thread from main thread so that the Tea Maker can dispense tea leaves while it is waiting for water to boil. [CppThread](https://github.com/berndporr/cppThread) library by Bernd Porr was used to implement the operation in a thread. ```CppThread``` class was inherited by ```Motor``` class, and the actual motor operation was written in the inherited function ```run()```. 

## Temperature Sensor
The [temperature sensor](https://github.com/okuharaRR/RTEP5/wiki/Hardware-Electronics#temperature-sensor) chosen communicates with RPI via 1-Wire configuration. [CppTimer](https://github.com/berndporr/cppTimer) library by Bernd Porr was used to sample temperature periodically with precise frequency in real time. ```CppTimer``` class was inherited by ```Sensor``` class, and the sampling operation was implemented in the inherited function ```timerevent()```.
Once the temperature of water reaches the target temperature, sampling loop breaks and LED notifies that.

## Switches
Similarly, the [CppTimer](https://github.com/berndporr/cppTimer) library was used to dispense precise amount of liquid. ```CppTimer``` class was inherited by ```Relay```, ```Valve1``` and ```Valve2``` classes, and operations of closing valves or switching off the relay were written in the inherited function ```timerevent()``` in the each class. Once the valves are opened or the relay is switched on, ```timerevent()``` occurs only once after specified time elapses. Whether ```timerevent()``` occurs once or multiple times (```ONESHOT``` or ```PERIODIC```) can be determined by ```cppTimerType_t```. 

## GUI
Qt

## Unit tests
```SourceCode```
```TestCode```
```RealTimeCode```

## Libraries
- C++ thread library by Bernd Porr, [CppThread](https://github.com/berndporr/cppThread)
- C++ Linux timer library by Bernd Porr, [CppTimer](https://github.com/berndporr/cppTimer)
- C source code for the 1-wire temperature sensor, [DS18B20](http://bradsrpi.blogspot.com/2013/12/c-program-to-read-temperature-from-1.html)
- C GPIO access library for Raspberry Pi, [WiringPi](http://wiringpi.com)

## More Information
Doxygen Link
