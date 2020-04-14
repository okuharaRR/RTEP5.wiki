## Structure
The software consists of mainly 5 steps.
1. Turn on/off the heater (Relay)
2. Dispense tea leaves (Stepper Motor)
3. Measure water temperature (Temperature Sensor)
4. Dispense hot water (Valve 1)
5. Dispense tea (Valve 2)

```Motor``` and ```Sensor``` correspond to 'stepper motor' and 'temperature sensor' operations respectively. ```Switch``` contains 3 operations including 'relay', 'valve 1' and 'valve 2'.

## Stepper Motor
The [stepper motor](https://github.com/okuharaRR/RTEP5/wiki/Hardware-Electronics#stepper-motor-driver) chosen was operated with 3 input pins using the WiringPi library. One low to high transition gives 1.8 degrees rotation. Direction, angle and speed are passed on to ```Motor``` class, and number of steps and frequency were specified.

## Temperature Sensor

## Switches
```Relay```, ```Valve1```, ```Valve2```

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
