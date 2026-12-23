# LM Temp Sensor

Reads an LM35 with an Arduino UNO and prints the temperature in Celsius and Fahrenheit.

![Wiring](docs/wiring.svg)

The sensor gives 10 mV per degree, so the voltage divided by 0.01 is the temperature in Celsius. One ADC step at 5V is about 0.5 degrees, so don't expect it to be very precise.

The PlatformIO project is in the `TEMP-Sens` folder, serial monitor is 9600.
