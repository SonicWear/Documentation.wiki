This page contains more technical details for expert users who are creating or modifying custom Arduino sketches for SoMo.

## Technical Details.

SoMo is 100% compatible with the [Arduino Leonardo](https://www.arduino.cc/en/Main/ArduinoBoardLeonardo).  In other words, it uses the Leonardo Bootloader and the same microcontroller.   It can be programmed directly from the Arduino IDE - simply select the Arduino Leonardo inside the Arduino IDE and the correct serial port.  (Be careful not to select the serial port that corresponds to the USB XBee Receiver.)

## Sensor

SoMo is based on the MPU-9150 IMU (Inertial Measurement Unit) integrated circuit.  The Datasheet is available in the Documentation repository at [https://github.com/SonicWear/Documentation](https://github.com/SonicWear/Documentation) .

The IMU gives you 9 "degrees of freedom":

1. Acceleration X
1. Acceleration Y
1. Acceleration Z
1. Gyroscope Rotation around X
1. Gyroscope Rotation around Y
1. Gyroscope Rotation around Z
1. Magnetometer Vector X
1. Magnetometer Vector Y
1. Magnetometer Vector Z

The IMU is accessible through I2C at address 0x68 (default).

## Libraries

There are several Arduino libraries that provide simple access to the IMU from within the Arduino environment.

### 


