This page contains more technical details for expert users who are creating or modifying custom Arduino sketches for SoMo.

## Technical Details

SoMo is 100% compatible with the [Arduino Leonardo](https://www.arduino.cc/en/Main/ArduinoBoardLeonardo).  In other words, it uses the Leonardo bootloader and the same microcontroller.   

SoMo can be programmed directly from the Arduino IDE - simply select the Arduino Leonardo inside the Arduino IDE and the correct serial port.  (Be careful not to select the serial port that corresponds to the USB XBee Receiver.)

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

There are several Arduino libraries that provide simple access to the IMU from within the Arduino environment:

### Wire and I2CDev

These are required to poll the IMU over I2C.

* https://www.arduino.cc/en/Reference/Wire
* https://github.com/jrowberg/i2cdevlib

### MPU-6050

This library returns the raw IMU data with a single function call.

* https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050  (also supports the MPU-9150)

### MPU-9150

_Not tested_ - an upgrade to the above library explicitly for the MPU-9150.

https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU9150

### RTIMULib

This is a more advanced library that provides Kalman filtering (smoothing), sensor fusion and optional quaternion output, which is useful for visualizations.  It also provides a short sketch to calibrate the magnetometer - required for the sensor fusion.  The raw 9DOF data is still available.

In addition to the raw data, the sensor fusion provides an absolute pitch, roll, and yaw of the sensor orientation.

This has been confirmed to work with the SoMo V5 but has not been extensively tested.

* https://github.com/richards-tech/RTIMULib-Arduino
* https://github.com/richards-tech/RTIMULib

### SoftwareSerial

This library is not required by the IMU, but is used to allow the SoMo to communicate with the XBee radio using two I/O pins.  (The hardware Serial is used by the USB port).

* https://www.arduino.cc/en/Reference/SoftwareSerial


## Hardware and I/O

SoMo V5 and above have the following Arduino pinout:

* D1: POWER LED - This controls the **green** power LED.  Remember to explicitly turn this ON in your sketch!  This can also be toggled for a diagnostic.
* D8: TX to the XBee - this is used by the SoftwareSerial Library (see above) to transmit data.
* D4: RX from the XBee - this is used by the SoftwareSerial Library (see above) to receive data.
* D10: DIO0 on the XBee (note that D10 is shared with the 4-pin header pinout)
* D0:  DIO2 on the XBee
* D11: DIO4 on the XBee
* D5:  DIO11 on the XBee
* D13: DIO12 on the XBee
* D9: Header I/O #1
* D10: Header I/O #2  (shared with DIO0 on Arduino)

The header pinout from bottom to top is as follows: 

* GND (square hole)
* D9
* D10
* Vcc = regulated 3.3V

Note that the pinouts for the slightly [[SoMo V4]] are different.