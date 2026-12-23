# LM Temperature Sensor

An Arduino UNO that reads an analog temperature sensor and prints Celsius and Fahrenheit, for both kinds of people.

The sensor gives 10 mV per degree, so the math is short:

```
volts   = reading * (5.0 / 1023.0)
celsius = volts / 0.01
```

**Hardware:** Arduino UNO and an LM35 style sensor on A2.

![Wiring](docs/wiring.svg)

**Run it:** open the `TEMP-Sens` folder in PlatformIO, upload, and open the serial monitor at 9600 baud.

With a 5 V reference one step of the ADC is about half a degree. Good enough for a room, not for a thesis.

## What I practiced

- From raw ADC value to volts to degrees
- Reading the scale factor from a datasheet and putting it in the code
